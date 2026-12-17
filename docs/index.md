# Creality K2 Plus — Stock First development

!!! danger "Status updated 17 December 2026 — no public installation"
    Public installation and executable releases are disabled. The current development branch is not a production installer. Historical instructions elsewhere in this site may describe retired menu layouts, ports, or stock modifications; do not use them to deploy the current development architecture.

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

## Earlier development update — 12 December 2026

**Major milestone: both full dashboards and native Creality Print now have working camera feeds.**

On the project K2 Plus (firmware 1.1.8.0), the owner has opened the installed 0.3.49-dev menu. Options 03 Full Fluidd (4408), 04 Full Mainsail (4409), and 05 Camera Support are installed. Native Moonraker remains authoritative on 7125. Headless browser checks demonstrated advancing live video in both dashboards simultaneously and working snapshot endpoints. The owner separately confirmed native Creality Print and its camera feed still work. Mainsail's default mobile layout hides the camera widget; desktop dashboard video was verified.

[Camera evidence commit](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/790a218adc4cef3d8aaffab64389b3a55f774ec4) and [CI run](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/48925363942) (reported passing both Python jobs).

**Work in progress:** menu opening took approximately seven seconds by owner observation (internal metadata 1.243 s, rendering 0.018 s). The reported core update of 166.432 s exceeded the 120 s limit; Mainsail update of 101.537 s exceeded the 60 s limit. The targets at this historical checkpoint have since been tightened; see the latest update. Restore missing printer state, CFS presence/capacity, firmware build validation and stock integrity metadata without weakening checks or slowing startup unnecessarily. Remaining optional features and broader OrcaSlicer compatibility require separate validation.

Camera functionality is accepted for the tested configuration, not fleet-wide release acceptance. Public installation and executable releases remain disabled; legacy support is discontinued. Home-Z safety hold remains in place. No release date is announced.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

[Helper Script](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus) · [Development branch](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/tree/development/stock-first) · [Wiki repository](https://github.com/sw3defy/Creality-Helper-Script-Wiki-K2-Plus) · [Live Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

## Current architecture requirements

- Full Fluidd: **4408**, presented through a reversible, independently owned route using the existing native listener.
- Full Mainsail: **4409**.
- Native Creality Moonraker: **7125**, remaining authoritative.
- When Full Fluidd is disabled or removed, native Fluidd must be restored on its original **4408** route. Native Fluidd does not have a separate current port allocation.
- Creality Print keeps its original native communication paths. Native touchscreen, CFS, firmware, macros, configuration and services retain priority.
- Camera integration is a separate feature under **Option 05**; it is not silently bundled with a frontend.

These are architectural requirements. Reported target milestones and remaining acceptance limitations are recorded below.

## Verified development status

On 6 December, the owner reported approximately 12 successful hours of a 16-hour print with both full frontends and Creality Print open concurrently. This is owner-reported practical evidence, not a completed print or full release acceptance. [Development update](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/issues/20#issuecomment-7464776602).

The 5 December development checkpoint recorded Full Fluidd v1.38.1 on 4408, Full Mainsail v2.19.0 on 4409, and native Moonraker on 7125. The owned Option 05 camera service and webcam entry were present on the test printer. **At that historical checkpoint, camera acceptance was blocked.** Live video and snapshots were unverified in both frontends. Mainsail's preview was waiting for native authorization, and Fluidd's camera profile was disabled. This is historical evidence; see the latest update above for current results. [Development evidence](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/1058dddab188c3f436d4b125f5a5378429a81fb2)

On 4 December 2026, the project test printer reportedly accepted core 0.3.8-dev, recovery v13, Full Fluidd on 4408 and official Mainsail v2.19.0 on 4409. Initial Mainsail connectivity failed because API/WebSocket requests returned the frontend page instead of reaching native Moonraker. The routing correction forwards requests to native Moonraker on 7125. Development testing reported successful browser dashboard, temperatures, files, native macros and read-only WebSocket printer objects. [CI run 47309036951](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47309036951) passed for commit eea17c6. Uploads, settings persistence, reboot persistence, menu status and broader acceptance remain unverified. No physical motion or heating was performed; public installation remains disabled.

As of 3 December 2026, the Full Fluidd 4408 presentation lifecycle has been implemented and exercised offline with synthetic references, ownership registries, private Linux bind mounts, service fixtures and recovery tests. The next development core package is `0.3.8-dev`; it fixes the Option 04 Mainsail menu dispatch so it reaches the existing independently owned Mainsail lifecycle on port 4409. This wiring correction is not a printer installation or acceptance. GitHub Actions run [47186300940](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47186300940) passed all 293 tests on Python 3.9.25 and 3.15.2 with Node.js and no skips. Earlier focused routing evidence is recorded below. These checks do not prove K2 nginx, OpenWrt overlay, procd, target filesystem, frontend/native behavioral parity, or physical startup compatibility.

A previous physical Home-Z operation caused unexpected rearward motion, motor grinding and a Creality resistance fault. The cause remains unresolved. Physical motion testing is suspended. Historical physical tests do not accept the current frontend implementation.

## Home-Z incident — independent reports and native firmware findings

**The Helper Script has not been established as the cause.** Comparable failures have been reported independently, including during initial setup of a newly purchased K2 Plus. The reports do not establish an identical root cause or certify every printer as unmodified.

- [New K2 Plus, March 2025](https://forum.creality.com/t/just-got-new-k2-cfs-and-seems-to-be-completely-busted-any-help-would-be-appreciated/35113): severe homing noise during initial setup, with CY2577, CM2789 and CX2573.
- [Wrong-direction homing, September 2025](https://forum.creality.com/t/creality-k2-plus-thrashing/45217): hard collisions and an owner's report of reduced frequency with beta firmware intended to address motor direction.
- [Rear-corner collision, December 2024](https://forum.creality.com/t/extruder-collision-with-back-inset-corner/25926): calibration collision and CM2789.
- [Grinding and axis errors, April 2025](https://forum.creality.com/t/x-and-y-axis-errors-need-help-and-advice/35830): grinding and multiple homing errors; a damaged pulley was also reported.
- [Official Creality error-code guide](https://store.creality.com/au/blogs/all/creality-k2-plus-error-code-guide): manufacturer troubleshooting reference.

Our earlier native firmware review found that stock G28 can invoke LEAVE_FLUSH_AREA before parsing requested axes. Its direct single-motor move is not equivalent to pure rearward Y travel on CoreXY. The expected LEAVE_FLUSH_AREA log marker was absent from the incident evidence, so this path is not a confirmed trigger. A Home-Z request does not necessarily imply Z-only motion.

Native firmware, motor control and mechanical causes remain plausible. No causal link to the Helper Script has been demonstrated, and the root cause remains unresolved. Physical motion testing remains suspended. Do not repeatedly reproduce collisions or bypass resistance protections; preserve logs and contact Creality support.

## Public status

- Public installer: **disabled**.
- Full Fluidd: installed on 4408 and owner-reported working during extended printing; broader acceptance pending.
- Full Mainsail: installed on 4409 and owner-reported working during extended printing; broader acceptance pending.
- Camera Option 05: **installed; live video and snapshots verified in both dashboards; native camera confirmed by owner**.
- Native behavioral parity and safe physical acceptance: **blocked** pending incident investigation and separately authorized safe procedures.

See the [Helper Script status](helper-script/index.md), [changelog](changelog.md), and feature pages for evidence and limitations. Historical pages remain available as dated records; their old install and native-file editing commands are not current instructions.
