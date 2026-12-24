## 🎄 Merry Christmas from Sw3Defy! — 24 December 2026

To everyone following the K2 Plus Helper Script project: Merry Christmas, and thank you for your patience, feedback and support!

We've made substantial progress toward our first public release. The development printer is running **Core 0.3.109-dev / Recovery v99**, with independent Git-based updates, a redesigned 23-option menu and installation/removal progress indicators. Fourteen options have passed their documented acceptance scope, including the full Fluidd and Mainsail frontends, live camera video and snapshots, Entware and configuration backup. Timelapse is active with automatic capture and rendering; OctoEverywhere and Mobileraker are installed and awaiting account pairing.

Our remaining work is to complete the final feature integrations and physical acceptance, then significantly reduce installation times. A Better Input Calibration and Advanced Klipper Macros are registered but still await safe activation. We will not compromise native Creality functionality or recovery to rush the release.

**v1.0.0 is not yet released, and public installation remains disabled.** We're excited to share the finished project when it is ready.

Wishing you and your families a wonderful Christmas and happy printing!

— Jimmy / Sw3Defy

[Current acceptance status](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md) · [Live Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

---

## 24 December 2026 — native startup activation review

Core 0.3.109-dev / Recovery v99 remains installed. Non-actuating Stock Mode and approved file-only restore use operation-specific gates. The three registered macros are not yet present in live Klipper; the native startup also initializes the CFS wrapper. Safe reload remains gated and Home-Z remains held. No restart, motion, calibration or repeated tests were performed. [Activation guidance](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/native-startup-activation.md).

---

**Historical development records below:** versions, option numbers, examples and installation instructions are retained as evidence, not current deployment instructions.

## 0.3.109-dev / v99 — guarded deployment

One direct Git update reached the ready menu in 32.963 s, above the 30 s limit. Scoped native protection passed. Non-actuating Stock Mode and approved file-only restore use scoped gates; native reload remains gated. [Acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md).

---

## 0.3.106-dev / v99 — partial physical acceptance

The prior installation was removed and a fresh guarded bootstrap established direct Git execution. Fluidd, Mainsail, private Entware and a private backup completed. Selective Restore stopped before native writes. Public installation remains disabled.

[23-option acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/701ba1f6d5085127c246ec01612eec44ba327c9f/docs/v106-physical-acceptance.md)

---

## Earlier records

## 0.3.103-dev / v96 — offline feature freeze

Advanced macro registrations, scoped native restoration and the 23-option interface are implemented in source. Physical acceptance remains pending. Public installation is disabled.

---

> **Current offline review:** Core 0.3.101-dev / Recovery v96. The printer
> remains on 0.3.99-dev / v96. Public installation is disabled. Option 06
> remains blocked for safe automatic saving and motion; Option 08 is
> separate-desktop only. [Review](helper-script/interface.md).

> **Release preparation — 21 December 2026:** Public installation remains disabled. Core 0.3.99-dev / Recovery v96 remains installed; the 0.3.100-dev interface is offline. The earlier v1.0.0 draft is superseded. The owner has requested complete feature review, native Klipper input calibration, live printer/CFS information and final clean-install acceptance. Additional macros are research proposals only.

[Current interface and acceptance plan](helper-script/interface.md). Earlier versions and installation instructions below are historical.

## Previous v1.0.0 draft — superseded

The owner accepted the measured v99 timing deviations. Core 0.3.99-dev / Recovery v96 remains the verified implementation, with scoped native protection passed. The v98-driven update took 34.465 s excluding confirmation waits; standalone startup took 3.306 s. Both exceeded the original limits. Public installation remains disabled pending final approval. [Release record, proposed command and limitations](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v1.0.0-release.md).

## Core 0.3.99-dev — installed

Core 0.3.99-dev / Recovery v96 is installed on the development printer. The guarded update and scoped native protection passed. The v98 updater took 34.465 s through the ready menu excluding confirmation waits, above 30 s. Standalone startup took 3.306 s, above 1 s. The v99 updater remains unmeasured. Public installation remains disabled. [Update record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v99-direct-git-update.md).

## Core 0.3.98-dev - previous baseline

Core 0.3.98-dev / Recovery v96 was previously installed on the development printer. Scoped native protection passed and Klipper and Moonraker were ready. The v96 updater took 36.205 s through the ready menu excluding confirmation waits, above the 30 s limit. Menu relaunch took 1.412 s, above 1 s. The v98 updater remains unmeasured. Public installation is disabled. [Update record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v98-direct-git-update.md).

Previous [v96 update](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v96-direct-git-update.md) took 35.107 s. The v95 updater performed that transaction.

## Core 0.3.95-dev / Recovery v96 — 21 December 2026

Core 0.3.95-dev / Recovery v96 is installed on the development printer. The approved revision and digest matched, the guarded native boundary passed, and Klipper and Moonraker were ready. The complete update took 51.075 s, exceeding the 30 s maximum. The v94 updater performed this transaction. The inner bottleneck remains unmeasured. Public installation remains disabled. [Update record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v95-direct-git-update.md).

## Core 0.3.95-dev / Recovery v96 — 21 December 2026

Core 0.3.95-dev / Recovery v96 is a Git-only development candidate. The development printer remains on v94. The candidate batches pinned Git metadata and avoids repeated bootstrap and selected-module reads. Native safeguards remain in place. Physical performance is unverified; the 30 s limit remains mandatory. Public installation is disabled. [Release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.95-dev)

## Core 0.3.94-dev / Recovery v96 — 21 December 2026

The authorized direct Git update completed in 47.751 s through the ready menu, exceeding the 30 s maximum. The guarded native boundary passed and Klipper and Moonraker were ready. Public installation remains disabled. [Update record](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v94-installation.md).

## Previous v95 development update — 21 December 2026

## 21 December 2026 — Direct Git migration

Core 0.3.93-dev / recovery v96 completed one guarded migration in 205.331 s through the ready menu. Native scoped checks passed. The 30 s limit failed. The [0.3.94-dev Git-only candidate](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.94-dev) corrects owned Git cleanup during Complete Uninstall and awaits authorization. Public installation remains disabled.

**Core 0.3.92-dev / Recovery v95 is installed on the development K2 Plus.** The guarded Git update completed and returned to the menu. Scoped native protection passed, Klipper and Moonraker were ready, and no transaction remained pending. Installed feature data and retained recovery were preserved.

Option 27 uses pinned Git fetch and fast-forward in independent Helper Script-owned checkouts. Native Creality files, user data and independent recovery stay outside Git. Option 17 provides guided private GitHub backup setup; live synchronization and external account pairing still require separate authorization.

The complete update took **132.205 seconds**, exceeding the **30-second** maximum. The v94-to-v95 migration used the previously installed updater. The new scoped verification changes apply to subsequent updates, whose performance remains unmeasured.

[Development release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.92-dev) · [Git architecture](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/modular-git-architecture.md)

**Public installation remains disabled.** Earlier status and instructions below are historical.

## Modular Git migration - 19 December 2026

Core 0.3.85-dev / recovery v88 is a development candidate. Core 0.3.84-dev / recovery v87 remains installed. Option 27 manages separately versioned feature releases. Public installation remains disabled.

[Architecture and migration](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/02351fdf6043a6887f4558a1e2f35d87d2194f8f/docs/modular-git-architecture.md) | [Development release](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.85-dev) | [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50543391821)

Earlier instructions and measurements below are historical.

## Offline critical-path correction - 19 December 2026

Core 0.3.84-dev / recovery v87 remains installed. The 84.084-second complete update exceeded the 30-second limit. Offline source now overlaps read-only preparation, reduces duplicate snapshot work and refreshes menu information. No replacement package or physical performance result is available. Public installation remains disabled.

[Design and limits](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/12dab0afb3f78dd0d2d4fdff248fa795c17258ba/docs/v87-critical-path-correction.md) · [Source CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50538783459)

Earlier instructions and measurements below are historical.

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

## Current physical status - 19 December 2026

Core 0.3.79-dev / recovery v82 is installed. Scoped native integrity and readiness passed. Options 15 and 16 are installed locally and disabled; cloud activation, pairing and boot recovery remain pending. Synthetic Git history passed. Core and companion operations exceeded their time limits. Public installation remains disabled.

[Physical acceptance report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v82-physical-acceptance.md)

## Earlier verified status — 19 December 2026

!!! warning "Development only"
    Public installation is disabled. Earlier instructions are historical.

**Public installation remains disabled.** Core 0.3.77-dev / recovery v80 is
installed after one scoped physical acceptance. Core 0.3.78-dev / recovery v81
is an offline candidate and has not been installed.

Fluidd 4408, Mainsail 4409, native Moonraker 7125, JPEG snapshots and Timelapse
panels passed scoped checks. Core, startup and Option 14 timing limits failed.
Git and age ran in the private Entware environment. Synthetic encrypted recovery
passed independent decryption and selective review; Git history exposed a
missing random device, corrected in the offline candidate.

Options 15 and 16 have emulated ARMv7 dependency checks. Managed activation
and native authentication remain unverified. HelixScreen desktop setup was
checked in isolation, without a graphical launch. Native touchscreen
integration remains locked. Live GitHub backup requires a separately authorized
private repository and credentials.

[Physical report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-physical-acceptance.md) · [Offline correction](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v81-functional-review.md) · [CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50434804509)

Earlier instructions below are historical and do not authorize deployment.

## Current development — 18 December 2026

!!! warning "Development only"
    Public installation is disabled. Earlier instructions are historical.

**Public installation remains disabled.** Core 0.3.73-dev / recovery v76 is the
installed scoped-acceptance baseline. Core 0.3.77-dev / recovery v80 is an
offline review candidate. Full Fluidd uses 4408, Full Mainsail 4409 and native
Moonraker 7125. Native Fluidd returns on 4408 when Full Fluidd is disabled.

Option 17 now provides opt-in, user-owned private GitHub configuration history
and separately selected age-encrypted recovery. Option 19 remains independent.
Option 13 has an independent desktop installer. Options 15 and 16 remain
blocked pending a compatible dependency set and target verification.
No live backup or new physical acceptance is claimed.

[Functional review and setup](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-functional-review.md) · [Regression CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50349185199)

Earlier installation instructions are historical and do not authorize deployment.

## Current development — 18 December 2026

!!! warning "Development only"
    Public installation is disabled. Earlier instructions are historical.

**Public installation remains disabled.** Core 0.3.73-dev / recovery v76 is the
installed scoped-acceptance baseline. Full Fluidd uses 4408, Full Mainsail 4409,
and native Moonraker 7125. Native Fluidd returns on 4408 when Full Fluidd is disabled.

Core **0.3.76-dev / recovery v79** is an offline review candidate. Option 17
supports opt-in private GitHub backup using optional Entware Git. Only
allowlisted reconstructed numeric settings enter the new history or remote;
Option 19 remains an independent full private archive. Option 11 compares existing
PSD exports. Option 09 was retired with owner consent. Options 13, 15 and 16
remain limited or blocked. Native restore is not authorized.

[Functional review and setup](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v79-functional-review.md) · [Regression CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50333023097)

Earlier instructions below are historical and do not authorize installation.

## Current development status — 18 December 2026

!!! warning "Development only"
    Public installation is disabled. Earlier instructions below are historical.

**Public installation and executable releases remain disabled.** Core 0.3.73-dev
/ recovery v76 remains the installed, scoped functional baseline. Full Fluidd
uses 4408, Full Mainsail 4409 and native Moonraker 7125. Native Fluidd returns
on 4408 when Full Fluidd is disabled or removed. Camera Support is separate.

The consolidated **0.3.75-dev / v78** candidate is offline only. Option 20 adds
private comparisons and a journaled selective-restore path. Native application
remains locked without an exact approved target and verified live safety state.
Options 09, 11 and 13–17 retain their documented limits. No additional options
were retired. Timelapse recording and export await a normal authorized print.

[Candidate and menu review](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v78-functional-completion.md)
[CI 50317475544](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50317475544)
passed 656 tests on both supported Python versions. The v76 update and startup
missed their timing limits. No v78 physical acceptance has occurred.

### Earlier development history

The material below is historical. Legacy installer commands and superseded menu
or port instructions are not current installation instructions.

## Earlier v76 development status (historical)

!!! warning "Development only"
    Public installation and executable releases remain disabled. Earlier dated
    instructions below are historical and may use retired menu numbers or ports.

Core 0.3.73-dev / recovery v76 passed scoped functional checks. Full Fluidd
4408, Full Mainsail 4409 and native Moonraker 7125 remain the required ports.
Native Fluidd returns on 4408 when Full Fluidd is disabled or removed.
Camera Support is separate and native Creality functionality retains priority.

The update took 88.707 s and standalone SSH launch 1.265 s, above the 30 s
and 1 s limits. Both Timelapse panels and automatic settings passed scoped
checks. Recording and export await a normal authorized print. The offline
v77 candidate prepares private selective restore reviews; native application
remains locked. [Development evidence](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v76-physical-acceptance.md)
and [candidate details](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v77-selective-restore-review.md) describe the limits.

### Earlier development history

The dated material below is retained for historical context.

## Development update — 18 December 2026

**Core 0.3.67-dev / Recovery v70 is installed on our K2 Plus test printer.** The controlled update preserved the approved stock reference and retained recovery bundles. Native Klipper/Moonraker readiness, Full Fluidd (1.38.1, port 4408), Full Mainsail (2.19.0, port 4409) and Camera Support (Option 05, go2rtc 1.9.15) passed scoped functional checks, including JPEG snapshots on both dashboard ports. Native Moonraker remains authoritative on port 7125. Earlier browser testing demonstrated simultaneous live video in both dashboards, and the owner confirmed native Creality Print camera access. Live playback was not repeated for the v70 update.

### Performance progress

| Operation | Measured on v70 | Mandatory maximum | Result |
|---|---:|---:|---|
| Standalone menu startup | 0.871 s | 1 s | PASS |
| Option 19 configuration backup | 7.843 s | 15 s | PASS |
| Core update (internal) | 69.962 s | 30 s | FAIL |

The complete update time was not retained due to a controller reporting error; the internal update alone exceeded the limit. The reporting defect has been corrected offline. The previous v63 menu startup was 3.061 s. The remaining mandatory limits are 0.2 s for submenu opening and return, 15 s for each ordinary feature install/activate/deactivate/update/repair/remove, 60 s for first installation and 5 s for health checks. Earlier feature lifecycle timings remain historical; these limits are not blanket acceptance claims. We continue to improve shared performance without bypassing integrity, authentication, ownership or recovery safeguards.

### Features and roadmap

| Option | Current development status |
|---|---|
| 03 Full Fluidd | Installed and functionally verified within the tested scope |
| 04 Full Mainsail | Installed and functionally verified within the tested scope |
| 05 Camera Support | Installed; earlier live-video evidence and current snapshot checks |
| 19 Configuration backup | Physically tested: private archive, verified hashes and permissions; no restoration performed |
| 27 Add-on update checker | Read-only implementation passes offline tests; target network compatibility pending |
| 12 Timelapse | Lifecycle and independent recovery developed offline in v71; native loader/configuration compatibility prevents activation. A separate passive approach is being evaluated. |
| 13 HelixScreen | Separate-desktop launch planner developed offline; on-printer integration remains locked to preserve the original screen and native AI functionality. |

Redundant options 06, 07, 08, 10 (KAMP), 18, 21, 22, 23 and 30 have been retired without renumbering the remaining menu options or removing native functionality. Our goal is meaningful additional functionality, not duplicated native features. Revert to Stock (31) and Complete Uninstall (32) remain essential.

The unreleased **Core 0.3.68-dev / Recovery v71** review candidate has not been installed. The latest development checkpoint passed **616 tests on each of Python 3.9.25 and 3.15.2** ([CI](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/50255384238)). Offline tests do not establish physical acceptance. [v70 acceptance report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v70-physical-acceptance.md) · [Development checkpoint](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/4037aabe08b6bd35c1e7025a976ca4e7719c0d53).

**OrcaSlicer:** the owner-confirmed working configuration on the project printer uses the **Creality Print host type** with the printer address and **Mainsail as Device UI on port 4409**. Broader compatibility remains pending.

**Public installation and executable releases remain disabled.** Legacy script support is discontinued. No release date is announced. Model-specific validation and the existing motion safety hold remain in place.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

## Historical development update — 17 December 2026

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

## Historical development update — 13 December 2026 (superseded by 17 December)

**Core performance acceptance and OrcaSlicer compatibility investigation.** On the project K2 Plus the installed development baseline is **core 0.3.54-dev / recovery v57**, with Full Fluidd 1.38.1 (4408), Full Mainsail 2.19.0 (4409), camera/go2rtc 1.9.15 and authoritative native Moonraker (7125). The accepted physical core update reached its ready interactive menu in **112.989 seconds** (PASS against 120-second maximum; 30-second preferred goal not yet met). Mandatory operation-scoped pre/post native stock checks consumed **53.906 seconds** combined and remain protected.

**Menu startup:** two standalone launches took **3.415 s** (above the 3-second maximum) and **2.603 s** (PASS); this variance is not yet explained by controlled cold/warm measurements. The installed menu correctly showed firmware build `PHYSICALLY VERIFIED` against the approved reference, printer `STANDBY`, CFS `1 CONNECTED` with capacity `4`, and stock integrity `NOT AUDITED`. The latter refers to the current **comprehensive** audit; successful operation-scoped checks are not equivalent.

**Source-only improvement (not yet installed):** a validated historical integrity-record line now includes past result, recorded scope, and UTC timestamp, without treating historical records as live safety guards. Older records with unknown scope remain labeled `UNKNOWN`. Source commit [56b6724](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/56b672464299a45a3b97e4a63231d2402ed8f1f8) passed 498 tests under both supported CI Python jobs; final [handover commit 50aaea9](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/50aaea9011e8ebd22bc7796848a7dc9e05e31f1d) passed [Actions run 49037477856](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/49037477856).

**OrcaSlicer upload 4409:** installed Orca build metadata `02.00.00.31` has a saved connection with `printer_agent_id=crealityprint`. Retained logs show Creality-specific requests returning HTTP 404 through the Moonraker-backed Mainsail route. Standard Moonraker file uploads through both 4408 and 4409 passed prior tests. The proposed Moonraker-agent change was unverified and is superseded by the owner-confirmed Creality Print host + Mainsail Device UI setup recorded above. No Orca profile, printer or native service was changed. Do not start a print solely for this check.

**Camera:** simultaneous advancing video in both dashboards and working snapshots were previously verified; native Creality Print camera was separately confirmed by the owner. After the latest core-only update, both snapshot routes returned valid JPEGs but live video was not freshly watched.

**Boundaries:** Public installers/executable releases remain disabled; old installer support is discontinued. Home-Z safety hold and model-specific validation requirements remain. Broader release acceptance, startup consistency and Orca client upload acceptance are pending. No release date is announced.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

## Development update — 12 December 2026

**Major milestone: both full dashboards and native Creality Print now have working camera feeds.**

On the project K2 Plus (firmware 1.1.8.0), the owner has opened the installed 0.3.49-dev menu. Options 03 Full Fluidd (4408), 04 Full Mainsail (4409), and 05 Camera Support are installed. Native Moonraker remains authoritative on 7125. Headless browser checks demonstrated advancing live video in both dashboards simultaneously and working snapshot endpoints. The owner separately confirmed native Creality Print and its camera feed still work. Mainsail's default mobile layout hides the camera widget; desktop dashboard video was verified.

[Camera evidence commit](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/790a218adc4cef3d8aaffab64389b3a55f774ec4) and [CI run](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/48925363942) (reported passing both Python jobs).

**Work in progress:** menu opening took approximately seven seconds by owner observation (internal metadata 1.243 s, rendering 0.018 s). The reported core update of 166.432 s exceeded the 120 s limit; Mainsail update of 101.537 s exceeded the 60 s limit. The targets at this historical checkpoint have since been tightened; see the latest update. Restore missing printer state, CFS presence/capacity, firmware build validation and stock integrity metadata without weakening checks or slowing startup unnecessarily. Remaining optional features and broader OrcaSlicer compatibility require separate validation.

Camera functionality is accepted for the tested configuration, not fleet-wide release acceptance. Public installation and executable releases remain disabled; legacy support is discontinued. Home-Z safety hold remains in place. No release date is announced.

**STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.**

## 11 December 2026 — Architecture redesign and installation freeze

Owner-reported core update took approximately 22 minutes; camera repair approximately 45 minutes after confirmation. Mainsail live preview and native camera access work according to the owner; Fluidd camera and dashboard integration remain pending. Physical installations and updates are suspended. Complete core redesign is the priority: scoped transactions, independent recovery, real progress and targeted tests. Feature installation target 15 seconds preferred, 60 maximum; core update 30/120 seconds, excluding external download and user input. Targets are not verified performance.

## 4 December 2026 — Option 05 locked camera integration checkpoint

- Development commit [5a09e1d](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/5a09e1d2801da2ea83ae15a37d5ba43c3561eef4) records the current locked, partial Option 05 camera integration and project evidence. [GitHub Actions run 47333932070](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47333932070) passed 333 tests on Python 3.9.25 and 333 on Python 3.15.2, with no skips.
- Candidate: preserve native Creality H.264 WebRTC, using pinned go2rtc v1.9.15 as a fixed-source relay. Previous workstation evidence for v1.9.14 is reused, but v1.9.15 is **not** verified on the target K2 Plus.
- **Option 05 remains locked and unaccepted.** Durable interrupted-operation recovery across Moonraker's webcam database and the Helper Script ownership registry is incomplete. Native ARMv7 execution/API write behavior, live browser streaming, snapshots, reconnection, resource consumption and Creality/native-service coexistence have not been accepted on the printer.
- No physical installation, printer contact, hardware operation or public installer activation occurred as part of this checkpoint.

## 4 December 2026 — Mainsail passive browser milestone

On 4 December 2026, the project test printer reportedly accepted core 0.3.8-dev, recovery v13, Full Fluidd on 4408 and official Mainsail v2.19.0 on 4409. Initial Mainsail connectivity failed because API/WebSocket requests returned the frontend page instead of reaching native Moonraker. The routing correction forwards requests to native Moonraker on 7125. Codex reported successful browser dashboard, temperatures, files, native macros and read-only WebSocket printer objects. [CI run 47309036951](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47309036951) passed for commit eea17c6. Uploads, settings persistence, reboot persistence, menu status and broader acceptance remain unverified. No physical motion or heating was performed; public installation remains disabled.

## 4 December 2026 — Home-Z incident investigation clarification

- Expanded the [homepage investigation](index.md#home-z-incident-independent-reports-and-native-firmware-findings) with independent K2 Plus homing and grinding reports, including initial setup of a newly purchased printer, and findings from native G28 and CoreXY analysis.
- Comparable symptoms are not unique to the Helper Script project. No causal link to the Helper Script has been demonstrated; the incident root cause and individual community printers' modification status remain unverified. Physical motion testing remains suspended.


## 3 December 2026 — Current development status

- Rewrote the Full Fluidd page to remove misleading retired updater and manual nginx recovery instructions; the current page distinguishes the offline-tested 4408 route from pending target acceptance.
- Pages artifact failure follow-up: run [47192213079](https://github.com/sw3defy/Creality-Helper-Script-Wiki-K2-Plus/actions/runs/47192213079) uploaded the 116.5 MB `github-pages` artifact on attempt 2, but deploy could not discover it. The workflow now deletes only prior `github-pages` artifacts for the same workflow run, then uses the official `upload-pages-artifact@v3` packaging and `deploy-pages@v4` flow. The resulting fresh-run deployment is the verification for this correction; the first-attempt zero-match in run 1b38106 remains unexplained.
- The next development core is 0.3.8-dev. Offline review found and fixed a production menu defect that displayed Option 04 but routed it to the generic locked-feature message; it now invokes the existing Mainsail lifecycle on 4409. No printer contact or installation has occurred. Target preflight and physical acceptance remain pending owner approval.
- GitHub Actions run [47186300940](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47186300940) passed all 293 regressions on Python 3.9.25 and 3.15.2 with Node.js and no skips. This is offline CI evidence only.
- Current architecture requires Full Fluidd on 4408, Full Mainsail on 4409 and native Creality Moonraker on 7125. Native Fluidd must return to its original 4408 route when Full Fluidd is disabled or removed; native Fluidd has no separate port allocation.
- The Fluidd 4408 reversible presentation and lifecycle integration is implemented and offline tested in development. Physical target acceptance remains pending; target nginx, OpenWrt mounts, procd startup, native behavior and reboot acceptance have not been established by these offline tests.
- Final focused route/lifecycle regression: 154/154 passed. Local WSL full suites ran 291 tests on Python 3.9.25 and 3.15.2 (289 passed; 2 Node-dependent skips because Node is absent in WSL). GitHub Actions run [47177703347](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/actions/runs/47177703347) ran all 291 tests successfully on both Python versions with Node.js 26.13.1. Two synthetic port/coexistence tests passed 2/2. This is offline evidence only.
- Public installation and executable release remain disabled. Full Mainsail physical acceptance and Camera Option 05 remain pending. A prior Home-Z movement incident keeps physical motion testing suspended.
- Legacy instructions on this site that assign ports 8088/8090, alter native nginx or stock printer configuration, or replace Creality web routing are historical and superseded.

---# Changelog

## 2 December 2026 — Physical recovery independence acceptance (SR.04A)

[Development acceptance commit 5246476](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/5246476314c3c9a432823de4d9850d0d3129f85f).

- SR.04 stopped before removal because approved baseline retention and independent journal resume were incomplete. Both defects were corrected in SR.04A.
- Physical core update, Complete Uninstall and reinstall passed on the test printer. Installed version: 0.3.1-dev; all optional features remain locked.
- Original approved schema-3 bundle retained byte for byte; reference manifest unchanged; independent stock verification passed with the installation absent.
- Owner verified native touchscreen, Creality Print connectivity and camera preview while the core was absent.
- Reinstall reused the existing reference without recapture: 165.12 seconds bootstrap, 168.21 seconds end-to-end SSH. All 11 installed components and native integrity verified.
- 208/208 offline tests passed on each development Python runtime. Interrupted journal resume was tested offline, not by physical power loss.
- External export and physical power-loss recovery remain unverified. Hardware-affecting Revert to Stock remains blocked pending a verified native CFS idle interlock.

Next: option 02 Moonraker compatibility and safe activation, reusing historical evidence. Public installation remains suspended.

## 2 December 2026 — Physical Stock Reference Library acceptance (SR.03)

[Development commit e2cade2](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/e2cade2eea00ed51bcaf739b6bd784cebe715d00) records the first successful physical reference capture and core update on the test K2 Plus. SR.02 passed 199/199 offline tests on both development Python runtimes; SR.03 passed 205/205 on both.

- Reference: 11,885 ROM entries, 11,728 working entries, one LMDB archive; 386 scoped ROM/active differences recorded, not automatically classified as corruption.
- Storage: approximately 820 MiB; capture approximately 17 minutes (estimated).
- Native Moonraker, Klipper readiness and Fluidd availability were maintained during observed checks.
- Core updated from 0.2.0-dev to 0.3.0-dev; 18 owned paths verified, 11/11 installed source components matched, approved baseline preserved and reference reuse passed.
- Native Python 3.9.12 parsed all 18 packaged Python files; target shell syntax passed. No optional feature was activated.
- CFS snapshot files are not guaranteed to represent atomic state. Physical uninstall/reinstall, external export and power-loss behavior remain unverified. Hardware-affecting Revert to Stock remains blocked pending a reliable CFS idle interlock.

Next: SR.04 controlled Complete Uninstall and reinstall with reference preservation, then sequential feature acceptance. Public installation remains suspended; this is one-printer evidence, not fleet-wide approval.

## 2 December 2026 — Stock First foundation progress

- Historical native hardware baseline: single-colour print 12/12, multicolour print 13/13, power-cycle checks 8/8; installed core integrity and startup passed on the test printer.
- Native Fluidd v1.30.0-f3e4ac3 matches the official upstream release 153/153 files. Native nginx and camera routing are separate from the bundle. Native Python is 3.9.12.
- The 94 native macro definitions include five underscore-prefixed macros, explaining the reported 89 visible entries; individual full frontend behavior remains to be verified.
- [Recovery framework](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/1aba78bdeaae36d9220b3ca15226778178aec662): 176/176 offline tests on Python 3.9.25 and 3.15.2.
- [Stock Reference Library](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/ccb39b19c4a8c1aef6380e8be465e9338d95cab8): 191/191 offline tests on Linux Python 3.14.4. Separate ROM and working snapshots, guarded export and recovery preservation are implemented offline. Target capture, full history integration, current ARMv7 execution and target runtime validation remain outstanding.
- Development menu: 01 Stock Reference Library, 02–30 existing features and diagnostics, 31 Revert to Stock, 32 Complete Uninstall. Historical test IDs are unchanged.
- Physical recovery remains blocked where CFS mechanical idle cannot be verified. Creality Print compatibility with the independent upstream Moonraker candidate is unresolved. No new candidate or reference-library deployment has been authorized.

Next: finish SR.02 readiness checks, then controlled physical reference and recovery acceptance followed by individual feature validation. Reuse historical evidence and perform only change-relevant regression tests. Public installation remains suspended; no release date is confirmed.

STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND. ALWAYS REVERSIBLE.

## 1 December 2026 — Native hardware detection milestone

Development commit [`ad6afd3`](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/ad6afd348cfde93d1d1443fbb68454e0d3fcdecd) reports 148/148 passing offline regression tests. The core uses per-printer stock references, supports compatibility assessment independently of firmware version display, and provides a technical menu with simple Yes/No confirmations. Native firmware detection uses `fw_printenv version` with validated `sys_version` JSON as a secondary source. Native read-only Moonraker `box` status detects CFS units and slot capacity without inferring loaded filament. One connected CFS was observed on the test printer; multiple-unit and no-CFS regression cases are synthetic. No new core deployment or Moonraker changes have been performed. Public installation remains suspended.

Next: complete native single- and multicolor baseline prints, assess OrcaSlicer native connectivity and CFS synchronization, then validate the controlled core update before Option 1. No public release date is confirmed. STOCK FIRST. NATIVE FIRST. ADD-ONS SECOND.

## 30 November 2026 — Stock First development reset

Public installation remains suspended. PR #7 is superseded, not the active development route. See the [current architecture and validation status](index.md). Official firmware 1.1.8.0, verified local backups, 94 stock macro references and the V3.1 integrity checker (860 protected entries) establish the new development baseline. Production bootstrap integration and sequential option validation remain pending.

!!! warning "Historical entries below are not current instructions"
    Earlier automatic stock patches, macro overrides and restoration approaches are superseded. Do not apply them. Earlier test results apply only to their tested configurations.

## WORK IN PROGRESS — 28 November 2026

Public installation remains suspended; legacy installers are withdrawn. Option 1 (Moonraker Extensions) has passed 25/25 isolated lifecycle tests and all four repository test suites. Final transaction safety review and live deployment remain pending. On the inspected K2 Plus, existing object-processing corrections and metadata processing were verified; Mainsail v2.19.0 was updated and its camera checked in a browser. Fluidd replacement remains blocked by an overlay filesystem rename failure. Fresh activation, reboot persistence, physical CFS and printing are not yet validated. Native Moonraker Update Manager remains disabled; the separate Safe Update Manager is not released. See the [development regression report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/61ba25f1d5b8747503a2689d51ea32808bf4d117/docs/moonraker-option-1-regression-2026-11-28.md).

The development implementation adds shared locking, ownership-aware removal, registry reconciliation, durable transaction journals and guarded recovery. Existing adopted corrections are preserved. No printer files were changed during this development assignment. The Timelapse/nozzle-clog investigation remains inconclusive. The earlier 29 November target is not a confirmed release date.

## November 23, 2026 — K2 Plus stock-compatibility and Moonraker safety audit (development only)

!!! warning "Not yet released"
    These changes are committed to **draft, unmerged maintenance branches** in the [Helper Script](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/pull/7) and [Wiki](https://github.com/sw3defy/Creality-Helper-Script-Wiki-K2-Plus/pull/6). They are **not** evidence that the published installer or a printer has been updated.

- **Fan controls:** diagnostic found stock `M106`/`M107` and duplicate older helper definitions in `fans_control.cfg`. The fan installer/remover remain blocked. Stock commands must retain P selection, minimum speeds, and Q-mode. The desired Mainsail/Fluidd slider integration must call stock behavior; native slider support is **not yet implemented or validated**.
- **Moonraker:** verified that `/etc/rc.d/S56moonraker` points to the UDISK user config and the stock config includes it. Removed the old install/removal code that could create reverse includes, patch startup, restart services, or archive shared configuration. Both actions now fail closed.
- **Improved Shapers:** detected `AUTOTUNE_SHAPERS` collision; the development template uses `HELPER_SAVE_SHAPERS`, but installation and removal remain blocked.
- **Timelapse:** installation/removal remain blocked because legacy code could replace shared Moonraker/Klipper components.
- **HelixScreen:** required future workflow is explicit consent followed by mandatory immediate reboot after installation, regardless of feature order. First startup may take longer; never hard-reset solely because of a slow boot. This is **not yet certified as implemented**.
- **Diagnostics:** read-only firmware inspector, targeted diagnostic, Moonraker audit, and offline migration assessment were added or refined. Offline assessment must not be run against live printer paths.
- **Testing:** static regression checks were added. A complete passing test run and firmware-specific installation validation have **not** yet been established. No printer files, services, or firmware were modified as part of this audit.

---


## Camera Fix: Mainsail Black Screen / Fluidd Dependency — June 23, 2026
### Fixed
- **Camera showed black screen in Mainsail (worked only while Fluidd was
  also open)** — root caused to a WebRTC payload-type mismatch in the
  K2 Plus's `webrtc_local` camera service: it sends RTP using a payload
  type that isn't listed in its own SDP answer. go2rtc was creating two
  separate internal receivers as a result, and only the empty one was
  wired to the browser consumer, so the connection always reported
  "connected" while no video frame ever rendered. This is a known,
  documented Creality firmware quirk (see
  [AlexxIT/go2rtc#2024](https://github.com/AlexxIT/go2rtc/issues/2024)
  for the K1C variant of the same issue).
- **Fix:** go2rtc has an official built-in handler for this, added in
  v1.9.10 — connecting directly to `webrtc_local` on port 8000 with the
  `#format=creality` source modifier instead of going through an
  intermediate relay. `go2rtc.yaml`'s stream source is now:
  `webrtc:http://127.0.0.1:8000/call/webrtc_local#format=creality`.
- This makes the old `k2rtc.py` port-8090 relay bridge (a hand-rolled
  workaround from before this fix was known) entirely unnecessary, and
  it has been removed. The Fluidd/Mainsail `index.html` patches'
  keepalive-iframe and stale-data-reload polling — which were
  compensating for the broken video by force-reloading the page when
  no real bytes ever arrived — have also been simplified, since real
  video data now flows immediately on connect.
- The [Configure Camera](../configurations/configure-camera.md) page
  has been rewritten to match: it no longer describes the k2rtc.py
  bridge or the iframe/reload workarounds, and the outdated "single
  stream" limitation note has been removed since Fluidd and Mainsail
  can now view the camera independently and at the same time.
---

## Timelapse Frame Capture Fix — June 23, 2026
### Fixed
- **Timelapse never produced a video** — Moonraker's `[timelapse]`
  component calls `wget` to grab each frame from the go2rtc snapshot
  endpoint, but `wget` lives at `/opt/bin/wget` on this firmware
  (not a busybox applet) and isn't on the PATH Moonraker's
  `shell_command` subprocess uses. Every `TIMELAPSE_TAKE_FRAME` call
  failed with `FileNotFoundError`, so no frames were ever captured
  and rendering was skipped. `patch_stock_configs()` now symlinks
  `/usr/bin/wget` to `/opt/bin/wget` on install.
---

## helper.sh First-Run Fix — June 22, 2026

### Fixed
- **helper.sh failed to run for everyone on first setup** —
  `SCRIPTS_DIR` was already set to `.../helper-script/scripts`, but
  the line that sources `system.sh` appended another `/scripts/`
  segment, producing a path that doesn't exist:
  `scripts/scripts/system.sh`. This crashed `helper.sh` immediately
  on launch, before the menu ever appeared, blocking first-time setup
  entirely. Reported by a user attempting their first install.

---

## Metadata Upload Race Condition Fix — June 22, 2026

### Fixed
- **queue_gcode_uploads race condition** — Stock `moonraker.conf` ships
  with `queue_gcode_uploads: False`. This causes Mainsail/Fluidd to
  poll for gcode metadata before background extraction finishes on
  larger files, producing a flood of "Metadata not available" errors
  and leaving print history permanently showing "Unknown" as the
  slicer. The helper script now flips this to `True`, so the UI
  properly waits for extraction to complete before requesting
  metadata.

---

## Moonraker Include Fix — June 22, 2026

### Fixed
- **Moonraker silently ignoring UDISK extension config** — The stock
  Creality moonraker init script only loads
  `/usr/share/moonraker/moonraker.conf`. The UDISK config at
  `printer_data/config/moonraker.conf` (where `[timelapse]` and the
  HelixScreen update_manager settings live) was never actually read by
  Moonraker. The helper script now adds a proper `[include]` directive
  to wire this up automatically, and guards against a recursive
  include loop.

  This was the root cause of prints getting stuck at 99% and showing
  as "Cancelled" in history instead of "Complete" — `TIMELAPSE_RENDER`
  would throw an unregistered-remote-method error partway through
  `END_PRINT`, which aborted the gcode stream before the file finished
  reading.

- **Missing END_PRINT underscore fixes** — `_PRINT_PREPARE_CLEAR`,
  `_END_PRINT_Z_SAFE`, `_QMODE_EXIT`, `_END_PRINT_POINT`, and
  `_WAIT_TEMP_START` were still called with underscores from inside
  other macros even though their own definitions were already patched.
  These internal calls are now fixed too.

---

## Bed Mesh Edge Artifact Fix — June 17, 2026

### Fixed
- **Bed mesh edge spike** — Stock Creality firmware sets `mesh_min: 5,5`
  which causes the adaptive bed mesh algorithm to probe too close to the
  bed edge, producing false spike readings at the front-left corner. The
  helper script now automatically patches this to `mesh_min: 20,20` on
  startup via `patch_stock_configs()` in `system.sh`.

  The Creality adaptive `BED_MESH_CALIBRATE` ignores the `probe_count`
  parameter — it always decides its own probe density. Moving `mesh_min`
  to `20,20` avoids the edge entirely and produces a clean smooth mesh
  showing the real bed warp profile.

---

## CFS Load/Unload Fix — June 17, 2026

### Bug Fixes

**`box.cfg` and `gcode_macro.cfg` — Macro underscore prefix bug:**
The stock Creality firmware ships `box.cfg` and `gcode_macro.cfg` with all
CFS-related macros prefixed with an underscore (e.g. `_BOX_QUIT_MATERIAL`,
`_WAIT_TEMP_START`, `_END_PRINT_POINT`). In Klipper, a leading underscore
makes a macro private/hidden — it cannot be called by the CFS system, the UI,
or other macros. This caused the entire CFS load/unload sequence to silently
fail with a cascade of errors.

The helper script now automatically patches both files on every startup via
`patch_stock_configs()` in `system.sh`.

Errors resolved by this fix:

- `key865` — retrude error, failed to exit connections
- `key789` — position tracking error on X/Y axes
- `key22` — no trigger on Y after full movement
- `key274` — unknown g-code state: helix_cfs_load
- `Unknown command: WAIT_TEMP_START`
- `Unknown command: END_PRINT_POINT`
- `Unknown command: CANCEL_CHAMBER_FAN_SWITCH`

**`useful_macros.sh` — Conflicting macro override:**
`useful_macros.sh` was installing its own versions of `START_PRINT`,
`END_PRINT`, `PAUSE`, `RESUME`, and `CANCEL_PRINT`, overwriting the stock
Creality versions which have full CFS integration (`BOX_START_PRINT`,
`BOX_END`, `BOX_END_PRINT` etc.). This broke filament loading and unloading
during prints. These macros have been removed from `useful_macros.sh` — the
stock versions are used instead.

---

## Mainsail Macro Fixes — June 17, 2026

Systematic testing of all Mainsail macros revealed and fixed several bugs in the helper script and installed config files.

### Bug Fixes

**`fans.sh` — SET_FAN0 / SET_FAN2 PWM scaling bug:**
`SET_FAN0` and `SET_FAN2` were converting the S parameter (0-255) to a 0.0-1.0 PWM value before passing it to `SET_PIN`. However, `fan0` and `fan2` in `printer.cfg` have `scale: 255`, which means `SET_PIN` already expects 0-255 values. The double conversion was causing fans to run at tiny fractions of the requested speed. Fixed by removing the PWM conversion — raw 0-255 values are now passed directly.

**`z_offset.sh` — SET_Z_OFFSET / RESET_Z_OFFSET require homing first:**
`SET_Z_OFFSET` and `RESET_Z_OFFSET` were calling `SET_GCODE_OFFSET Z=x MOVE=1` without first homing the printer. `MOVE=1` requires a homed toolhead or Klipper errors. Fixed by adding `G28` before the offset is applied in both macros.

**`useful_macros.sh` — post-install patch for stock `gcode_macro.cfg`:**
The stock Creality `gcode_macro.cfg` contains two bugs that cause Mainsail macros to fail:

- **`PROBE_COUNT=` bug:** `G29` and `BED_MESH_CALIBRATE_START_PRINT` build the `PROBE_COUNT` parameter as `'PROBE_COUNT' + params.PROBE_COUNT`, missing the `=` sign, producing invalid gcode like `PROBE_COUNT9,9` instead of `PROBE_COUNT=9,9`.
- **Internal macro name references:** `END_PRINT` and `START_PRINT` call internal helper macros (`END_PRINT_Z_SAFE`, `Qmode_exit`, `PRINT_PREPARE_CLEAR`, `END_PRINT_POINT`, `WAIT_TEMP_START`) that have been renamed with a `_` prefix to hide them from Mainsail. The call sites were not updated.

`useful_macros.sh` now runs a python3 patch on `gcode_macro.cfg` after install to fix both issues automatically.

**`shapers.sh` — BELTS_SHAPER_CALIBRATION / EXCITATE_AXIS_AT_FREQ homing crash:**
Both macros call `G28` when the printer is not homed. If a bed mesh is loaded, `G28` triggers `BED_MESH_PROFILE LOAD=default` at the end of homing which then causes a crash because the mesh probe points conflict with the current toolhead position. Fixed by adding `BED_MESH_CLEAR` before `G28` in both macros. `EXCITATE_AXIS_AT_FREQ` also adds `M400` after `G28` to ensure homing completes before the resonance test begins.

### Macro Visibility (Mainsail)

All internal and touchscreen-only macros in `gcode_macro.cfg`, `box.cfg`, `timelapse.cfg`, `sensorless.cfg`, and `printer_params.cfg` were prefixed with `_` to hide them from the Mainsail macro list. This leaves only user-facing macros visible. The `useful_macros.sh` post-install patch handles the renames in `gcode_macro.cfg` automatically on fresh installs.

### Macros Tested and Confirmed Working

The following macros were tested end-to-end on a K2 Plus with firmware v1.1.260206:

`ACCURATE_G28`, `BED_LEVELING`, `BED_MANUAL_CAL`, `BELT_TENSION`, `BELTS_SHAPER_CALIBRATION`, `CALIBRATE_CUT_POS`, `CHAMBER_COOL`, `CHAMBER_HEAT`, `CHAMBER_STATUS`, `EXCITATE_AXIS_AT_FREQ`, `FANS_OFF`, `GET_TIMELAPSE_SETUP`, `INPUT_SHAPER_CALIBRATION`, `M141`, `M600`, `MAINSAIL_HOME`, `MAINTENANCE_ITEM`, `PID_CHAMBER`, `PID_HOTEND`, `RESET_Z_OFFSET`, `RESTORE_FANS`, `RESTORE_SHAPERS`, `SAVE_FANS`, `SAVE_Z_OFFSET`, `SET_FAN0`, `SET_FAN2`, `SET_Z_OFFSET`, `WARMUP`, `Z_AXIS_CALIBRATION`, `Z_TILT_CALIBRATE`

---

## Entware Package Manager — June 8, 2026

Entware package manager successfully installed on the K2 Plus using a Python-based wget shim to bootstrap the installer. This bypasses the ARM ABI incompatibility (K2 Plus uses armhf hard-float, Entware's armv7sf soft-float binaries work via the shim approach).

Added as **option 15** in the helper script.

**What Entware provides:**
- Hundreds of Linux packages via opkg
- git, nano, htop, curl, openssh-sftp-server and much more
- Persistent across reboots via rc.local

Full credit to [vsevolod-volkov](https://github.com/vsevolod-volkov/K2Plus-entware) for the wget shim solution.

---

## Mainsail Camera Support — June 7, 2026

Camera support extended to Mainsail in addition to Fluidd.

**Changes:**

- go2rtc proxy added to port 4409 (Mainsail) nginx block with `$args` passthrough for Mainsail WebSocket compatibility
- Mainsail index.html gets JavaScript injection to force `enabled: true` on webcams (Mainsail v2.17.0 filters cameras by enabled field which Moonraker does not store)
- Single camera entry in Moonraker named "K2 Camera" using port 4409, works for both Fluidd and Mainsail
- go2rtc config updated with `origin: '*'` to allow cross-origin WebSocket connections between ports 4408 and 4409

---

## Camera Support for Fluidd — Full Story — June 5-7, 2026

After extensive research, reverse engineering, and testing, a fully working camera solution was developed for the K2 Plus that integrates the camera feed directly into the Fluidd dashboard.

### Investigation (June 5, 2026)

All known approaches were investigated:

- **WebRTC (go2rtc, camera-streamer, MediaMTX)** — The K2 Plus camera uses a proprietary Creality WebRTC protocol that is incompatible with all standard Fluidd/Mainsail WebRTC camera types
- **Direct V4L2 access** —  reports  — completely locked behind Creality firmware
- **Entware + mjpg-streamer** — Incompatible due to ARM ABI mismatch (K2 Plus uses armhf hard-float, Entware only provides armv7sf soft-float)
- **Python3 MJPEG streamer** — Failed because V4L2 device reports no capabilities
- **cam_app socket interception** —  outputs to  using an undocumented binary protocol

### Breakthrough (June 6, 2026)

The K2 Plus camera WebRTC protocol was reverse engineered by inspecting the raw HTTP traffic to port 8000. Key findings:

- The camera accepts WebRTC SDP offers via HTTP POST to 
- The SDP offer must be wrapped in a JSON object  and base64 encoded
- The camera responds with a base64 encoded JSON answer containing the SDP response
- go2rtc sends plain SDP — a Python bridge was written to translate between the formats

**k2rtc.py** — A custom Python WebRTC bridge was developed that:
1. Receives plain SDP from go2rtc
2. Wraps it in JSON and base64 encodes it for the K2 camera
3. Decodes the base64 JSON response and returns plain SDP to go2rtc

With the correct ICE candidate configuration ( in go2rtc.yaml) the stream worked in go2rtc's stream.html.

### Fluidd Integration (June 6-7, 2026)

Getting the stream into Fluidd required solving several additional problems:

- **Fluidd enable toggle bug** — Fluidd v1.37.1 stores the camera  state separately from Moonraker. Our Moonraker version does not support the  field. A JavaScript injection in  was used to force-enable the camera widget.
- **WebSocket routing** — Fluidd connects to go2rtc via WebSocket at . Nginx needed a specific proxy rule to add  to the WebSocket URL.
- **Stream not found** — go2rtc reported  because the stream was not pre-connected. The k2rtc.py pre-connect function was added.
- **Dual receiver bug** — The root cause of intermittent failures: go2rtc creates two internal receivers when connecting to the K2 camera and routes video to the wrong one. A hidden iframe in Fluidd keeps a permanent background WebRTC connection open, forcing correct routing.
- **Auto-reload** — sessionStorage-based JavaScript detects when the stream is ready (500KB received) and automatically reloads Fluidd once to show the camera feed.

### Final Solution — June 7, 2026

The complete working solution consists of:

1. **k2rtc.py** — Python WebRTC bridge translating go2rtc SDP to K2 Plus base64 JSON format
2. **go2rtc v1.9.14** — ARM hard-float stream converter
3. **Hidden iframe** — Keeps background WebRTC connection open for correct go2rtc routing
4. **JavaScript injection** — Auto-enables camera widget and auto-reloads page when stream is ready
5. **camera_watchdog.py** — Monitors stream and reconnects if dropped
6. **Nginx proxy** — Routes WebSocket with  parameter
7. **rc.local startup** — Starts everything automatically after boot with 60 second delay

**Result:** Camera feed appears automatically in Fluidd dashboard after boot with no manual steps required.

Full credit to [DnG-Crafts](https://github.com/DnG-Crafts/K2-Camera) for the original WebRTC discovery and [AlexxIT](https://github.com/AlexxIT/go2rtc) for go2rtc.

---

## Helper Script Improvements — June 6, 2026

Full end-to-end test of all 24 menu options completed. The following improvements were made:

**Already-installed checks:**
All install scripts (options 1-12) now detect if a feature is already installed and prompt to reinstall rather than running blindly.

**Remove confirmations:**
All remove scripts now show a warning and require y/N confirmation before removing any feature.

**Backup confirmation:**
Option 16 (Backup Klipper configuration) now asks for confirmation before running.

**Restart confirmations:**
Options 18 (Restart Klipper), 19 (Restart Moonraker), and 20 (Restart Nginx) now ask for confirmation before restarting.

**Fluidd nginx restore:**
Option 8 (Fluidd) now includes a third sub-option to restore the nginx block only (port 4408), matching the same option already available for Mainsail (port 4409).

**Stub scripts for unimplemented features:**
Options 13 (OctoEverywhere), 14 (Mobileraker Companion), and 15 (Git Backup) now show a friendly message instead of crashing. These features are not yet implemented for K2 Plus.

**HelixScreen moonraker.conf cleanup:**
HelixScreen installer adds an `[update_manager]` section to moonraker.conf which is not supported on K2 Plus. The helixscreen.sh script now automatically removes this section after installation.

---

## HelixScreen Integration — June 6, 2026

HelixScreen v0.99.72 was successfully installed and tested on the Creality K2 Plus.

**What works:**

- Modern touchscreen UI replacing the stock Creality interface
- Temperature monitoring and control
- Print management and history
- Homing, movement, and all Klipper controls
- Auto-updates via Fluidd/Mainsail update manager
- CFS (Color Filament System) support

**Known limitation:**

- WiFi management shows as unavailable in HelixScreen — this is cosmetic only. The K2 Plus uses a proprietary WiFi management system that HelixScreen cannot access. The printer WiFi connection is not affected.

HelixScreen has been added to the helper script as option 12 and documented in the wiki. Full credit goes to [prestonbrown](https://github.com/prestonbrown) and the HelixScreen contributors for their excellent work and explicit K2 series support.

---

## Sw3Defy K2 Plus Helper Script Wiki

### v1.0.0 — June 1, 2026

Initial release of the Creality K2 Plus Helper Script Wiki and companion helper script.

**Wiki:**

- Full K2 Plus documentation written from scratch based on live hardware verification
- All paths updated to `/mnt/UDISK/` (K2 Plus filesystem)
- All service commands updated to OpenWrt rc.d (`/etc/init.d/S55klipper restart` etc.)
- Root password documented as `creality_2024`
- K2 Plus-specific pages: CFS, heated chamber, dual-Z, LIS2DW accelerometer
- Removed all K1/Ender-3 specific content
- OrcaSlicer page updated for 350×350×360mm build volume and chamber temperature support

**Helper Script:**

- Built from scratch for K2 Plus — not a port of the K1 script
- Installs to `/mnt/UDISK/helper-script/`
- Moonraker extension approach: wraps stock read-only config with persistent `/mnt/UDISK/printer_data/config/moonraker.conf`
- No `supervisorctl` dependency — uses OpenWrt rc.d throughout
- Features included: Moonraker Extensions, Fluidd (repair/update), Mainsail, KAMP, Fans Control Macros, Useful Macros, Improved Shapers Calibrations, Save Z-Offset Macros, M600 Support, Moonraker Timelapse, Camera Support for Fluidd and Mainsail (WebRTC via go2rtc), HelixScreen, Entware Package Manager, Git Backup, OctoEverywhere, Mobileraker Companion
- CFS-aware macros for K2 Plus Combo
- Chamber heater integration in START_PRINT and WARMUP

---

## Original Guilouz Creality Helper Script

This wiki is forked from [Guilouz/Creality-Helper-Script-Wiki](https://github.com/Guilouz/Creality-Helper-Script-Wiki).
For the K1 Series changelog, see the [original changelog](https://guilouz.github.io/Creality-Helper-Script-Wiki/changelog/).
## CFS Cut Stall and START_PRINT Crash Fix — June 23, 2026
### Fixed
- **CFS cut-position X-axis stall (key789)** — `motor_control.cfg` was
  missing the closed-loop X-stepper PID/protection tuning block
  (notably `x_protection_param_prt_track_max_err`), making the X axis
  trip a position-tracking error during the cut-position move
  (`CR_BOX_CUT`). The cut never completed cleanly, leaving filament
  debris that built up over repeated load/unload cycles and caused
  recurring clogs. `patch_stock_configs()` now restores
  `motor_control.cfg` from stock automatically if it has been
  modified or truncated.
- **START_PRINT crash on empty params** — `M140 S` with no value
  crashed/shut down the printer when `START_PRINT` was called without
  explicit BED_TEMP/EXTRUDER_TEMP (e.g. from HelixScreen's
  file-browser print flow). Fixed to use the macro's own safe default
  variables instead of raw, unguarded params.
---
