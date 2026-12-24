## Current status — 24 December 2026

**Option 09 — HelixScreen.** Independent desktop 1.1.4 launched in an isolated environment and displayed live printer status. Native touchscreen and AI integration remain unverified and untouched.

[Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md). Public installation remains disabled.

---

**Historical development records below:** versions, option numbers, examples and installation instructions are retained as evidence, not current deployment instructions.

# HelixScreen - separate desktop

Option 08 supports a separate Linux x86_64 desktop with glibc 2.31 or newer
and libusb-1.0. Native touchscreen integration remains locked to preserve
Creality screen, camera and AI behavior. Graphical and native behavioral
parity remain unverified.

Obtain tools/helixscreen_remote_plan.py from the development source and run
it on the separate desktop with install --download, then check. Use
launch PRINTER_HOST to connect to native Moonraker and remove to preserve the
installation and settings under a new name. The download is pinned and
SHA-256 verified. See the [source instructions](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/a9000c6aa4633d05e64ec044d00029fbfd4a6daa/docs/option13-helixscreen-preparation.md).

## Historical notes

> **Interface review** — [Current 22-option menu](interface.md). Current options 08 HelixScreen. The revised interface is an offline source candidate; public installation remains disabled. Older screenshots and instructions below describe historical versions.

# HelixScreen — K2 Plus

## Current development — 21 December 2026

Core 0.3.91-dev / Recovery v94 is installed on the development printer. The first pinned Git update succeeded; scoped native guards and service readiness passed, and existing feature states and recovery were preserved. The 97.723 s update exceeded the 30 s maximum. Public installation remains disabled. Current work focuses on simplifying installation while protecting native Creality files and native Moonraker. [Latest project status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/) · [Installation outcome](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/5a7be204739f5f9b72085e12522db2639adc1ca3). Earlier status and measurements below are historical.

## v87 guarded installation - 19 December 2026

Core 0.3.84-dev / recovery v87 is installed. Native readiness, component identity, registered feature states and reference preservation passed. The complete update took 84.084 seconds excluding transfer, above the 30-second limit. Public installation stays disabled.

[Installation evidence](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v87-installation.md) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50532667709)

Earlier instructions and measurements below are historical.

## v87 offline speed correction - 19 December 2026

Core 0.3.82-dev / recovery v85 remains installed. Core 0.3.84-dev / recovery v87 removes duplicate preparation and native Fluidd reference work. Physical speed remains unverified. Public installation stays disabled.

[Installation evidence](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v85-installation.md) | [Candidate design and identity](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/core-speed-correction-v87.md) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50532667709)

Earlier instructions and measurements below are historical.

## v85 installation and v86 candidate — 19 December 2026

Core 0.3.82-dev / recovery v85 is installed. The guarded update completed in 75.811 seconds to the ready menu, or 95.992 seconds including local preparation, excluding transfer. The 30-second limit failed. Core 0.3.83-dev / recovery v86 is an offline correction and requires separate physical authorization. Public installation stays disabled.

[Installation evidence](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v85-installation.md) | [Candidate design and identity](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/core-only-transactions-v86.md) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50518425961)

Earlier instructions and measurements below are historical.

## Core-only update candidate — 19 December 2026

Core 0.3.81-dev / recovery v84 remains installed on the owner printer. Core 0.3.82-dev / recovery v85 is an offline candidate that publishes only changed core files without relocating or scanning unrelated add-ons. The v84 update took 202.083 seconds to the ready menu. v85 physical performance is unverified and requires separate authorization. Public installation stays disabled.

[Architecture, package identity and limits](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/core-only-transactions-v85.md) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50515668048)

Earlier instructions and measurements below are historical.

## Guarded v84 installation - 19 December 2026

The owner-installed baseline is Core 0.3.81-dev / recovery v84. The guarded update returned to the menu and preserved registered feature states. The update took 202.083 seconds to the ready menu, exceeding the 30-second limit. No repeat installation was performed. Public installation stays disabled.

[Installation record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v84-installation.md)

Earlier instructions and measurements below are historical.

## Offline performance candidate - 19 December 2026

