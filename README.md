# Creality K2 Plus - Helper Script Wiki

A complete wiki and helper script for the **Creality K2 Plus** and **K2 Plus Combo (with CFS)**.

Forked and adapted from the excellent [Guilouz Creality Helper Script Wiki](https://github.com/Guilouz/Creality-Helper-Script-Wiki) - rebuilt from the ground up for the K2 Plus architecture.

**Development update — 5 December 2026**

Development remains active. Full Fluidd (4408) and Full Mainsail (4409) have reached passive connectivity milestones with native Moonraker (7125). A Fluidd update/recovery defect has been corrected and a disable/update/enable sequence verified on the test printer. Broader acceptance remains pending.

Camera Option 05 remains blocked pending authenticated live video and snapshot verification. Read-only investigation of unexpected Home-Z motion continues; the cause remains unresolved and physical motion testing is suspended.

Legacy support remains discontinued. Public installation and executable releases remain disabled. No release date is announced. Thank you for your patience while we work toward a reliable, reversible implementation that preserves native Creality functionality.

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
