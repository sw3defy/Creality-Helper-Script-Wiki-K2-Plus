# Safe update audit — November 2026

## Current development — 21 December 2026

Core 0.3.91-dev / Recovery v94 is installed on the development printer. The first pinned Git update succeeded; scoped native guards and service readiness passed, and existing feature states and recovery were preserved. The 97.723 s update exceeded the 30 s maximum. Public installation remains disabled. Current work focuses on simplifying installation while protecting native Creality files and native Moonraker. [Latest project status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/) · [Installation outcome](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/5a7be204739f5f9b72085e12522db2639adc1ca3). Earlier status and measurements below are historical.

Option 27 now supports pinned Git-based core and feature updates; comprehensive audits remain explicit diagnostic operations. The older read-only checker below is historical.

## Current scope — v79 offline

Option 27 checks public release information without installing.

Earlier instructions below are historical.

## Current scope — 18 December 2026

Option 27 checks public release information for supported installed add-ons without installing. Updates require separate authorization.

Earlier instructions below are historical. See the [current development status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/).

The K2 Plus Helper Script supports multiple independent add-ons. An entry in
`/mnt/UDISK/helper-script/.installed` records that an installer ran; it is **not**
evidence of the installed application version or of compatibility.

!!! warning "Current release gate — 28 November 2026"
    Option 1 (Moonraker Extensions) has passed 25/25 isolated lifecycle tests and all four repository test suites. Final transaction safety review and live deployment remain pending. On the inspected K2 Plus, existing object-processing corrections and metadata processing were verified; Mainsail v2.19.0 was updated and its camera checked in a browser. Fluidd replacement remains blocked by an overlay filesystem rename failure. Fresh activation, reboot persistence, physical CFS and printing are not yet validated. Native Moonraker Update Manager remains disabled; the separate Safe Update Manager is not released. See the [development regression report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/61ba25f1d5b8747503a2689d51ea32808bf4d117/docs/moonraker-option-1-regression-2026-11-28.md). Public installation remains suspended. Preserve the existing camera integration exactly.

## Read-only audit

After obtaining the reviewed Helper Script branch, run:

```sh
sh /mnt/UDISK/helper-script/scripts/check_updates.sh
```

This prints installed feature flags, the HelixScreen version from
`/opt/helixscreen/release_info.json`, local web interface information and
available stable upstream GitHub release tags when online. It does **not**
install, update, modify configuration, restart services, or reboot the printer.
A version marked `unknown` is not evidence that software is absent.

## Update policy

| Feature | Version source | Safety review before changing |
| --- | --- | --- |
| HelixScreen | `/opt/helixscreen/release_info.json` and upstream stable releases | Verify K2 package, firmware compatibility, backup and reboot procedure |
| Fluidd | Installed web assets and official release | Check K2 Moonraker and Nginx compatibility |
| Mainsail | Installed web assets and official release | Check K2 Moonraker and Nginx compatibility |
| KAMP | Installed files/source revision and upstream repository | Check purge moves, CFS, and slicer behavior |
| Moonraker Timelapse | Installed component revision and upstream repository | Check Moonraker dependencies and camera integration; do not alter camera support |
| Moonraker Extensions | Helper Script source and active Moonraker configuration | Do not blindly overwrite stock configuration |
| Fans, Useful Macros, M600, Z-offset | Active Klipper includes and Helper Script source | Check collisions with stock CFS loading, unloading, cutting and purge macros |
| Improved Shapers | Active Klipper config and Helper Script source | Check Creality firmware and LIS2DW support |
| Entware | `opkg --version` and package list | Review dependencies; no blanket upgrade |
| OctoEverywhere, Mobileraker | Actual installation state and upstream project | Check service compatibility |
| Git Backup | Helper Script source | Test restore from an isolated backup first |
| Camera Support | Protected | **No changes without explicit approval** |

### Printer-specific safeguards

