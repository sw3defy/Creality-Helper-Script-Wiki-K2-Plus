# Creality K2 Plus — Stock First development

!!! danger "Status updated 6 December 2026 — no public installation"
    Public installation and executable releases are disabled. The current development branch is not a production installer. Historical instructions elsewhere in this site may describe retired menu layouts, ports, or stock modifications; do not use them to deploy the current development architecture.

**Development update — 6 December 2026**

A major real-world milestone: the test K2 Plus is printing a Christmas star on a 16-hour print. At the time of this update, approximately 12 hours had completed with four hours remaining. The owner reports excellent print quality, no errors, missed steps or mechanical collisions. Full Fluidd (4408), Full Mainsail (4409) and Creality Print are open simultaneously without observed conflicts. This provides practical validation of Options 03 and 04 during extended native printing.

Option 05 camera integration remains pending final installation and functional acceptance. No printer changes will be made during the active print. Development is planned to resume on 7 December, beginning with camera integration and continuing through the remaining Helper Script options in order. The earlier Home-Z incident has not recurred during this print; its original cause remains unresolved.

Legacy support remains discontinued. Public installation and executable releases remain disabled. No release date is announced. Thank you for your patience while we work toward a reliable, reversible implementation that preserves native Creality functionality.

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

The 5 December development checkpoint recorded Full Fluidd v1.38.1 on 4408, Full Mainsail v2.19.0 on 4409, and native Moonraker on 7125. The owned Option 05 camera service and webcam entry were present on the test printer. **Camera acceptance remains blocked.** Live video and snapshots were unverified in both frontends. Mainsail's preview was waiting for native authorization, and Fluidd's camera profile was disabled. The project is investigating a supported identity handoff that preserves native authorization. [Development evidence](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/1058dddab188c3f436d4b125f5a5378429a81fb2)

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
- Camera Option 05: **blocked** pending authenticated frontend video and snapshot verification.
- Native behavioral parity and safe physical acceptance: **blocked** pending incident investigation and separately authorized safe procedures.

See the [Helper Script status](helper-script/index.md), [changelog](changelog.md), and feature pages for evidence and limitations. Historical pages remain available as dated records; their old install and native-file editing commands are not current instructions.
