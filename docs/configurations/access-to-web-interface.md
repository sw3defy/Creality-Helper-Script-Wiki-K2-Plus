# Access to Web Interface — current status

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

**Work in progress:** menu opening took approximately seven seconds by owner observation (internal metadata 1.243 s, rendering 0.018 s). The reported core update of 166.432 s exceeded the 120 s limit; Mainsail update of 101.537 s exceeded the 60 s limit. Existing preferred targets remain unchanged. Restore missing printer state, CFS presence/capacity, firmware build validation and stock integrity metadata without weakening checks or slowing startup unnecessarily. Remaining optional features and OrcaSlicer compatibility require separate validation.

Camera functionality is accepted for the tested configuration, not fleet-wide release acceptance. Public installation and executable releases remain disabled; legacy support is discontinued. Home-Z safety hold remains in place. No release date is announced.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