- Back up active Klipper configuration, including `printer.cfg`'s
  `SAVE_CONFIG` section and calibrated CFS cutter position.
- Do not overwrite `motor_control.cfg` from a firmware ROM copy just because
  the files differ.
- Do not automatically rewrite `box.cfg` or `gcode_macro.cfg`. Macro naming
  and visibility require firmware-specific verification.
- Test CFS loading, unloading, cutting, purging, homing and endstop behavior
  after changes that can affect them.
- Do not power-cycle the printer during HelixScreen's first startup. Follow a
  verified reboot/recovery plan.
- Do not update by replacing the entire existing helper directory: local
  protected files and installation state may be lost.

**Status:** This is an audit procedure, not a certification that any upstream
release is safe for every K2 Plus firmware.

## Installer review — in progress

The maintenance branch has additional fail-safe changes:

- Entware removal no longer deletes all of `/opt`, which is shared with
  HelixScreen. An Entware-specific removal procedure remains to be designed.
- The HelixScreen update path now requires a second explicit confirmation,
  checks the updater's exit status, and offers a controlled reboot. **This does
  not establish compatibility of the newest HelixScreen with K2 Plus.**
- The legacy Moonraker installer is withdrawn. Its replacement lifecycle passes isolated regression tests; final review and live deployment remain pending.
- KAMP and Timelapse installers no longer automatically invoke that blocked
  Moonraker Extensions path when the dependency is missing. Their own upgrade
  paths still require review.

**Do not install this draft on a production printer yet.** These safeguards are development changes; no general production release has been made. Controlled hardware observations are described above.

## Fluidd and Mainsail — staged web-asset updates

The maintenance branch includes `scripts/web_ui_release.py`, which fetches
the official latest published release metadata, requires the user to type
`INSTALL`, downloads the selected release, validates archive paths and
size limits, and stages the new static files before replacing the web UI
directory. It preserves the previous directory as
`/usr/share/fluidd.previous-helper` or
`/usr/share/mainsail.previous-helper` for manual rollback.

The installer **does not edit nginx configuration, change camera routes, or
restart nginx, Moonraker, or Klipper**. A pre-existing rollback directory
blocks another update until a recovery plan is reviewed. It is deliberately
not an unattended update mechanism.

Mainsail v2.19.0 passed a controlled live update and browser camera check. Fluidd remains blocked because renaming the ROM-backed merged directory failed with EXDEV. Do not retry the directory-swap method on Fluidd.

## Moonraker configuration audit (menu option 27)

The maintenance branch now provides a **read-only** Moonraker audit
(`scripts/moonraker_audit.sh`). It reports the selected startup config,
the include directives in the stock and UDISK files, relevant sections, and
a direct two-file recursive-include pattern. It does not modify the
printer. This is a diagnostic, not a comprehensive Moonraker parser.

The replacement Moonraker Extensions install and remove paths have passed isolated ownership-aware lifecycle tests, but remain unreleased pending final review and hardware acceptance. KAMP and Timelapse **install,
upgrade and removal** are likewise blocked because the legacy scripts can
overwrite custom settings, duplicate sections or delete components whose
ownership is unknown. Their old implementations are retained for review
but must not be treated as validated upgrade procedures.

The main menu's previous automatic startup patch invocations have been
removed. No pre-existing printer boot hooks are removed automatically.

## Full installation test readiness — NOT YET READY (23 November 2026)

A full install-all test on a physical K2 Plus must **not** be attempted
from this draft branch. The review identified duplicate CHAMBER_* macros
between Fans Control and Useful Macros, possible collisions with stock
calibration commands, unverified M600/PAUSE_BASE behavior with CFS, and
firmware-dependent shaper and Z-offset commands. These feature installers
are now fail-closed while replacements are developed.

Fresh HelixScreen installation is also paused because the legacy path
downloads and executes an unverified HTTP script. The update path now
requires a reboot after a successful update. HelixScreen removal remains
blocked until the uninstall/recovery sequence is verified.

