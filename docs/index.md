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

As of 3 December 2026, the Fluidd 4408 presentation lifecycle has been implemented and exercised offline with synthetic references, ownership registries, private Linux bind mounts, service fixtures and recovery tests. A focused route/lifecycle suite passed 154/154. Local WSL runs on Python 3.9.25 and 3.15.2 each ran 291 tests: 289 passed and 2 Node-dependent cases skipped because Node is absent in that WSL image. GitHub Actions run [47177703347](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47177703347) then ran all 291 tests successfully on both Python versions with Node.js 26.13.1. Two new synthetic coexistence/port regressions passed 2/2. These checks do not prove K2 nginx, OpenWrt overlay, procd, target filesystem, frontend/native behavioral parity, or physical startup compatibility.

A previous physical Home-Z operation caused unexpected rearward motion, motor grinding and a Creality resistance fault. The cause remains unresolved. Physical motion testing is suspended. Historical physical tests do not accept the current frontend implementation.

## Public status

- Public installer: **disabled**.
- Full Fluidd: route lifecycle implemented and offline tested; physical route acceptance **pending/blocked**.
- Full Mainsail: port 4409 remains required; current service physical acceptance **pending**.
- Camera Option 05: separate validation and acceptance **pending**.
- Native behavioral parity and safe physical acceptance: **blocked** pending incident investigation and separately authorized safe procedures.

See the [Helper Script status](helper-script/index.md), [changelog](changelog.md), and feature pages for evidence and limitations. Historical pages remain available as dated records; their old install and native-file editing commands are not current instructions.