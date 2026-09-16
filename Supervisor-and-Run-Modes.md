# Supervisor and Run Modes

The supervisor (`src/supervisor.rs`) owns the poll loop, run modes, L1
per-poll verification, the command/state files, and the watchdog. The
controller ([[Control Policy]]) decides; the supervisor acts — always through
the verified write path ([[Hardware Interface]]).

## Run modes

```rust
pub enum RunMode { Observe, Curve, Hold(u32) }
```

| Mode | Writes `fan1_manual`/`fan1_output`? | Meaning | Entry |
|---|---|---|---|
| `observe` (**always the startup default**) | never | Watches, logs, serves status/doctor; SMC firmware owns the fan. | default on `daemon` start; `afanctl observe` |
| `curve` | yes, continuous control | Policy loop drives the fan. | `afanctl curve`, or unit `ExecStart` override |
| `hold(rpm)` | yes, fixed target | Fan held at rpm (plugin presets/slider), with all guards. | `afanctl hold <rpm>` |

- Mode changes at runtime flow through the **command file** re-validated and
  applied by the daemon each poll — the daemon owns every write; the CLI never
  writes sysfs on this path.
- Startup mode is always `observe` (overridable to `curve` only via the
  systemd unit's `ExecStart` argument). `/run` is tmpfs: after reboot the
  machine is always back on the SMC curve.
- If L2 is absent at startup (`panic_fd() == None`), any non-observe startup
  mode degrades to `observe` with an ERROR log — never command manual mode
  while AUTO cannot be restored.

## Exact poll order (`step_once`)

1. Watchdog ping (L3 upper bound).
2. Read `cmd.json` → validate/apply mode (`apply_cmd_file`, freshness-gated).
3. Auto-restore retry — one best-effort `set_mode(Auto)` per poll while
   `auto_restore_pending`.
4. Read sensors (a failed read degrades to an empty vec; the controller's loss
   streak drives fail-toward-AUTO).
5. Controller step (`step_observe`/`step_curve`/`step_hold`).
6. Act via smc (verified write path).
7. L1 per-poll verify/re-assert (mode drift + tracking + stall detector).
8. Compute `verified = !monitor_only && l1_ok`.
9. Advance `polls += 1`.
10. Publish `state.json` (atomic tmp+rename).
11. Watchdog ping (closes the poll).

Then `run()` sleeps `interval_s` between polls. `step_once` returns a
`StepReport { mode, t_eff, decision, applied_rpm, verified, notes }`
(testable with `MockSmc`).

## Startup sequence (`run`)

1. `polls = 0` (uptime counts from this daemon's start).
2. Record `l2_absent = smc.panic_fd().is_none()`.
3. Degrade to observe if L2 absent + non-observe mode.
4. Arm the L2 death path (`install_death_path`) **before any control write**.
5. **`reconcile_stale_state()`** — before `sd_status`/`READY`.
6. Startup evidence INFO line (mode, L2 armed, watchdog path, state-file path,
   config source, hw band).
7. `sd_status("mode=…")`, then `sd_ready()` (systemd `Type=notify`).
8. `loop { step_once(); debug-log notes; sleep(interval) }`.

### Startup reconcile (unconditional, RULING F14)

At (re)start the daemon reads the fan; if `Manual`, it restores AUTO on the
verified write path and logs loudly — out of *any* Manual owner, including a
live foreign program such as mbpfan. Deliberate: one fan supervisor owns the
fan; the firmware is always the fallback. A `SIGKILL`/OOM-kill cannot run L2,
so the *restart* is what restores AUTO within ~1 s (proven on hardware: journal
`startup reconcile: previous process died without restoring AUTO
(fan1_manual=1; SIGKILL/OOM-kill cannot run L2); restoring AUTO now` →
`startup reconcile: AUTO restored (fan1_manual=0, verified)`, `fan1_manual`
reads `0`). Idempotent: no write when the fan already reads `Auto`. If the
fan cannot be read while a writing mode is commanded, or the restore fails,
the daemon degrades to `Observe` + `monitor_only` — never commands manual mode
while AUTO cannot be restored.

## Command file (`/run/afanctl/cmd.json`, schema `afanctl.cmd.v1`)

```json
{"schema":"afanctl.cmd.v1","mode":"observe"}
{"schema":"afanctl.cmd.v1","mode":"curve"}
{"schema":"afanctl.cmd.v1","mode":"hold","rpm":3000}
```

- Written atomically (tmp + rename) by the CLI verbs, root-owned,
  `RuntimeDirectory=afanctl`.
- The daemon re-reads it every poll, validates it (unknown mode / out-of-range
  rpm → log + ignore, keep previous mode), and applies it through the same
  write-verify path.
- **Freshness gate:** a re-issued command whose bytes are byte-identical to the
  last *applied* one is ignored (deliberate — freshness beats re-asserting the
  same write, and it prevents un-latching monitor-only every poll from a
  standing file). To re-arm after monitor-only degradation, re-write the
  command with a changed payload or restart the daemon.
- Leaving control → `observe` calls `set_mode(Auto)` on the verified path
  (release); entering control arms `Manual` on that poll's control write, not
  in `apply_mode` (arming earlier could arm Manual with no target when the
  controller then decides `Observe` on sensor loss — exactly the `mbpfan.c:410`
  class).
- Re-commanding `curve`/`hold` while `monitor_only` clears the latch and
  re-arms control (INFO log).

## State file (`/run/afanctl/state.json`, schema `afanctl.state.v1`)

Rewritten by the daemon every poll (atomic tmp+rename; failures logged, never
abort control). Full field list in [[JSON Schemas]]. The two counters:

| Field | Advances | Purpose |
|---|---|---|
| `polls` | once per `step_once` | **Uptime source:** `status --json`'s `daemon.uptime_s = polls × interval_s`. |
| `watchdog_pings` | **twice** per poll (ping at start **and** end, RULING F21 R2) | L3 audit trail; never used for uptime. Bounds the ping gap to `max(interval, poll_work)`. |

A `state.json` written by an older build has no `polls`, so `uptime_s`
transiently falls back to the old `watchdog_pings × interval_s` estimate
(correct for that build, where there was one ping per poll).

Both `state.json` and `status --json`'s `daemon` object carry the additive
booleans `monitor_only` and `auto_restore_pending` (the `v1` schema ids are
unchanged):

- `monitor_only = true` means the daemon is **observing only** — no fan writes
  — after repeated verified-write failures, or a startup where AUTO could not
  be restored. The commanded `mode` is kept as-is, so `mode: "curve"` with
  `monitor_only: true` means "curve was requested, but nothing is being
  written", and `recent_errors` names the cause. Human `status` renders
  `mode: curve (monitor-only)`.
- While `auto_restore_pending = true`, `mode` may already read `observe` while
  the fan is still in Manual: the pending flag is the truth, and a non-zero
  `verified` in that state means "no counted failure this poll", not "the fan
  was released".
- `recent_errors` is a ring of the last 5 `{ts, msg}` entries.

## L1, stall detector, warnings, fallback (summary)

Full semantics in [[Safety Model]]; the supervisor's implementation notes:

- `last_written` is set **only** from verified write results (never from an
  unverified write).
- Redundant re-writes are skipped (`last_written == target` → no write), but
  L1 still re-asserts drift every poll.
- `write_controlled` clamps every rpm to `hw_min..hw_max` at write time.
- `prev_actual` keys the stall detector on **tach movement between polls** — a
  changing command (curve slew, mid-band oscillation) never resets the window.
- `note_recent` feeds `recent_errors`; `publish_state` never fails the poll.
