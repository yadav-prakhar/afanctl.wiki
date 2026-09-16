# Architecture and Internals

Crate layout, module contracts, frozen public signatures, error model, and the
engineering conventions that let parallel multi-model work converge.

## Crate layout

```text
afanctl/
├── Cargo.toml                 (deps = allowlist only; [lints.clippy] denies unwrap/expect/panic)
├── DESIGN.md                  (binding contracts + conventions — in-repo single source of truth)
├── DEVIATIONS.md / QUESTIONS.md (append-only cross-agent coordination logs)
├── src/
│   ├── main.rs       wiring only (init_tracing + cli::run dispatch)
│   ├── lib.rs        module root (cli, config, doctor, notify, policy, safety, smc, supervisor)
│   ├── cli.rs        verb dispatch, hand-rolled arg parser, human/JSON output formatting
│   ├── config.rs     typed TOML, validation, provenance (WATCHDOG_UNIT_SEC, MAX_INTERVAL_S)
│   ├── policy.rs     pure Controller state machine + all safety constants + MilliC
│   ├── smc.rs        sysfs adapter (ONLY path owner) + MockSmc + read-back-verify
│   ├── supervisor.rs run modes, poll loop, L1, command/state files, watchdog
│   ├── safety.rs     L2 death path (ONLY unsafe) + selftest
│   ├── notify.rs     hand-rolled sd_notify (READY/WATCHDOG/STATUS)
│   └── doctor.rs     diagnostics + curve comparison
├── tests/  (policy_traces.rs, integration.rs, schema.rs, pin_constants.rs, settle_window.rs)
├── tests/fixtures/sysfs/     (fake applesmc + coretemp trees)
├── packaging/ (afanctl.service, afanctl.toml.default, PKGBUILD, 49-afanctl.rules)
└── orchestration/ (LEDGER.md flight recorder, REVIEW-T9*.md ×4, instructions/)
```

## Public signatures (frozen; Appendix A)

- **Units:** `MilliC(pub i32)` (milli-°C, exactly as sysfs) until display;
  rpm are bare `u32` (hw max 7200). No bare `i32` temps or stringly-typed
  values cross module boundaries.
- **smc.rs:** `FanMode { Auto, Manual }`, `FanState { rpm, mode }`,
  `SensorReading { label, milli_c: Option<MilliC> }`, `SmcError`
  (`NotFound`/`Read`/`Write`/`VerifyFailed{wrote, read_back}`/`InvalidValue`),
  `trait Smc { read_sensors, read_fan, hw_min_rpm, hw_max_rpm, write_speed,
  set_mode, panic_fd }`, `SysfsSmc::open(root)`, `MockSmc::new(hw_min,
  hw_max)` + fault setters, `layout_changed()` hook.
- **config.rs:** `Config { high_c, max_c, min_rpm, max_rpm, interval_s }`,
  `ConfigError::{Parse, Io, Invalid{key, reason, fix}}`,
  `from_toml`/`load` (missing file → defaults)/`validate(hw)`/`defaults()`,
  `ResolvedConfig { config, low_c = high − 3 }`.
- **policy.rs:** the 14 constants ([[Control Policy]]),
  `Decision::{Observe, SetSpeed, EscalateMax, ReturnToAuto}`,
  `Controller::{new, step_curve, step_hold, step_hold, step_observe, t_eff}`.
- **supervisor.rs:** `RunMode::{Observe, Curve, Hold(u32)}`,
  `StepReport{mode, t_eff, decision, applied_rpm, verified, notes}`,
  `Supervisor::{new(smc, cfg, start, paths), step_once, run}`,
  `RuntimePaths{cmd, state, config_source}`.
- **safety.rs:** `install_death_path(panic_fd)`, `arm_test_panic() -> !`.
- **notify.rs:** `sd_ready/sd_watchdog/sd_status(msg) -> bool`.
- **doctor.rs:** `run(sysfs_root, config_path, roundtrip, compare_secs, json)
  -> i32` (+ private `run_at` test seam); `--json` renders Appendix C as
  `afanctl.doctor.v1`.

Deviations from these signatures were never silent: each was logged in
`DEVIATIONS.md` (old → new → why → affected tasks) and ruled by the
orchestrator (e.g. D1 `InvalidValue` display, D-T6-1 `doctor::run` + `json`,
D-T8-1 `selftest-panic` L2-arming, F14 `RuntimePaths.config_source`).

## Error model

One `thiserror` enum per module (`ConfigError`, `SmcError`, `SupError`).
Library code returns `Result`; no `unwrap`/`expect` outside tests and
`main.rs` (clippy-gated). Error messages name the path/key and the fix;
`tracing` macros only — no `println!` outside `cli.rs` output formatting.

## Conventions (§8, binding)

- Rust edition 2021; no async; no threads beyond the main loop (`Send` on
  `Smc` is for the trait's future, not spawning).
- `cargo fmt` default, no customization. `//!` module doc on every file (≤10
  lines, contract + invariants). Public items documented. Safety-critical
  lines carry `// SAFETY:` / `// INVARIANT:` comments.
- `unsafe` only in `safety.rs`.
- Every state-changing `smc` write goes through write-verify; never update
  logical state from an unverified write.
- Tests: units co-located (`#[cfg(test)]`); cross-module in `tests/`. Every
  testable behavioral claim has a test.
- Build-process safety: never write real `/sys` in development; never run the
  daemon against real hardware except in the supervised gate, user present.
- File ownership per task card; `DEVIATIONS.md`/`QUESTIONS.md` as the only
  cross-agent channel; LOC budget ±20% = stop and report.
