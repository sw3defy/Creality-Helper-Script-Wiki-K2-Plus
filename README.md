# Creality K2 Plus - Helper Script Wiki

A complete wiki and helper script for the **Creality K2 Plus** and **K2 Plus Combo (with CFS)**.

Forked and adapted from the excellent [Guilouz Creality Helper Script Wiki](https://github.com/Guilouz/Creality-Helper-Script-Wiki) - rebuilt from the ground up for the K2 Plus architecture.

**Development update — 11 December 2026**

Full Fluidd (4408) and Full Mainsail (4409) have demonstrated concurrent operation with Creality Print during extended printing. Broader acceptance remains pending.

The owner reports that core 0.3.31-dev / recovery v33 is installed, Mainsail live camera preview works after repair, and native Creality camera access remains functional. Fluidd camera preview and automatic dashboard integration are not accepted. The core update took approximately 22 minutes and camera repair approximately 45 minutes after confirmation; these timings are unacceptable.

**Development priority: complete core architecture redesign.** Physical installations, updates and repairs are suspended until performance is corrected and the owner authorizes validation. The new shared transaction engine must use scoped verification, feature-specific staging, reusable recovery assets, real progress reporting and targeted tests without compromising native behavior or independent recovery.

Performance targets (preferred / maximum, excluding external download and user input time): startup 1/3 seconds; submenu and return 0.2/1 seconds; install/update/repair 15/60 seconds; core update 30/120 seconds; first installation including stock reference 60/120 seconds. These are requirements, not achieved benchmarks. Physical acceptance remains pending.

Camera dashboard integration, OrcaSlicer upload compatibility and remaining menu options follow the redesign. Home-Z remains unresolved and motion testing suspended. Legacy support is discontinued; public installation and executable releases remain disabled. No release date is announced. Thank you for your patience and contributions.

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
