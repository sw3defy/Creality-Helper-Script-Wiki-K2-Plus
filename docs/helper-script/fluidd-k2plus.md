# Full Fluidd — K2 Plus

!!! danger "Current status — 3 December 2026"
    Public installation and executable release are disabled. The Full Fluidd route is implemented and offline tested, but current target installation and physical acceptance are pending. Do not follow historical replacement, nginx-edit, stock-file, or camera-injection steps.

## Architecture requirements

- Official Fluidd v1.38.1 is assigned port **4408** through a reversible, independently owned presentation route.
- Original Creality Moonraker remains authoritative on **7125**. Full Fluidd must delegate printer operations to it and preserve its authentication and safety behavior.
- Disabling or removing Full Fluidd must restore native Creality Fluidd on its original **4408** route. Native Fluidd has no separate current port assignment.
- Native macros and controls retain priority. No replacement movement, homing, CFS, calibration, fan, or filament macros may be introduced.
- Camera integration is separate under **Option 05**; do not assume camera support is part of Full Fluidd.

## Development evidence

The route lifecycle, ownership/integrity integration, service supervision, and native-route recovery have passed offline tests with synthetic references and private Linux fixtures. Synthetic 4408/4409/7125 coexistence checks are not target nginx, OpenWrt mount, procd, official browser, or physical acceptance.

The current implementation has not been installed or physically accepted. An unresolved Home-Z motion incident suspends movement, homing, heating, calibration, CFS, and printing tests. Passive browser or service acceptance requires an owner-approved bounded procedure and passing live preflight. The public installer remains disabled.

## Historical guidance

Earlier versions of this page described replacing `/usr/share/fluidd`, editing `/etc/nginx/nginx.conf`, manually restarting nginx, restoring a private nginx backup, using an older camera injection, and treating port 4408 as an unconditional stock asset route. Those procedures are superseded. Preserve the native files and services; use only the independently owned reversible route after its individual acceptance. Historical project evidence remains in the dated changelog and repository history.

See [current project status](index.md), [port requirements](../configurations/access-to-web-interface.md), [install menu](install-menu/index.md), and [camera status](../configurations/configure-camera.md).
