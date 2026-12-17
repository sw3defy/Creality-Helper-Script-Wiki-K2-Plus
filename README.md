# Creality K2 Plus - Helper Script Wiki

A complete wiki and helper script for the **Creality K2 Plus** and **K2 Plus Combo (with CFS)**.

Forked and adapted from the excellent [Guilouz Creality Helper Script Wiki](https://github.com/Guilouz/Creality-Helper-Script-Wiki) - rebuilt from the ground up for the K2 Plus architecture.

## Development update — 17 December 2026

**Core 0.3.60-dev / Recovery v63 is installed on our K2 Plus test printer.** Full Fluidd (1.38.1, port 4408), Full Mainsail (2.19.0, port 4409) and Camera Support (Option 05, go2rtc 1.9.15) are all active. Native Moonraker remains authoritative on port 7125. The latest controlled acceptance verified the approved installed component digest, preserved recovery v61–v63 and the stock reference, native readiness, dashboard connectivity, working JPEG snapshots on both frontend ports and no pending transaction. Earlier browser testing demonstrated simultaneous live video in both dashboards; the owner also confirmed the native Creality Print camera. Live playback was not re-tested during v63 acceptance.

### Faster installation and maintenance

The development priority is now **reducing the duration of every installation, update and feature lifecycle operation**, not merely passing the previous generous limits. The former preferred times are becoming mandatory maximums.

| Operation | Latest measured time | New maximum |
|---|---:|---:|
| Main menu startup | 3.061 s | 1 s |
| Core update through ready menu | 121.530 s | 30 s |
| Camera disable | 44.641 s | 15 s |
| Camera activation | 58.415 s | 15 s |
| Fluidd disable / activate (v61) | 19.060 / 50.518 s | 15 s each |
| Mainsail disable / activate (v61) | 10.604 / 33.577 s | 15 s each |

Core timing excludes initial package transfer (0.782 s) and the earlier pre-transfer gate; the internal updater took 108.363 s. Camera activation improved from 96.479 s on v62 to 58.415 s on v63. The new requirements also cover first core installation (60 s), submenu opening and return to menu (0.2 s each), and all ordinary feature install, activate, deactivate, update, repair and removal actions (15 s each). These are **development acceptance requirements, not achieved performance claims**. External downloads/transfers and user confirmation delays should be reported separately; local preparation, verification, installation and returning to a usable prompt must be measured. Integrity, ownership, native behavior, rollback and health checks must not be bypassed for speed.

The latest source candidate passed **529 automated tests on each of Python 3.9.25 and 3.15.2** ([CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/49917695290)); [physical acceptance record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/2313428c36a48f2a2e4b79d3aa40084ea8bef16f). Performance acceptance remains open. Next: optimize the shared installation and verification paths before moving on to Option 06.

**OrcaSlicer:** the owner confirmed the working configuration on the project printer uses the **Creality Print host type** with the printer address and **Mainsail as the Device UI on port 4409**. This supersedes the earlier unverified suggestion to switch the native upload host to Moonraker. Broader compatibility testing is still pending.

**Public installation and executable releases remain disabled.** Legacy script support is discontinued; there is no release date. The existing Home-Z safety hold and model-specific validation requirements remain in place.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

## Earlier development update — 12 December 2026

**Major milestone: both full dashboards and native Creality Print now have working camera feeds.**

On the project K2 Plus (firmware 1.1.8.0), the owner has opened the installed 0.3.49-dev menu. Options 03 Full Fluidd (4408), 04 Full Mainsail (4409), and 05 Camera Support are installed. Native Moonraker remains authoritative on 7125. Headless browser checks demonstrated advancing live video in both dashboards simultaneously and working snapshot endpoints. The owner separately confirmed native Creality Print and its camera feed still work. Mainsail's default mobile layout hides the camera widget; desktop dashboard video was verified.

[Camera evidence commit](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/790a218adc4cef3d8aaffab64389b3a55f774ec4) and [CI run](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/48925363942) (reported passing both Python jobs).

**Work in progress:** menu opening took approximately seven seconds by owner observation (internal metadata 1.243 s, rendering 0.018 s). The reported core update of 166.432 s exceeded the 120 s limit; Mainsail update of 101.537 s exceeded the 60 s limit. The targets at this historical checkpoint have since been tightened; see the latest update. Restore missing printer state, CFS presence/capacity, firmware build validation and stock integrity metadata without weakening checks or slowing startup unnecessarily. Remaining optional features and broader OrcaSlicer compatibility require separate validation.

Camera functionality is accepted for the tested configuration, not fleet-wide release acceptance. Public installation and executable releases remain disabled; legacy support is discontinued. Home-Z safety hold remains in place. No release date is announced.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

[Helper Script](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus) · [Development branch](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/tree/development/stock-first) · [Wiki repository](https://github.com/sw3defy/Creality-Helper-Script-Wiki-K2-Plus) · [Live Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

## Wiki

**[https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)**

## Helper Script

**[https://github.com/sw3defy/Creality-Helper-Script-K2-Plus](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus)**

## About

The K2 Plus has a fundamentally different architecture from the K1 Series:
- Different filesystem paths (`/mnt/UDISK/` instead of `/usr/data/`)
- Different service manager (OpenWrt procd instead of supervisorctl)
- Pre-installed Fluidd on port 4408
- Dual Z motors, CoreXY, 350x350x360mm build volume
- Heated chamber
- CFS (Color Filament System) multi-material support
- LIS2DW accelerometer (not ADXL345)

Historical hardware checks do not establish acceptance of the current redevelopment. The feature list describes historical scope, not current availability.

## Features

- Moonraker Extensions & Update Manager
- Fluidd & Mainsail web interfaces
- Fans Control, Useful Macros, Z-Offset, M600 support
- KAMP (Klipper Adaptive Meshing & Purging)
- Improved Shapers Calibrations
- Moonraker Timelapse
- Camera Support for Fluidd (WebRTC bridge via go2rtc)
- HelixScreen (modern touchscreen UI)
- OctoEverywhere, Mobileraker, Git Backup
- Backup & Restore of Klipper configuration

## Support

<a href="https://buymeacoffee.com/sw3defy"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="40"></a>

<a href="https://ko-fi.com/sw3defy"><img src="https://ko-fi.com/img/githubbutton_sm.svg" height="40"></a>

## Discussions

[Join the discussion](https://github.com/sw3defy/Creality-Helper-Script-Wiki-K2-Plus/discussions)

## Credits

- [Guilouz](https://github.com/Guilouz) - Original Creality Helper Script Wiki for K1 Series
- [DnG-Crafts](https://github.com/DnG-Crafts/K2-Camera) - K2 camera WebRTC discovery
- [vsevolod-volkov](https://github.com/vsevolod-volkov/K2Plus-entware) - Entware on K2 Plus (wget shim solution)
- [AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc) - Stream conversion software
- [prestonbrown/HelixScreen](https://github.com/prestonbrown/helixscreen) - Modern touchscreen UI for Klipper
- [Klipper](https://www.klipper3d.org) - 3D printer firmware
- [Moonraker](https://moonraker.readthedocs.io) - API server
- [Fluidd](https://docs.fluidd.xyz) - Web interface
- [Mainsail](https://docs.mainsail.xyz) - Web interface
- [KAMP](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging) - Adaptive meshing
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) - Wiki theme
