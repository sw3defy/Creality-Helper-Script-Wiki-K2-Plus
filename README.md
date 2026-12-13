# Creality K2 Plus - Helper Script Wiki

A complete wiki and helper script for the **Creality K2 Plus** and **K2 Plus Combo (with CFS)**.

Forked and adapted from the excellent [Guilouz Creality Helper Script Wiki](https://github.com/Guilouz/Creality-Helper-Script-Wiki) - rebuilt from the ground up for the K2 Plus architecture.

## Development update — 13 December 2026

**Core performance acceptance and OrcaSlicer compatibility investigation.** On the project K2 Plus the installed development baseline is **core 0.3.54-dev / recovery v57**, with Full Fluidd 1.38.1 (4408), Full Mainsail 2.19.0 (4409), camera/go2rtc 1.9.15 and authoritative native Moonraker (7125). The accepted physical core update reached its ready interactive menu in **112.989 seconds** (PASS against 120-second maximum; 30-second preferred goal not yet met). Mandatory operation-scoped pre/post native stock checks consumed **53.906 seconds** combined and remain protected.

**Menu startup:** two standalone launches took **3.415 s** (above the 3-second maximum) and **2.603 s** (PASS); this variance is not yet explained by controlled cold/warm measurements. The installed menu correctly showed firmware build `PHYSICALLY VERIFIED` against the approved reference, printer `STANDBY`, CFS `1 CONNECTED` with capacity `4`, and stock integrity `NOT AUDITED`. The latter refers to the current **comprehensive** audit; successful operation-scoped checks are not equivalent.

**Source-only improvement (not yet installed):** a validated historical integrity-record line now includes past result, recorded scope, and UTC timestamp, without treating historical records as live safety guards. Older records with unknown scope remain labeled `UNKNOWN`. Source commit [56b6724](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/56b672464299a45a3b97e4a63231d2402ed8f1f8) passed 498 tests under both supported CI Python jobs; final [handover commit 50aaea9](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/50aaea9011e8ebd22bc7796848a7dc9e05e31f1d) passed [Actions run 49037477856](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/49037477856).

**OrcaSlicer upload 4409:** installed Orca build metadata `02.00.00.31` has a saved connection with `printer_agent_id=crealityprint`. Retained logs show Creality-specific requests returning HTTP 404 through the Moonraker-backed Mainsail route. Standard Moonraker file uploads through both 4408 and 4409 passed prior tests. The likely correction is to select Orca's built-in **Moonraker** agent for the Mainsail connection; this remains an **unverified client-side UI change and upload-only retest**. No Orca profile, printer or native service was changed. Do not start a print solely for this check.

**Camera:** simultaneous advancing video in both dashboards and working snapshots were previously verified; native Creality Print camera was separately confirmed by the owner. After the latest core-only update, both snapshot routes returned valid JPEGs but live video was not freshly watched.

**Boundaries:** Public installers/executable releases remain disabled; old installer support is discontinued. Home-Z safety hold and model-specific validation requirements remain. Broader release acceptance, startup consistency and Orca client upload acceptance are pending. No release date is announced.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

## Earlier development update — 12 December 2026

**Major milestone: both full dashboards and native Creality Print now have working camera feeds.**

On the project K2 Plus (firmware 1.1.8.0), the owner has opened the installed 0.3.49-dev menu. Options 03 Full Fluidd (4408), 04 Full Mainsail (4409), and 05 Camera Support are installed. Native Moonraker remains authoritative on 7125. Headless browser checks demonstrated advancing live video in both dashboards simultaneously and working snapshot endpoints. The owner separately confirmed native Creality Print and its camera feed still work. Mainsail's default mobile layout hides the camera widget; desktop dashboard video was verified.

[Camera evidence commit](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/790a218adc4cef3d8aaffab64389b3a55f774ec4) and [CI run](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/48925363942) (reported passing both Python jobs).

**Work in progress:** menu opening took approximately seven seconds by owner observation (internal metadata 1.243 s, rendering 0.018 s). The reported core update of 166.432 s exceeded the 120 s limit; Mainsail update of 101.537 s exceeded the 60 s limit. Existing preferred targets remain unchanged. Restore missing printer state, CFS presence/capacity, firmware build validation and stock integrity metadata without weakening checks or slowing startup unnecessarily. Remaining optional features and OrcaSlicer compatibility require separate validation.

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