The installed core remains 0.3.79-dev / recovery v82. Core 0.3.81-dev / recovery v84 is the consolidated offline candidate. It reuses live transaction identities, consolidates recovery and package processing, and defers menu observations. Physical timing remains unverified. Public installation stays disabled.

[Performance record and package identity](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/project-wide-performance-v84.md) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50507068822)

Earlier instructions and measurements below are historical.

## Offline performance candidate - 19 December 2026

The installed core remains 0.3.79-dev / recovery v82. Core 0.3.80-dev / recovery v83 is an offline candidate. It removes duplicate companion staging and reuses transaction-scoped verification. Physical timing remains unverified. Public installation stays disabled.

[Performance record and package identity](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/project-wide-performance-v83.md) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50500727408)

Earlier instructions and measurements below are historical.

## Current scope — 19 December 2026

The pinned Linux x86_64 desktop archive passed isolated installation, check and removal. Graphical launch remains unverified. Native touchscreen integration remains locked.

[Physical report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-physical-acceptance.md) · [Offline correction](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v81-functional-review.md)

Earlier instructions below are historical.

## Current scope — v80 offline

Option 13 provides a separate Linux x86_64 desktop installer, checker, launcher and reversible detachment. The native screen and AI remain unchanged. On-printer integration stays locked. See the functional review for desktop prerequisites.

Earlier instructions below are historical.

## Current scope — v79 offline

Option 13 offers separate desktop planning. On-printer activation remains blocked because upstream changes native screen and AI behavior.

Earlier instructions below are historical.

## Current scope — 18 December 2026

Option 13 remains planned and locked. The upstream K2 guide reports native screen, camera and AI tradeoffs. Desktop planning remains available; no printer installation was performed.

Earlier instructions below are historical. See the [current development status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/).

!!! danger "Mandatory reboot after installation"
    On the K2 Plus, HelixScreen installation must be followed by an immediate, explicit printer reboot, regardless of when HelixScreen is installed in the feature sequence. The planned Helper Script flow will ask for confirmation **before** installation and reboot. Allow extra time for the first boot after installation; do not hard-reset merely because startup is slower. This is a required design change, not a claim that the current published installer already enforces it. Verify backups and a recovery plan before proceeding.


HelixScreen is a modern, lightweight touchscreen interface for Klipper 3D printers. It replaces the stock Creality touchscreen UI with a feature-rich Klipper-native interface.

!!! success "Tested and working on K2 Plus"
    HelixScreen v0.99.72 was previously tested on a K2 Plus. This does not establish compatibility for newer releases or firmware.

---

## Features

- Modern touch UI for Klipper
- Temperature control and monitoring
- Print management and history
- Bed mesh visualization
- Input shaper graphs
- Multi-material (CFS) management
- Auto-updates via Fluidd/Mainsail update manager

---

## Installation — currently paused

!!! danger "Do not run the historical remote installer"
    Fresh HelixScreen installation is blocked in the unmerged Helper Script maintenance branch until the upstream K2 package, backups, and recovery steps are verified. Do not execute an unverified remote shell script on the printer.

**Required future flow:** confirm the installation and mandatory immediate reboot *before* proceeding; install; reboot immediately on success; then allow additional time for first startup. HelixScreen does not have to be installed last in the feature sequence.

## Known Limitations

**WiFi management unavailable** — HelixScreen shows a "WiFi unavailable" warning on the K2 Plus. This is cosmetic only — your printer's WiFi connection is not affected. The K2 Plus uses a proprietary WiFi management system that HelixScreen cannot access.

---

## Updating and removal

Updates and removal require a firmware-compatible, backed-up recovery procedure. The Helper Script's maintenance update path is under review; do not assume the newest upstream version is compatible or that the web UI Update Manager can update HelixScreen safely.

Do not hard-reset the printer because HelixScreen takes longer to start after installation.

See [Safe Update Audit](safe-update-audit.md).

## More Information

- [HelixScreen Website](https://helixscreen.org)
- [HelixScreen GitHub](https://github.com/prestonbrown/helixscreen)
- [K2 Series Documentation](https://helixscreen.org/dev/printers/creality-k2/)
