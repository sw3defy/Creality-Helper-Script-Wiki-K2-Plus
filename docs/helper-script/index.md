# Helper Script — current development status

!!! danger "Not a public release"
    The public installer remains disabled. Do not follow old commands in historical pages to install or modify a printer. Current development code is for offline validation until each physical acceptance is separately authorized and passed.

**Stock First** means native Creality firmware, Moonraker, Klipper, macros, configuration, calibration, CFS, motor protection, services, touchscreen and Creality Print retain priority. Add-ons must be independently owned, reversible, integrity checked, and must not replace stock behavior.

## 11 December 2026 — Architecture redesign and installation freeze

Owner-reported core update took approximately 22 minutes; camera repair approximately 45 minutes after confirmation. Mainsail live preview and native camera access work according to the owner; Fluidd camera and dashboard integration remain pending. Physical installations and updates are suspended. Complete core redesign is the priority: scoped transactions, independent recovery, real progress and targeted tests. Feature installation target 15 seconds preferred, 60 maximum; core update 30/120 seconds, excluding external download and user input. Targets are not verified performance.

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
- **Not physically accepted:** K2 nginx worker access, OpenWrt mounts, procd supervision on target, reboot behavior, frontend behavior against the target runtime, and native behavioral parity.
- **Safety hold:** unexplained Home-Z rearward motion and motor fault. No physical movement testing until separately resolved and authorized.
- **Public install/release:** disabled.

See the [Stock Reference Library](stock-reference-library.md), [Stock Integrity Checker](stock-integrity-checker.md), [Recovery and Complete Uninstall](recovery.md), and the feature pages. The [development changelog](../changelog.md) records evidence provenance.
