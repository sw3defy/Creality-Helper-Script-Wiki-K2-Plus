# Access to Web Interface — current status

## Current scope — 19 December 2026

Full Fluidd uses 4408, Full Mainsail 4409 and native Moonraker 7125.

[Physical report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-physical-acceptance.md) · [Offline correction](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v81-functional-review.md)

Earlier instructions below are historical.

## Current scope — v80 offline

Full Fluidd uses 4408, Full Mainsail 4409 and native Moonraker 7125. Native Fluidd returns to 4408 when disabled.

Earlier instructions below are historical.

## Current scope — v79 offline

Full Fluidd uses 4408, Full Mainsail 4409, and native Moonraker 7125. Native Fluidd returns to 4408 when disabled.

Earlier instructions below are historical.

## Current scope — 18 December 2026

Full Fluidd uses 4408, Full Mainsail 4409 and native Moonraker 7125. Native Fluidd returns to 4408 when Full Fluidd is disabled or removed.

Earlier instructions below are historical. See the [current development status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/).

## Current port allocation

Full Fluidd uses 4408, Full Mainsail 4409 and native Moonraker 7125. Native
Fluidd returns to 4408 when Full Fluidd is disabled or removed. The v76
core update passed scoped frontend readiness and snapshot checks.

Earlier dated instructions below are historical. See the [current status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/).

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

The port requirements below describe the current Stock First architecture, not a released installation. The public installer remains disabled; do not change native networking or nginx manually.

| Service | Required address | Current evidence |
|---|---|---|
| Full Fluidd | `http://<printer-ip>:4408` | Installed; dashboard and live camera verified on test printer. |
| Full Mainsail | `http://<printer-ip>:4409` | Installed; desktop dashboard and live camera verified on test printer. |
| Native Creality Moonraker | `http://<printer-ip>:7125` | Remains authoritative. |
| Native Fluidd | Original native route on 4408 when Full Fluidd is disabled/removed | No separate native Fluidd port is required. |

Creality Print must keep all original native communication paths. Camera integration is handled separately by Option 05. Do not alter native nginx, port 80 routing, Creality services, or printer configuration to match historical instructions below this project.

## Development update — 12 December 2026

**Major milestone: both full dashboards and native Creality Print now have working camera feeds.**

On the project K2 Plus (firmware 1.1.8.0), the owner has opened the installed 0.3.49-dev menu. Options 03 Full Fluidd (4408), 04 Full Mainsail (4409), and 05 Camera Support are installed. Native Moonraker remains authoritative on 7125. Headless browser checks demonstrated advancing live video in both dashboards simultaneously and working snapshot endpoints. The owner separately confirmed native Creality Print and its camera feed still work. Mainsail's default mobile layout hides the camera widget; desktop dashboard video was verified.

[Camera evidence commit](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/790a218adc4cef3d8aaffab64389b3a55f774ec4) and [CI run](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/48925363942) (reported passing both Python jobs).

**Work in progress:** menu opening took approximately seven seconds by owner observation (internal metadata 1.243 s, rendering 0.018 s). The reported core update of 166.432 s exceeded the 120 s limit; Mainsail update of 101.537 s exceeded the 60 s limit. The targets at this historical checkpoint have since been tightened; see the latest update. Restore missing printer state, CFS presence/capacity, firmware build validation and stock integrity metadata without weakening checks or slowing startup unnecessarily. Remaining optional features and broader OrcaSlicer compatibility require separate validation.

Camera functionality is accepted for the tested configuration, not fleet-wide release acceptance. Public installation and executable releases remain disabled; legacy support is discontinued. Home-Z safety hold remains in place. No release date is announced.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