The Helper Script repository now includes offline shell-syntax and safety
invariant checks in `tests/test_safety.py`, triggered by a GitHub Actions
workflow. Passing static checks is necessary but **not sufficient** for
hardware testing.

**Hardware test entry criteria:** static checks pass; every intended
installer has an implemented, reversible and version-compatible path;
a full printer/firmware/config backup and verified recovery procedure
exist; the exact K2 Plus firmware and board revision are recorded; the
camera is confirmed working before and after; and CFS load, unload,
cut, purge, homing and printing are tested incrementally. Run one
feature at a time, never an unattended install-all sequence.

## K2 Plus Firmware Inspector — menu option 28

The development branch includes a read-only firmware inspector. Select
**28) K2 Plus Firmware Inspector (read-only)** to generate
`/tmp/k2-inspection.txt`. Retrieve the report through WinSCP and
**review it before sharing**. The inspector lists configuration file
paths, short SHA-256 digests, selected macro/extension section names,
and include references, and compares matching relative paths across
ROM, shared and active configuration trees.

The inspector does **not** read out full configuration contents or
write to the printer's persistent configuration. The report itself
is written to the temporary `/tmp` directory. It does not access
camera settings, restart services or perform installation.

**Limitations:** this is an initial inventory, not a full firmware
compatibility certification. Stock firmware configuration may live in
board-specific nested directories; relative-path comparison does not
automatically pair these with active files. Macro definitions outside
the scanned trees are not covered. Inspect the output for sensitive
path or macro names before uploading.

For first use without updating the installed Helper Script, transfer
`scripts/firmware_inspector.py` from the development branch to
`/tmp/firmware_inspector.py` using WinSCP, then run:

```sh
python3 /tmp/firmware_inspector.py > /tmp/k2-inspection.txt
```

Download `/tmp/k2-inspection.txt` with WinSCP. Do **not** replace
the installed Helper Script with this untested maintenance branch just
to run the inspector.

## Firmware Inspector v2 — include graph and collision detection

The inspector now omits timestamped `printer-YYYYMMDD_HHMMSS.cfg`
and `moonraker-YYYYMMDD_HHMMSS.conf` backup snapshots from the
inventory, walks literal Klipper `[include ...]` references starting
at `printer.cfg`, and reports duplicate `[gcode_macro NAME]`
definitions in the resolved include graph. Wildcard includes are
reported as unresolved rather than guessed. This is a **static
inspection**, not a live Klipper parser or compatibility test.

### Findings from first printer report (November 2026)

The uploaded inventory showed these macro-name collisions among
directly included files:

- `M106`: `gcode_macro.cfg` and `fans_control.cfg`
- `M107`: `gcode_macro.cfg` and `fans_control.cfg`
- `AUTOTUNE_SHAPERS`: `gcode_macro.cfg` and `shapers_calibration.cfg`

Do not automatically remove or replace either definition. Inspect
actual macro implementations, `rename_existing` usage, and the
live Klipper status before planning any repair. Preserve stock
CFS, camera, fan, homing, and print-start/end behavior.

The development menu explicitly labels guarded installation
features as **BLOCKED** while safety review is pending.


## Timelapse / Benchy nozzle-clogging investigation — 24 November 2026

Three failed Benchy prints ended with nozzle clogs, including with a Micro Swiss high-flow nozzle. The read-only investigation found 300 Timelapse frame commands in each of five Benchy G-code files. Current Timelapse settings have parking enabled but capture disabled, and its live pause/resume targets are `PAUSE_BASE` / `RESUME_BASE`, **not** Creality's full `PAUSE` / `RESUME` (which would lower nozzle target to 140°C). Causation and settings at the time of failure remain unverified. Keep Timelapse disabled pending further inspection. [Full evidence and next checks](timelapse-clogging-investigation-2026-11.md).
