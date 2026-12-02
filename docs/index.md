# Creality K2 Plus — Helper Script Wiki

!!! danger "ACTIVE DEVELOPMENT — 2 December 2026"
    Public installation and updates remain suspended. Do not follow legacy installation or modification instructions. No new release date is confirmed. PR #7 is superseded and is retained only as historical development evidence.

## Stock First — new development architecture

Following investigation of CFS cutting, movement and native connectivity problems, development has moved away from the integration approach in PR #7. The test K2 Plus was factory-reset and upgraded using official Creality firmware 1.1.8.0. Native self-checks and cutter calibration were completed by the owner; homing, XYZ movement and Creality Print connectivity passed. Subsequent native single-colour and multicolour print acceptance passed.

- Preserve original Creality firmware, scripts, movement macros, motor protection, CFS and calibration. Prefer native macros and APIs over replacements.
- Install a mandatory Stock Integrity Checker before optional features. Block modifications on unexplained differences; never automatically overwrite or restore stock files.
- Keep add-ons separate wherever possible. Native firmware, scripts and configuration must not be modified by add-ons.
- Verify integrity before and after installation, update and removal. Retain read-only diagnostics on failure.
- Validate the new menu options individually in numerical order, including native connectivity and relevant hardware regression checks.

### Verified development milestones

- Four verified local stock backup archives and a separate verified reference library (113 files plus checksum manifest).
- V3.1 integrity checker: 860 unique protected entries verified on the test printer, zero unexplained differences. V2 and V3 passed 32 isolated regression tests combined.
- 94 original macros, 73 potential macro dependency links, 206 literal native command names and 156 macro-to-native-command links catalogued. Static analysis is not proof of runtime availability or safe invocation.
- Previous Fluidd, Mainsail, camera and managed Moonraker work will be reused where compatible with Stock First. Earlier hardware results are historical, not approval of the new architecture.

### 2 December 2026 — Stock First foundation progress

- Historical native hardware baseline: single-colour print 12/12, multicolour print 13/13, power-cycle checks 8/8; installed core integrity and startup passed on the test printer.
- Native Fluidd v1.30.0-f3e4ac3 matches the official upstream release 153/153 files. Native nginx and camera routing are separate from the bundle. Native Python is 3.9.12.
- The 94 native macro definitions include five underscore-prefixed macros, explaining the reported 89 visible entries; individual full frontend behavior remains to be verified.
- [Recovery framework](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/1aba78bdeaae36d9220b3ca15226778178aec662): 176/176 offline tests on Python 3.9.25 and 3.15.2.
- [Stock Reference Library](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/ccb39b19c4a8c1aef6380e8be465e9338d95cab8): 191/191 offline tests on Linux Python 3.14.4. Separate ROM and working snapshots, guarded export and recovery preservation are implemented offline. Target capture, full history integration, current ARMv7 execution and target runtime validation remain outstanding.
- Development menu: 01 Stock Reference Library, 02–30 existing features and diagnostics, 31 Revert to Stock, 32 Complete Uninstall. Historical test IDs are unchanged.
- Physical recovery remains blocked where CFS mechanical idle cannot be verified. Creality Print compatibility with the independent upstream Moonraker candidate is unresolved. No new candidate or reference-library deployment has been authorized.

Next: finish SR.02 readiness checks, then controlled physical reference and recovery acceptance followed by individual feature validation. Reuse historical evidence and perform only change-relevant regression tests. Public installation remains suspended; no release date is confirmed.

STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.

### 2 December 2026 — Physical Stock Reference Library acceptance (SR.03)

[Development commit e2cade2](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/e2cade2eea00ed51bcaf739b6bd784cebe715d00) records the first successful physical reference capture and core update on the test K2 Plus. SR.02 passed 199/199 offline tests on both development Python runtimes; SR.03 passed 205/205 on both.

- Reference: 11,885 ROM entries, 11,728 working entries, one LMDB archive; 386 scoped ROM/active differences recorded, not automatically classified as corruption.
- Storage: approximately 820 MiB; capture approximately 17 minutes (estimated).
- Native Moonraker, Klipper readiness and Fluidd availability were maintained during observed checks.
- Core updated from 0.2.0-dev to 0.3.0-dev; 18 owned paths verified, 11/11 installed source components matched, approved baseline preserved and reference reuse passed.
- Native Python 3.9.12 parsed all 18 packaged Python files; target shell syntax passed. No optional feature was activated.
- CFS snapshot files are not guaranteed to represent atomic state. Physical uninstall/reinstall, external export and power-loss behavior remain unverified. Hardware-affecting Revert to Stock remains blocked pending a reliable CFS idle interlock.

Next: SR.04 controlled Complete Uninstall and reinstall with reference preservation, then sequential feature acceptance. Public installation remains suspended; this is one-printer evidence, not fleet-wide approval.

### 2 December 2026 — Physical recovery independence acceptance (SR.04A)

[Development acceptance commit 5246476](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/5246476314c3c9a432823de4d9850d0d3129f85f).

- SR.04 stopped before removal because approved baseline retention and independent journal resume were incomplete. Both defects were corrected in SR.04A.
- Physical core update, Complete Uninstall and reinstall passed on the test printer. Installed version: 0.3.1-dev; all optional features remain locked.
- Original approved schema-3 bundle retained byte for byte; reference manifest unchanged; independent stock verification passed with the installation absent.
- Owner verified native touchscreen, Creality Print connectivity and camera preview while the core was absent.
- Reinstall reused the existing reference without recapture: 165.12 seconds bootstrap, 168.21 seconds end-to-end SSH. All 11 installed components and native integrity verified.
- 208/208 offline tests passed on each development Python runtime. Interrupted journal resume was tested offline, not by physical power loss.
- External export and physical power-loss recovery remain unverified. Hardware-affecting Revert to Stock remains blocked pending a verified native CFS idle interlock.

Next: option 02 Moonraker compatibility and safe activation, reusing historical evidence. Public installation remains suspended.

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
