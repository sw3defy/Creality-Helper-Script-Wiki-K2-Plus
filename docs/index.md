# Creality K2 Plus — Helper Script Wiki

!!! danger "ACTIVE DEVELOPMENT — 30 November 2026"
    Public Helper Script installation remains suspended. Do not follow legacy installation or modification instructions. Existing installations are not automatically modified. No new release date is confirmed. Follow [development PR #7](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/pull/7) and the [Changelog](changelog.md).

## Latest development progress

### 30 November 2026

- Improved automated development, regression testing, independent review and assignment recovery. The development supervisor passed 90 controller tests and seven additional safety checks; these are not printer validation tests.
- Physical printer validation: Option 1 existing Moonraker Extensions installation verified; Option 2 Fluidd v1.38.1 passed live installation/repair and browser acceptance. Fluidd now uses persistent UDISK storage, retains original firmware-backed assets and verified rollback data, and uses atomic update transactions.
- Live camera playback confirmed by the owner in both Fluidd and Mainsail. Reboot persistence and automatic recovery remain unverified.
- [Exact hardware-tested source snapshot](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/2f04320590aab62d4311a11d468bff71c7df720d) published on a separate validation branch; not a stable release. Next physical test: Option 3 Mainsail.

### 29 November 2026

- Continued installation archive integrity and reproducibility work, including exact archive bytes and dependency closure.
- Advanced disposable Mainsail rollback and recovery validation and Fluidd filesystem compatibility investigation.
- Prepared additional Safe Update Manager tests and an audit of temporarily disabled functionality.
- Continued documentation maintenance and Wiki synchronization work.

### 28 November 2026

- Option 1 passed 25/25 isolated lifecycle tests and four repository test suites at that stage. See the [development regression report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/61ba25f1d5b8747503a2689d51ea32808bf4d117/docs/moonraker-option-1-regression-2026-11-28.md).
- Historical live observations included object and metadata processing, Mainsail v2.19.0 and its browser camera check.

### Current priorities and release status

Reliable installation, update, removal and rollback; preservation of stock firmware, CFS and camera functionality; and comprehensive offline regression testing before physical printer validation. Fluidd UDISK replacement passed on the test printer; persistent first-time migration interruption recovery and automated stock restoration remain release blockers. Other firmware layouts are not yet validated. Fresh activation, reboot persistence, physical CFS and printing remain unverified. Native Moonraker Update Manager remains disabled and the separate Safe Update Manager is not released.

Thank you for your patience and continued support. Development is ongoing.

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
