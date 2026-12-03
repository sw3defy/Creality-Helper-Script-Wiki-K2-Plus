!!! warning "Historical guidance — not current deployment instructions"
    This page may describe retired menu numbers, ports, service changes, or stock-file edits. The public installer is disabled. Follow the [current Stock First status](index.md) and do not apply old changes to a printer.

# Full Mainsail — K2 Plus

!!! danger "Current status — 3 December 2026"
    Public installation and executable release are disabled. The next development core (`0.3.8-dev`) corrects the Option 04 menu dispatch, and its offline regression suite passed 293/293 on Python 3.9.25 and 3.15.2. This does not mean Mainsail is installed or physically accepted on the printer. Target preflight and installation are pending explicit owner approval.

## Architecture requirements

- Official Mainsail v2.19.0 is assigned port **4409**.
- It must use original Creality Moonraker on **7125**; it must not replace Moonraker or Klipper.
- Full Fluidd uses **4408** through a separately owned reversible presentation; native Fluidd must return on 4408 when Full Fluidd is disabled or removed.
- Creality Print, the native touchscreen, CFS, native macros, configuration, calibration, services, camera paths, and motor protection retain priority.
- Camera integration is a separate **Option 05**; do not assume camera support is part of Option 04.

These are architectural requirements. They are not evidence of live service, browser, reboot, camera, or native-behavior acceptance.

## Development status

Mainsail's independently owned static server, authentication bridge, service identity, procd resources, ownership registry integration, transaction lifecycle, and recovery path are implemented and covered by offline tests. The menu dispatch correction is in the next development core. No printer contact or install was performed for this update. Any needed core/recovery migration must be checked first and separately approved.

The unresolved Home-Z motion incident suspends homing, movement, heating, calibration, CFS commands, and printing tests. Passive frontend checks may proceed only after the owner approves the bounded procedure and live preflight passes. Reboot, removal, reinstall, Fluidd routing changes, or any native service operation are separate approval gates.

## Historical guidance

Older content on this page described modifying `printer.cfg`, adding Mainsail includes, changing nginx/UI files, a prior camera injection, and retired menu numbers. Those instructions are historical and superseded. Do not edit native files, macros, configuration, firmware, services, or camera startup to enable Mainsail. See the current [project status](../index.md), [web-interface port requirements](../configurations/access-to-web-interface.md), and [camera feature](../configurations/configure-camera.md).
