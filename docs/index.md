# Creality K2 Plus — Helper Script Wiki

!!! danger "ACTIVE DEVELOPMENT — 1 December 2026"
    Public installation and updates remain suspended. Do not follow legacy installation or modification instructions. No new release date is confirmed. PR #7 is superseded and is retained only as historical development evidence.

## Stock First — new development architecture

Following investigation of CFS cutting, movement and native connectivity problems, development has moved away from the integration approach in PR #7. The test K2 Plus was factory-reset and upgraded using official Creality firmware 1.1.8.0. Native self-checks and cutter calibration were completed by the owner; homing, XYZ movement and Creality Print connectivity passed. Separate post-reset CFS switching and completed print results are not yet recorded.

- Preserve original Creality firmware, scripts, movement macros, motor protection, CFS and calibration. Prefer native macros and APIs over replacements.
- Install a mandatory Stock Integrity Checker before optional features. Block modifications on unexplained differences; never automatically overwrite or restore stock files.
- Keep add-ons separate wherever possible. Native firmware, scripts and configuration must not be modified by add-ons.
- Verify integrity before and after installation, update and removal. Retain read-only diagnostics on failure.
- Validate options 1–29 individually in numerical order, including native connectivity and relevant hardware regression checks.

### Verified development milestones

- Four verified local stock backup archives and a separate verified reference library (113 files plus checksum manifest).
- V3.1 integrity checker: 860 unique protected entries verified on the test printer, zero unexplained differences. V2 and V3 passed 32 isolated regression tests combined.
- 94 original macros, 73 potential macro dependency links, 206 literal native command names and 156 macro-to-native-command links catalogued. Static analysis is not proof of runtime availability or safe invocation.
- Previous Fluidd, Mainsail, camera and managed Moonraker work will be reused where compatible with Stock First. Earlier hardware results are historical, not approval of the new architecture.

### 1 December 2026 — Native hardware detection milestone

Development commit [`ad6afd3`](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/ad6afd348cfde93d1d1443fbb68454e0d3fcdecd) reports 148/148 passing offline regression tests. The core uses per-printer stock references, supports compatibility assessment independently of firmware version display, and provides a technical menu with simple Yes/No confirmations. Native firmware detection uses `fw_printenv version` with validated `sys_version` JSON as a secondary source. Native read-only Moonraker `box` status detects CFS units and slot capacity without inferring loaded filament. One connected CFS was observed on the test printer; multiple-unit and no-CFS regression cases are synthetic. No new core deployment or Moonraker changes have been performed. Public installation remains suspended.

Next: complete native single- and multicolor baseline prints, assess OrcaSlicer native connectivity and CFS synchronization, then validate the controlled core update before Option 1. No public release date is confirmed. STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND.

Original firmware and macro bodies are retained privately; no proprietary firmware archive is distributed. PR #7 will not be merged as the active solution. See the [Changelog](changelog.md) for historical development records.

Thank you for your patience and continued support.

<div style="display:flex;gap:20px;margin-bottom:20px;">
<div style="flex:1;text-align:center;"><img src="https://drive.google.com/thumbnail?id=1CIxSAh3cxYCOOIXIYoKQgjuqBXqa_m67&sz=w600" alt="Creality K2 Plus"><br><strong>Creality K2 Plus</strong></div>
<div style="flex:1;text-align:center;"><img src="https://drive.google.com/thumbnail?id=1rho-b_3_4d2JEmcygVluVi7r-sPNvQe9&sz=w600" alt="Creality K2 Plus Combo"><br><strong>Creality K2 Plus Combo (with CFS)</strong></div>
</div>


This wiki covers the complete process to root the **Creality K2 Plus** and **K2 Plus Combo**, and add features using the Creality K2 Plus Helper Script.

The advantage of rooting your printer is having full access to the firmware and configuration files, enabling you to install community tools, improve print quality, and extend your printer far beyond its factory defaults.

!!! danger "Read before proceeding"
    If you don't know what you're doing, I don't recommend following this guide.
    Modifying system files can cause issues if done incorrectly. Always back up your configuration before making changes.

!!! note "This wiki is for the K2 Plus only"
    This wiki is written specifically for the **Creality K2 Plus** and **K2 Plus Combo (with CFS)**.
    For K1 Series, K1C, K1 Max, or Ender-3 V3 Series — see the [original Guilouz wiki](https://guilouz.github.io/Creality-Helper-Script-Wiki/).

---


---

## Support This Project

If you find this wiki and helper script useful, consider supporting the work!

<a href="https://buymeacoffee.com/sw3defy"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="40"></a>

<a href="https://ko-fi.com/sw3defy"><img src="https://ko-fi.com/img/githubbutton_sm.svg" height="40"></a>

## About This Wiki

This project is a fork of the excellent [Guilouz Creality Helper Script Wiki](https://github.com/Guilouz/Creality-Helper-Script-Wiki), adapted from the ground up for the K2 Plus. The K2 Plus has a fundamentally different architecture from the K1 Series — different filesystem paths, service manager, pre-installed software, and unique hardware (heated chamber, dual Z motors, CFS multi-material system).

Historical documentation includes live hardware observations, but the replacement installers and current instructions are still undergoing validation. See [Special Thanks](special-thanks.md) for full attribution.

---

## Key Differences from K1 Series

Understanding these differences is important before following any guide. K1-targeted instructions will not work on the K2 Plus without modification.

| Feature | K1 Series | K2 Plus |
|---|---|---|
| Persistent data path | `/usr/data/` | `/mnt/UDISK/` |
| Root password | `creality_2023` | **`creality_2024`** |
| Service manager | Supervisor Lite (`supervisorctl`) | OpenWrt rc.d (`/etc/init.d/`) |
| Restart Klipper | `supervisorctl restart klipper` | `/etc/init.d/S55klipper restart` |
| Restart Moonraker | `supervisorctl restart moonraker` | `/etc/init.d/S56moonraker restart` |
| Fluidd pre-installed | No | **Yes** (port 4408) |
| Moonraker pre-installed | No | **Yes** (read-only at `/usr/share/`) |
| Heated chamber | No | **Yes** (`heater_generic chamber_heater`) |
| Multi-material (CFS) | No | **Yes** (Combo model, `box.cfg`) |
| Accelerometer | ADXL345 | **LIS2DW** (SPI on nozzle_mcu) |
| Kinematics | CoreXY | CoreXY |
| Print volume | 220×220×250mm | **350×350×360mm** |
| Bed mesh | 7×7 | **9×9 (5,5 → 345,345)** |
| Z axis | Single Z motor | **Dual Z motors (z_tilt)** |
| Probe type | Inductive | **prtouch_v3 (strain gauge)** |
| OS | Tina 4.x / OpenWrt | **Tina 5.0 / OpenWrt 21.02** |
| Board ID | `K1_CR4CU220812S12` | **`F008_CR0CN240319C13_1`** |

---

## Quick Start — temporarily suspended

Do not install or update using historical instructions. See the [installation status](helper-script/helper-script-installation.md) and [development changelog](changelog.md).

---

## Wiki

Full wiki available at: [sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

Helper Script repository: [github.com/sw3defy/Creality-Helper-Script-K2-Plus](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus)
