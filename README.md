## 🎄 Merry Christmas from Sw3Defy! — 24 December 2026

To everyone following the K2 Plus Helper Script project: Merry Christmas, and thank you for your patience, feedback and support!

We've made substantial progress toward our first public release. The development printer is running **Core 0.3.109-dev / Recovery v99**, with independent Git-based updates, a redesigned 23-option menu and installation/removal progress indicators. Fourteen options have passed their documented acceptance scope, including the full Fluidd and Mainsail frontends, live camera video and snapshots, Entware and configuration backup. Timelapse is active with automatic capture and rendering; OctoEverywhere and Mobileraker are installed and awaiting account pairing.

Our remaining work is to complete the final feature integrations and physical acceptance, then significantly reduce installation times. A Better Input Calibration and Advanced Klipper Macros are registered but still await safe activation. We will not compromise native Creality functionality or recovery to rush the release.

**v1.0.0 is not yet released, and public installation remains disabled.** We're excited to share the finished project when it is ready.

Wishing you and your families a wonderful Christmas and happy printing!

— Jimmy / Sw3Defy

[Current acceptance status](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md) · [Live Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

---

## Current project status — 24 December 2026

**Core 0.3.109-dev / Recovery v99 is installed on the development printer. Public installation remains disabled.** Direct Git updates and the consecutive 23-option interface are active. Latest update: 32.963 s through the ready menu (30 s maximum); scoped native protection passed and no pending journal was detected. Feature installation speed optimization is deferred until functional acceptance is finished.

14 options have passed their recorded scope. Camera works in both frontends. Calibration and advanced macros are registered but not yet active; Timelapse is enabled, with recording/export pending normal use. OctoEverywhere and Mobileraker are active, awaiting pairing. Private GitHub backup, an approved native restore, final Stock Mode and Complete Uninstall remain pending. Home-Z and native reload safety requirements remain in place.

[Development release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.109-dev) · [23-option acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md) · [Native startup guidance](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/native-startup-activation.md)


---

**Historical development records below:** versions, option numbers, examples and installation instructions are retained as evidence, not current deployment instructions.

> **Release preparation — 21 December 2026:** Public installation remains disabled. Core 0.3.99-dev / Recovery v96 remains installed; the 0.3.100-dev interface is offline. The earlier v1.0.0 draft is superseded. The owner has requested complete feature review, native Klipper input calibration, live printer/CFS information and final clean-install acceptance. Additional macros are research proposals only.

[Current interface and acceptance plan](docs/helper-script/interface.md). Earlier versions and installation instructions below are historical.

# Creality K2 Plus - Helper Script Wiki

## Development update — 21 December 2026

**Core 0.3.92-dev / Recovery v95 is installed on the development K2 Plus.** The guarded Git update completed and returned to the menu. Scoped native protection passed, Klipper and Moonraker were ready, and no transaction remained pending. Installed feature data and retained recovery were preserved.

Option 27 uses pinned Git fetch and fast-forward in independent Helper Script-owned checkouts. Native Creality files, user data and independent recovery stay outside Git. Option 17 provides guided private GitHub backup setup; live synchronization and external account pairing still require separate authorization.

The complete update took **132.205 seconds**, exceeding the **30-second** maximum. The v94-to-v95 migration used the previously installed updater. The new scoped verification changes apply to subsequent updates, whose performance remains unmeasured.

[Development release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.92-dev) · [Git architecture](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/modular-git-architecture.md)

**Public installation remains disabled.** Earlier status and instructions below are historical.

A complete wiki and helper script for the **Creality K2 Plus** and **K2 Plus Combo (with CFS)**.

Forked and adapted from the excellent [Guilouz Creality Helper Script Wiki](https://github.com/Guilouz/Creality-Helper-Script-Wiki) - rebuilt from the ground up for the K2 Plus architecture.

## Development update — 18 December 2026

**Core 0.3.67-dev / Recovery v70 is installed on our K2 Plus test printer.** The controlled update preserved the approved stock reference and retained recovery bundles. Native Klipper/Moonraker readiness, Full Fluidd (1.38.1, port 4408), Full Mainsail (2.19.0, port 4409) and Camera Support (Option 05, go2rtc 1.9.15) passed scoped functional checks, including JPEG snapshots on both dashboard ports. Native Moonraker remains authoritative on port 7125. Earlier browser testing demonstrated simultaneous live video in both dashboards, and the owner confirmed native Creality Print camera access. Live playback was not repeated for the v70 update.

### Performance progress

| Operation | Measured on v70 | Mandatory maximum | Result |
|---|---:|---:|---|
| Standalone menu startup | 0.871 s | 1 s | PASS |
| Option 19 configuration backup | 7.843 s | 15 s | PASS |
| Core update (internal) | 69.962 s | 30 s | FAIL |

The complete update time was not retained due to a controller reporting error; the internal update alone exceeded the limit. The reporting defect has been corrected offline. The previous v63 menu startup was 3.061 s. The remaining mandatory limits are 0.2 s for submenu opening and return, 15 s for each ordinary feature install/activate/deactivate/update/repair/remove, 60 s for first installation and 5 s for health checks. Earlier feature lifecycle timings remain historical; these limits are not blanket acceptance claims. We continue to improve shared performance without bypassing integrity, authentication, ownership or recovery safeguards.

### Features and roadmap

| Option | Current development status |
|---|---|
| 03 Full Fluidd | Installed and functionally verified within the tested scope |
| 04 Full Mainsail | Installed and functionally verified within the tested scope |
| 05 Camera Support | Installed; earlier live-video evidence and current snapshot checks |
| 19 Configuration backup | Physically tested: private archive, verified hashes and permissions; no restoration performed |
| 27 Add-on update checker | Read-only implementation passes offline tests; target network compatibility pending |
| 12 Timelapse | Lifecycle and independent recovery developed offline in v71; native loader/configuration compatibility prevents activation. A separate passive approach is being evaluated. |
| 13 HelixScreen | Separate-desktop launch planner developed offline; on-printer integration remains locked to preserve the original screen and native AI functionality. |

Redundant options 06, 07, 08, 10 (KAMP), 18, 21, 22, 23 and 30 have been retired without renumbering the remaining menu options or removing native functionality. Our goal is meaningful additional functionality, not duplicated native features. Revert to Stock (31) and Complete Uninstall (32) remain essential.

The unreleased **Core 0.3.68-dev / Recovery v71** review candidate has not been installed. The latest development checkpoint passed **616 tests on each of Python 3.9.25 and 3.15.2** ([CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50255384238)). Offline tests do not establish physical acceptance. [v70 acceptance report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v70-physical-acceptance.md) · [Development checkpoint](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/4037aabe08b6bd35c1e7025a976ca4e7719c0d53).

**OrcaSlicer:** the owner-confirmed working configuration on the project printer uses the **Creality Print host type** with the printer address and **Mainsail as Device UI on port 4409**. Broader compatibility remains pending.

**Public installation and executable releases remain disabled.** Legacy script support is discontinued. No release date is announced. Model-specific validation and the existing motion safety hold remain in place.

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

See the current development status above. Earlier feature lists describe historical scope. Full Fluidd, Full Mainsail, Camera Support, Timelapse panels and configuration backup have scoped prior acceptance. Live Timelapse export, cloud pairing, GitHub synchronization and on-printer HelixScreen retain their documented limitations.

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
