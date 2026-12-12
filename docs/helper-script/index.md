# Helper Script — current development status

!!! danger "Not a public release"
    The public installer remains disabled. Do not follow old commands in historical pages to install or modify a printer. Current development code is for offline validation until each physical acceptance is separately authorized and passed.

**Stock First** means native Creality firmware, Moonraker, Klipper, macros, configuration, calibration, CFS, motor protection, services, touchscreen and Creality Print retain priority. Add-ons must be independently owned, reversible, integrity checked, and must not replace stock behavior.

## Development update — 12 December 2026

**Major milestone: both full dashboards and native Creality Print now have working camera feeds.**

On the project K2 Plus (firmware 1.1.8.0), the owner has opened the installed 0.3.49-dev menu. Options 03 Full Fluidd (4408), 04 Full Mainsail (4409), and 05 Camera Support are installed. Native Moonraker remains authoritative on 7125. Headless browser checks demonstrated advancing live video in both dashboards simultaneously and working snapshot endpoints. The owner separately confirmed native Creality Print and its camera feed still work. Mainsail's default mobile layout hides the camera widget; desktop dashboard video was verified.

[Camera evidence commit](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/790a218adc4cef3d8aaffab64389b3a55f774ec4) and [CI run](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/48925363942) (reported passing both Python jobs).

**Work in progress:** menu opening took approximately seven seconds by owner observation (internal metadata 1.243 s, rendering 0.018 s). The reported core update of 166.432 s exceeded the 120 s limit; Mainsail update of 101.537 s exceeded the 60 s limit. Existing preferred targets remain unchanged. Restore missing printer state, CFS presence/capacity, firmware build validation and stock integrity metadata without weakening checks or slowing startup unnecessarily. Remaining optional features and OrcaSlicer compatibility require separate validation.

Camera functionality is accepted for the tested configuration, not fleet-wide release acceptance. Public installation and executable releases remain disabled; legacy support is discontinued. Home-Z safety hold remains in place. No release date is announced.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

## Port architecture

| Component | Required port | Status |
|---|---:|---|
| Full Fluidd | 4408 | Owner-reported working on target; broader acceptance pending. |
| Full Mainsail | 4409 | Owner-reported working on target; broader acceptance pending. |
| Native Creality Moonraker | 7125 | Remains authoritative; do not replace for frontend compatibility without evidence. |
| Native Creality Fluidd | Restored on original 4408 route | No separate port. A disable/remove operation must restore it. |
| Camera integration | Option 05, separate | Not implied by either frontend feature. |

Older references to Fluidd 8088, native Fluidd 8090, menu option numbers, editing nginx or printer configuration, and port-80 replacement are historical and superseded.

## Evidence status

- **Implemented and offline tested:** Fluidd route metadata, ownership, supervisor integration, route health and restoration/recovery paths; offline tests use synthetic data and a private Linux namespace.
- **Remaining acceptance:** broader native behavioral parity, reboot and recovery coverage for the current configuration.
- **Safety hold:** unexplained Home-Z rearward motion and motor fault. No physical movement testing until separately resolved and authorized.
- **Public install/release:** disabled.

See the [Stock Reference Library](stock-reference-library.md), [Stock Integrity Checker](stock-integrity-checker.md), [Recovery and Complete Uninstall](recovery.md), and the feature pages. The [development changelog](../changelog.md) records evidence provenance.
