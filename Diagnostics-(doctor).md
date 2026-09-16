# Diagnostics (`doctor`)

`afanctl doctor [--json] [--roundtrip] [--compare <s>]` — the diagnostic
suite. Read-only by default. `--roundtrip` is the only write doctor ever
performs. `--json` renders the same fields as the human output (schema
`afanctl.doctor.v1`). Exit `1` if any check FAILs (`WARN` never affects the
exit code). Each line is `PASS|FAIL|WARN — <check> — <detail>`.

Real healthy run (against fixtures; live hardware adds the running-daemon
rows):

```text
PASS — applesmc + coretemp present — devices discovered
PASS — fan files present & writable — fan1_output present; fan1_manual writable
PASS — sensor plausibility vs Tjmax 100 C — t_eff 45.0 C from 3 sensor(s), all < Tjmax 100 C
PASS — fan1_min/max readback — 1200..7200 rpm
PASS — config validation — valid [packaging/afanctl.toml.default]
PASS — systemd unit health — Type=notify, NotifyAccess=main, WatchdogUSec=15s, StartLimitIntervalUSec=0
PASS — running daemon matches installed binary — daemon started at/after the installed binary's mtime
PASS — daemon mode — no running daemon (observe is the default)
PASS — applesmc layout unchanged — fan1_* directly in the applesmc platform dir
PASS — L2 fd armed — pre-opened O_WRONLY fan1_manual
```

## The 10 checks

| Check | PASS | FAIL (exit 1) | WARN |
|---|---|---|---|
| `applesmc + coretemp present` | devices discovered | discovery failed | — |
| `fan files present & writable` | `fan1_output` present; `fan1_manual` writable | `fan1_manual` not writable | — |
| `sensor plausibility vs Tjmax 100 C` | all sensors < 100 °C, `t_eff` computed | any sensor ≥ 100 °C, or all sensors failed | some sensors failed read |
| `fan1_min/max readback` | `0 < min < max` | invalid band | — |
| `config validation` | valid config (or defaults) | invalid key/value (names key + fix) | unknown keys present |
| `systemd unit health` | `Type=notify` + watchdog armed | `Type≠notify` or watchdog not armed | unit not installed / `systemctl` unavailable |
| `running daemon matches installed binary` | daemon started ≥ binary mtime | — | daemon predates binary (restart it) / cannot determine |
| `daemon mode` | `observe`/`curve`, or no running daemon | — | `hold` active (names rpm + release command), or `monitor_only`/`auto_restore_pending` set (names newest error) |
| `applesmc layout unchanged` | `fan1_*` directly in platform dir | — | hwmon conversion in flight → "update the unit" |
| `L2 fd armed` | pre-opened `O_WRONLY fan1_manual` | no death-path fd | — |

## Root required (F11)

The write-mode checks (`fan1_manual` writable, L2 fd armed) open the manual
file `O_WRONLY` and therefore **require root**. Run as non-root those checks
**FAIL by design** and doctor exits 1 — an unwritable manual file leaves L2
unarmed, which is exactly a real problem, not a false alarm. Run the
diagnostic pass under `sudo`/`pkexec` (the supervised gate does), or expect
the FAIL lines plus exit 1 on an otherwise healthy machine.

## `--roundtrip` (the only write)

A 2-second manual-mode write followed by an AUTO restore and verification.
Refuses to write unless the L2 fd is armed (non-root → clean refusal, exit 1,
no `set_mode`/`write_speed` call):

1. `set_mode(Manual)` (verified).
2. `write_speed(hw_min)` (verified).
3. Hold 2 s (`ROUNDTRIP_HOLD`).
4. `read_fan()` (observe during the hold).
5. `set_mode(Auto)` — **always**, even on failure.
6. PASS if no problems and the observed mode was Manual
   (`manual+<hw_min> rpm verified over 2 s; AUTO restored (observed <rpm> /
   Manual)`); FAIL otherwise.

## `--compare <seconds>` (empirical curve comparison)

Samples `t_eff` and the SMC's own rpm for `N` seconds **in observe mode**, then
replays the same trace through afanctl's curve and prints a paired table plus
divergence stats and a one-line verdict. A report, not a control action — use
it to decide, with data, whether `curve` mode earns its keep.

Per-sample row: `t_eff`, SMC rpm, our simulated target, delta. Summary: mean /
max delta, samples where afanctl is quieter / louder / equal, lost samples.
Verdicts:

- No comparable samples → `no comparable samples (<lost> read failure(s));
  rerun --compare when sensors read cleanly`.
- Never louder → `ours is never louder here (mean Δ …, … quieter); inspect the
  table, then decide whether curve mode earns its keep`.
- Never quieter → `ours is never quieter here (mean Δ …, … louder); curve mode
  likely does not earn its keep — stay in observe`.
- Mixed → `mixed: quieter in …/…, louder in …/… (mean Δ …); judge by the hot
  samples before enabling curve mode`.

Hardware record (600 samples): mean Δ 191 rpm, max |Δ| 2260, ours quieter in
198 / louder in 392 / equal in 10 — read by regime, ours ≈ SMC within ±20 rpm
at `t_eff ≤ 64 °C`, louder only during short coretemp spikes the SMC's own
sensors did not register. Honest characterisation: **more responsive to
coretemp and verifiable**, not quieter.
