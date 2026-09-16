# Installation

How to build, install, enable, upgrade, and uninstall `afanctl`. Two PKGBUILDs
ship in the source repo: `packaging/aur/` is the **published** package (built
from a released source tarball, mirrored to the AUR) and `packaging/` is the
**development** one (built from your working tree). Both install the same five
files. `afanctl.service`, the polkit rule `49-afanctl.rules` and
`afanctl.toml.default` live in `packaging/` and travel inside the release
tarball.

## Prerequisites

| Requirement | Detail |
|---|---|
| Machine | Pre-T2 Intel Mac with `applesmc` + `coretemp` (tested: MacBook Pro 2017 A1708, `MacBookPro14,1`). No `pwm*` attributes needed — `applesmc` does not expose them. |
| OS | Arch Linux (Omarchy) with systemd as PID1, kernel `7.2.3-arch1-3` at verification time. |
| Build tool | `extra/rust` 1:1.98.1 (`cargo 1.98.1`, `rustc 1.98.1`), `makepkg` (base-devel). |
| Privileges | `makepkg -si` and `systemctl enable/start`, `doctor --roundtrip`, `selftest-panic`, and any mode-changing verb against the live daemon need root (`sudo`/`pkexec`). Plain `status` reads work as a normal user against fixtures; against live `/sys` the L2-related `doctor` checks need root (see [[Diagnostics (doctor)]]). |
| Registry | Published as `afanctl` on the AUR (0.1.0, 2026-09-16) and as a tagged GitHub release. Re-verified free on AUR + crates.io at publish time (PRD Q1). The taken neighbours are `fanctl`/`macfanctl`/`smctl`. |

## Install from a package (AUR)

```sh
yay -S afanctl            # or paru -S afanctl
sudo systemctl enable --now afanctl
```

The AUR package is `packaging/aur/PKGBUILD` — it builds from the source tarball
attached to the release, not from a working tree, and it is the package the
Omarchy repository would build from.

Alternatively, install the package built by the release workflow:

```sh
gh release download --repo yadav-prakhar/afanctl --pattern 'afanctl-[0-9]*x86_64.pkg.tar.zst'
sudo pacman -U afanctl-[0-9]*x86_64.pkg.tar.zst
```

## Build from source (no install)

```sh
cd packaging && makepkg
```

This builds the release binary (`cargo build --release --locked`) and stages
the package without touching the system. Artifacts (`*.pkg.tar.zst`) are
untracked build outputs.

## Install from source

```sh
cd packaging && makepkg -si
```

What `package()` installs (see `packaging/PKGBUILD`):

| Path | Purpose | Mode |
|---|---|---|
| `/usr/bin/afanctl` | the binary | 755 |
| `/usr/lib/systemd/system/afanctl.service` | the systemd unit ([[systemd and Packaging]]) | 644 |
| `/etc/afanctl/afanctl.toml` | active config (from `afanctl.toml.default` on first install) | 644, pacman `backup=`-protected |
| `/usr/share/afanctl/afanctl.toml.default` | pristine default copy | 644 |
| `/usr/share/polkit-1/rules.d/49-afanctl.rules` | optional passwordless `pkexec` rule (wheel only) | 644 |

`backup=('etc/afanctl/afanctl.toml')` means pacman preserves your edits across
upgrades (kills the "missing≡0 / silently reset config" class).

## Enable and start (safe by construction)

The unit installs **disabled**, and its `ExecStart` is
`/usr/bin/afanctl daemon --mode observe` — so even after enabling, the daemon
writes nothing until you opt in:

```sh
sudo systemctl enable --now afanctl
systemctl status afanctl
afanctl status
sudo afanctl doctor
```

Expected healthy state after install: `mode: observe`, `fan1_manual = 0`, fan
~1200 rpm on the SMC curve, `doctor` all PASS (see [[Diagnostics (doctor)]]).

## The reinstall-then-restart discipline (non-negotiable)

**After EVERY package reinstall, restart the unit and confirm the loaded
build.** A fresh install without a restart silently keeps testing the old
binary — this cost one hardware round during the build.

```sh
sudo systemctl restart afanctl
sudo afanctl doctor            # includes the stale-binary check: FAIL/WARN if
                               # the running daemon predates the installed binary
```

`doctor`'s `running daemon matches installed binary` check detects "unit older
than the installed binary" (it compares daemon start time against the binary
mtime, with a `/proc/<pid>/exe` → `/usr/bin/afanctl` fallback). It does **not**
detect "package older than repo HEAD" — the restart discipline covers that gap.

## Upgrading

1. From the AUR: `yay -Syu` (or `sudo pacman -Syu` if you installed the release
   package). From a checkout: `cd packaging && makepkg -si`.
2. Restart: `sudo systemctl restart afanctl`.
3. Verify: `sudo afanctl doctor` (all PASS), `afanctl status` (mode/config as
   expected). Your `/etc/afanctl/afanctl.toml` edits survive via `backup=`.
4. If you edited the unit's `ReadWritePaths` or `ExecStart --mode`, re-apply
   with `sudo systemctl daemon-reload` after reinstall.

## Opting into control

```sh
sudo afanctl curve            # continuous curve control (writes cmd.json; daemon applies it)
sudo afanctl observe          # release back to firmware (always safe)
sudo afanctl hold 3000        # fixed 3000 rpm (clamped to fan1_min..fan1_max)
```

`/run` is tmpfs: after every reboot the machine is back on the SMC curve in
`observe`, regardless of what was commanded before. There is deliberately no
persisted mode across reboots (PRD §12).

## Uninstall / disable

```sh
sudo systemctl disable --now afanctl   # stop + disable; startup reconcile already restored AUTO
sudo pacman -R afanctl                 # remove package; backup config handling per pacman policy
cat /sys/devices/platform/applesmc.768/fan1_manual   # expect 0 (firmware owns the fan)
```

## Verifying the install

- `afanctl --version` → `afanctl 0.1.0`.
- `afanctl -h` → usage text (see [[CLI Reference]]).
- `afanctl status` → per-sensor temps, `t_eff`, mode, fan rpm/min/max, config
  provenance, recent errors.
- `sudo afanctl doctor` → 10 `PASS` lines, exit 0. Non-root run FAILs the
  write-mode checks **by design** (see [[Diagnostics (doctor)]] "Root required").
- `systemctl status afanctl` → `active (running)`, `READY` + watchdog armed in
  the journal.

## Troubleshooting install issues

| Symptom | Cause / fix |
|---|---|
| `makepkg` fails on missing `rust` | Install `extra/rust` (`sudo pacman -S rust`), verify `cargo --version` → 1.98.x. |
| `systemctl enable` survives but fan still manual after reboot | Reboot always lands in `observe`; if `fan1_manual` reads `1`, a foreign supervisor (e.g. mbpfan) or a stale `cmd.json` re-applied `curve` — `doctor`'s daemon-mode check names it. The daemon's startup reconcile unconditionally restores AUTO out of *any* Manual owner first. |
| `doctor` WARN `unit not installed` | Expected until `makepkg -si` installs the unit; WARN never blocks (exit stays 0). |
| `doctor` WARN `running daemon predates the installed binary` | You reinstalled without restarting — `sudo systemctl restart afanctl`. |
| Config error on first start | A present-but-broken `/etc/afanctl/afanctl.toml` refuses to start (never defaults silently). Every error names the key and the fix — see [[Configuration]]. |
