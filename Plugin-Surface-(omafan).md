# Plugin Surface (omafan)

The programmatic surface the planned **omafan** Omarchy bar plugin drives. The
plugin fronts `afanctl`; it must not write sysfs itself. Two artifacts form
the contract: the command file (control channel) and `status --json` (render
feed). Full field lists in [[JSON Schemas]].

## Command file (`/run/afanctl/cmd.json`, schema `afanctl.cmd.v1`)

The plugin-facing control channel. Written atomically (tmp + rename) by
`afanctl observe|curve|hold <rpm>`, root-owned under
`RuntimeDirectory=afanctl`. The daemon re-reads it every poll, validates it,
and applies it through the same write-verify path (an unknown mode or
out-of-range rpm is logged and ignored; previous mode kept).

```json
{"schema":"afanctl.cmd.v1","mode":"observe"}
{"schema":"afanctl.cmd.v1","mode":"curve"}
{"schema":"afanctl.cmd.v1","mode":"hold","rpm":3000}
```

**Freshness gate:** a re-issued command whose bytes are byte-identical to the
last *applied* one is ignored (deliberate — freshness beats re-asserting the
same write, and it prevents un-latching monitor-only every poll from a
standing file). To re-arm after monitor-only degradation, re-write the command
with a changed payload or restart the daemon (the behavior itself is
deliberate and lock-tested).

Daemon death still → L2 → AUTO regardless of commanded mode.

## Render feed (`status --json`, schema `afanctl.status.v1`)

Stable, versioned. `state.json` (schema `afanctl.state.v1`, rewritten every
poll) is the same truth in file form — `status` merges it with live sysfs.

### The two booleans a plugin must render (not just `mode`)

`state.json` and `status --json`'s `daemon` object both carry additive
booleans (the `v1` schema ids are unchanged):

- `monitor_only` — the degraded latch: `true` means the daemon is **observing
  only** (no fan writes) after repeated verified-write failures, or a startup
  where AUTO could not be restored. The commanded `mode` is kept as-is, so
  `mode: "curve"` with `monitor_only: true` means "curve was requested, but
  nothing is being written", and `recent_errors` names the cause. Human
  `status` renders `mode: curve (monitor-only)`. **A plugin must render the
  latch, not the mode alone.**
- `auto_restore_pending` — while `true`, `mode` may already read `observe`
  while the fan is still in Manual: the pending flag is the truth, and a
  non-zero `verified` in that state means "no counted failure this poll", not
  "the fan was released".

### Uptime vs audit counters

`state.json` also carries `polls` — completed polls since the daemon started,
one per poll (additive field; `v1` ids unchanged). `status --json`'s
`daemon.uptime_s` is exactly `polls × poll.interval_s`. Deliberately separate
from the L3 audit field `watchdog_pings`, which advances **twice** per poll (a
ping at the start and the end) and is never used for uptime. A `state.json`
written by an older build has no `polls`, so `uptime_s` transiently falls back
to the old `watchdog_pings × interval_s` estimate (correct for that build,
where there was one ping per poll); that fallback is the compatibility path
only.

## Preset mapping (documented, implemented via the CLI verbs)

| Preset | Command |
|---|---|
| auto | `afanctl observe` |
| low | `afanctl hold 1200` (`fan1_min`) |
| med | `afanctl hold 4000` |
| high | `afanctl hold 5800` |
| full | `afanctl hold 7200` (`fan1_max`) |
| off | `afanctl hold 1200` (hardware floor; true off is impossible via sysfs — Q2) |
| slider | `afanctl hold <rpm>` (clamped to `fan1_min..fan1_max`; below-min rejected) |

Hold keeps every guard: the overshoot guard overrides it, L1/L2 stay active,
and `doctor`/`status` surface hold state loudly (`daemon mode` WARNs naming
the rpm and the release command).

## Polkit (passwordless plugin path)

The optional rule (`packaging/49-afanctl.rules`) grants passwordless `pkexec`
for **exactly** `status [--json]`, `observe`, `curve`, and
`hold <integer-rpm>` to members of group `wheel` in a local, active session
(it re-checks `program` realpath and the argv shape; the CLI independently
parses/clamps the rpm — defence in depth). It never grants `daemon`,
`doctor --roundtrip`, `doctor --compare`, any other verb/flag, or the globals
`--config`/`--sysfs-root`. Annotated source in [[systemd and Packaging]].
