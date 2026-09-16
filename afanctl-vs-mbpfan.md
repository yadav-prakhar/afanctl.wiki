# afanctl vs mbpfan — how they differ and why afanctl exists

> Scope: pre-T2 Intel Macs (`applesmc` + `coretemp`, e.g. MacBookPro14,1 / A1708).
> mbpfan references below are against upstream
> [`dgraziotin/mbpfan`](https://github.com/dgraziotin/mbpfan) `src/mbpfan.c`
> (current `master` at time of writing).

**TL;DR:** mbpfan is a small C daemon that takes the fan off firmware control
and drives it with a direction-gated quadratic curve, with no verification of
what it wrote and no cleanup if it dies. afanctl is a small Rust supervisor
that does the same job with the opposite safety posture: **every write is
verified, every failure hands the fan back to the SMC firmware, and a crash
restores AUTO in a single syscall.** It also adds `observe` by default,
strict config, `doctor` diagnostics, and a plugin surface (`cmd.json` /
`status --json`) for the omafan bar widget.

---

## 1. Side-by-side

| Aspect | mbpfan | afanctl |
|---|---|---|
| Language / runtime | C (POSIX, syslog) | Rust 2021, single-threaded, no async |
| Control law | Quadratic ramp gated on temp **direction** (`temp_change > 0` ramps up, `< 0` ramps down) | Absolute linear curve, **recomputed every poll**, no direction gates; hysteresis (`low = high − 3`) + slew limiter (750 rpm/poll) + overshoot guard |
| Sensor input | `max()` over `coretemp` inputs, polled via `pread` on a kept-open fd | `max()` over `coretemp` inputs (`t_eff`); outlier reject (< 0 °C / > 120 °C = failed read) |
| Sensor loss | Keeps driving on last-known temp | 3 consecutive all-failed polls → `ReturnToAuto` (firmware back in charge) |
| Fan I/O | `pwrite` to `fanN_output`, tracks `old_speed` in memory only; never reads back | Every `fan1_output` / `fan1_manual` write is **read-back-verified** (`fan1_output` echo ±50 rpm inside a 1.5 s settle window); logical state commits only on verify |
| Crash behaviour | Crash/hang → fan stays **Manual at last speed**, SMC safety net off, silently | **L2 death path**: pre-opened `O_WRONLY` fd + panic hook + `SIGSEGV`/`SIGABRT`/`SIGTERM`/`SIGINT` handlers do one `write(fd, b"0")` → AUTO; startup **reconcile** restores AUTO from any stale Manual (incl. a live mbpfan); `SIGKILL` (uncatchable) is recovered by the restart |
| Supervision | `Type=forking`, PID file, no watchdog, no sandbox | `Type=notify` + `WatchdogSec=15` (pinged twice per poll) + `Restart=always` + `StartLimitIntervalSec=0` + `ProtectSystem=strict` / pinned `ReadWritePaths` |
| Config | `/etc/mbpfan.conf` INI (`[general]`): `min_fanN_speed`, `max_fanN_speed`, `low_temp`, `high_temp`, `max_temp`, `polling_interval`. Missing key ≡ 0 → silently keeps default; `high == max` passes validation (zero divisor in step calc) | `/etc/afanctl/afanctl.toml`, exactly 5 typed keys (`thresholds.high/max`, `curve.min/max_rpm`, `poll.interval_s`). Missing file → defaults; present-but-broken → **refuse to start**, error names key + fix. Safety tunables are compiled-in constants, not config |
| Default mode | Takes Manual + minimum speed immediately at startup | Starts in **`observe`** (never writes); `curve`/`hold` are opt-in per poll via `cmd.json` |
| Hold / presets | None (always-on curve) | `hold <rpm>` (clamped to `[fan1_min, fan1_max]`, overshoot guard still applies) + `cmd.json` plugin channel for omafan presets/slider |
| Diagnostics | Verbose syslog only | `doctor` (15+ `PASS/WARN/FAIL` checks, exit 1 on FAIL), `--roundtrip` 2 s write test, `--compare N` empirical SMC-vs-curve table; `status` / `status --json` (`afanctl.status.v1`); per-poll `state.json` (`afanctl.state.v1`) |
| Exit codes | (effectively exit-0; usage errors not distinguished) | 0 ok / 1 runtime / 2 usage; `selftest-panic` exits 101 by design |
| Hardware scope | Up to 10 fans, 6 CPUs, 64 temp inputs; CPU temps only | One fan, one machine class (A1708/`applesmc`); coretemp only by design, all path knowledge in `smc.rs` |
| Maintenance | Last release v2.4.0 (Apr 2023); open "needs a new maintainer" issue; effectively unmaintained | Actively developed here; hardware gate passed (doctor, roundtrip, panic, 1 h observe soak @ 0.05 % CPU / 2.4 MB, SIGKILL rescue, 600-sample compare, polkit hold, reboot) |
| License | GPL-3.0 | GPL-3.0-only |

---

## 2. Control algorithm in detail

### mbpfan: direction-gated quadratic

Per poll (`mbpfan()` loop):

```
new_temp = max(sensors) / 1000
temp_change = new_temp - old_temp

if new_temp >= max_temp:            fan = max
if new_temp <= low_temp:            fan = min
if temp_change > 0 and high < new < max:
    steps = (new-high)(new-high+1)/2
    fan = max(fan, min + steps*step_up)       # step_up ∝ 1/(max-high)(max-high+1)/2
if temp_change < 0 and low < new < max:
    steps = (max-new)(max-new+1)/2
    fan = min(fan, max - steps*step_down)
set_fan_speed(fan)   # skipped if == old_speed
```

Consequences:

- **Plateau freeze (PRD H2).** If temperature stops moving (`temp_change == 0`),
  neither branch fires and the fan holds whatever it had — e.g. after a
  cooldown the fan can sit ~2.5× above its own curve until the next delta.
  afanctl recomputes an **absolute target from `t_eff` every poll**, so a
  plateau converges to `f(t)` instead of freezing.
- **No hysteresis, no slew limit.** A 1 °C jitter across a step boundary moves
  the fan immediately, and a jump can go min→max in one poll. afanctl adds a
  3 °C hysteresis band and a 750 rpm/poll slew limiter (full sweep ≈ 5 s at
  1 Hz), plus an overshoot guard (`t_eff ≥ max−1` for 3 polls → `max_rpm`
  immediately, in every mode including `hold`).
- **Defaults:** `low/high/max = 63/66/86`, `polling_interval = 1`.

### afanctl: absolute curve + guards

```
t_eff = max(valid sensors)
t < low (= high−3)      → min_rpm
low ≤ t < high          → min_rpm (stay ramping until t < low: no flap)
high ≤ t < max          → lerp(min_rpm → max_rpm)
t ≥ max                 → max_rpm
+ slew: move ≤ 750 rpm toward target per poll
+ overshoot: t_eff ≥ max−1 ×3 polls → max_rpm now (all modes)
+ sensor loss ×3 polls  → ReturnToAuto
```

Defaults: `high/max = 66/86`, `min/max_rpm = 1200/6200` (clamped to the
hardware `fan1_min/fan1_max` = 1200/7200 on the A1708), `interval_s = 1`.

Use `doctor --compare N` to decide with data whether `curve` earns its keep
against the SMC firmware on your machine — it samples the SMC's own rpm in
`observe` mode and replays the same trace through afanctl's curve.

---

## 3. Safety: the reason afanctl exists

afanctl's design rule is **fail toward the firmware**. Three layers:

- **L1 — per-poll verify/re-assert** (`supervisor.rs`). Re-reads `fan1_manual`
  + tach every poll. Tracking error (> 150 rpm off last verified write) is
  re-asserted, never counted (a fan still slewing is not broken). Only
  mode-drift re-assert failures, write-syscall errors and register-echo
  failures feed the 3-strike ladder → AUTO + monitor-only. A separate stall
  detector (tach motionless 10 polls while off-target) catches a dead
  actuator. mbpfan has no equivalent: `set_fan_speed()` does one `pwrite` and
  updates `old_speed` unconditionally — a rejected write leaves its model of
  the world wrong (`mbpfan.c:410` class in PRD terms).
- **L2 — death path** (`safety.rs`). Pre-opened fd + panic hook + raw signal
  handlers restore AUTO in **one async-signal-safe `write(2)`**. Proven by
  `selftest-panic` (fixture + hardware gate). mbpfan's `SIGTERM` handler does
  buffered `fopen`/`fprintf` cleanup — a crash (`SIGSEGV`, `SIGKILL`, OOM)
  skips it and leaves the fan Manual (PRD C1).
- **L3 — systemd-first.** `Type=notify`, `WatchdogSec=15`, `Restart=always`,
  sandboxing. A hang gets `SIGABRT` → L2 → restart; crash-loops restart
  forever rather than dying Manual. Plus: sensor-loss → AUTO, invalid config
  → refuse to start, and unconditional startup reconcile (steals Manual back
  from *any* owner, including a running mbpfan — one supervisor owns the fan).

Also fixed by construction: the `pread`-failure stack corruption
(`buf[-1]`/`buf[16]`, `mbpfan.c:388-391`, PRD C2) — Rust bounds-checks it;
and the `high == max` validation hole (PRD H3) — afanctl rejects `high >= max`.

---

## 4. Config migration (`mbpfan.conf` → `afanctl.toml`)

```ini
# mbpfan
[general]
min_fan1_speed = 2000
max_fan1_speed = 6200
low_temp = 63
high_temp = 66
max_temp = 86
polling_interval = 1
```
```toml
# afanctl
[thresholds]
high = 66   # low is derived: high - 3  (mbpfan low_temp has no equivalent)
max  = 86   # must be <= 95 (Tjmax 100 - 5); high < max enforced
[curve]
min_rpm = 1200  # clamped to >= fan1_min at load
max_rpm = 6200  # clamped to <= fan1_max at load
[poll]
interval_s = 1  # 1..=12, must keep watchdog headroom (WatchdogSec=15)
```

Notes:

- mbpfan reads `min/max_fanN_speed` per fan; afanctl reads the hardware
  `fan1_min`/`fan1_max` at discovery and clamps to them.
- mbpfan `low_temp` is an independent knob; afanctl derives `low = high − 3`.
- mbpfan applies `polling_interval` with no upper bound; afanctl caps at 12 s
  so the watchdog (two pings per poll) can never starve.
- Unknown keys: mbpfan ignores silently; afanctl warns and ignores (missing
  *known* keys are fatal — a typo can't silently re-curve you).

---

## 5. Operations

| Task | mbpfan | afanctl |
|---|---|---|
| Install & do nothing | N/A (always drives once started) | `systemctl enable --now afanctl` → starts in `observe` |
| "Is my fan owned?" | Read sysfs by hand | `afanctl status` / `afanctl doctor` |
| Prove control is sane | Syslog + hope | `afanctl doctor --roundtrip`, `afanctl once --dry-run`, `doctor --compare 600` |
| Manual preset / slider | N/A | `afanctl hold <rpm>` (polkit: passwordless for `wheel` on `status/observe/curve/hold`) |
| External integration | None | `cmd.json` in, `state.json` + `status --json` out (versioned `v1` schemas) |
| Debug a stuck fan | `strace` / syslog | `status` shows `mode (monitor-only)`, `auto_restore_pending`, `recent_errors` |

---

## 6. Honest trade-offs (when mbpfan still wins)

- **Multi-fan / multi-CPU boxes.** mbpfan drives up to 10 fans; afanctl is
  single-fan by design (seam kept, not built).
- **Zero-interaction always-on.** mbpfan's unit drives immediately; afanctl
  defaults to `observe` and needs an explicit `afanctl curve` (or unit
  override) — deliberate, but one more step.
- **Footprint familiarity.** mbpfan is C with syslog and a PID file — every
  distro already knows how to run it. afanctl needs systemd with notify +
  watchdog for its full safety story.

If you stay on mbpfan, at minimum: pin `high < max`, back up `mbpfan.conf`,
and add an external watchdog that writes `0` to every `fanN_manual` when the
daemon dies — that external script is re-implementing afanctl's L2/L3 by hand.

---

## 7. Sources

- mbpfan source: `retrieve_sensors`, `retrieve_fans`, `set_fan_speed`,
  `get_temp` (`max`), `retrieve_settings` (`result != 0` fallback),
  `mbpfan()` loop (`temp_change` gates, quadratic `step_up`/`step_down`),
  `refresh_sensors` (`pread` path) —
  <https://github.com/dgraziotin/mbpfan/blob/master/src/mbpfan.c>
- mbpfan example config: <https://github.com/dgraziotin/mbpfan/blob/master/mbpfan.conf>
- afanctl requirements & defect analysis: `PRD.md` §1–§2 (C1/C2/H1–H3 classes)
- afanctl contracts: `DESIGN.md` §7 + Appendices A–D; safety model: `README.md`
