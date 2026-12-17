# Access to Web Interface — current status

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

