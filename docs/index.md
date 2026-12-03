# Creality K2 Plus — Stock First development

!!! danger "Status updated 3 December 2026 — no public installation"
    Public installation and executable releases are disabled. The current development branch is not a production installer. Historical instructions elsewhere in this site may describe retired menu layouts, ports, or stock modifications; do not use them to deploy the current development architecture.

## Current architecture requirements

- Full Fluidd: **4408**, presented through a reversible, independently owned route using the existing native listener.
- Full Mainsail: **4409**.
- Native Creality Moonraker: **7125**, remaining authoritative.
- When Full Fluidd is disabled or removed, native Fluidd must be restored on its original **4408** route. Native Fluidd does not have a separate current port allocation.
- Creality Print keeps its original native communication paths. Native touchscreen, CFS, firmware, macros, configuration and services retain priority.
- Camera integration is a separate feature under **Option 05**; it is not silently bundled with a frontend.

These are architectural requirements. They are not a claim that the current presentation route or Mainsail service has been accepted on the printer.

## Verified development status

As of 3 December 2026, the Full Fluidd 4408 presentation lifecycle has been implemented and exercised offline with synthetic references, ownership registries, private Linux bind mounts, service fixtures and recovery tests. The next development core package is `0.3.8-dev`; it fixes the Option 04 Mainsail menu dispatch so it reaches the existing independently owned Mainsail lifecycle on port 4409. This wiring correction is not a printer installation or acceptance. GitHub Actions run [47186300940](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47186300940) passed all 293 tests on Python 3.9.25 and 3.15.2 with Node.js and no skips. Earlier focused routing evidence is recorded below. These checks do not prove K2 nginx, OpenWrt overlay, procd, target filesystem, frontend/native behavioral parity, or physical startup compatibility.

A previous physical Home-Z operation caused unexpected rearward motion, motor grinding and a Creality resistance fault. The cause remains unresolved. Physical motion testing is suspended. Historical physical tests do not accept the current frontend implementation.

## Public status

- Public installer: **disabled**.
- Full Fluidd: route lifecycle implemented and offline tested; physical route acceptance **pending/blocked**.
- Full Mainsail: port 4409 remains required; Option 04 dispatch is fixed in the next development core, while target installation and physical acceptance remain **pending owner approval and live preflight**.
- Camera Option 05: separate validation and acceptance **pending**.
- Native behavioral parity and safe physical acceptance: **blocked** pending incident investigation and separately authorized safe procedures.

See the [Helper Script status](helper-script/index.md), [changelog](changelog.md), and feature pages for evidence and limitations. Historical pages remain available as dated records; their old install and native-file editing commands are not current instructions.
