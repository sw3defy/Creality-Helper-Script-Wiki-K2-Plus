## Current status — 24 December 2026

The installed Core 0.3.109-dev interface contains 23 consecutively numbered options. Installation/removal progress and phase percentages are retained. The physical acceptance register is the authoritative current status; do not rely on older menu numbering.

[Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md). Public installation remains disabled.

---

**Historical development records below:** versions, option numbers, examples and installation instructions are retained as evidence, not current deployment instructions.

## Current physical acceptance — 0.3.106-dev / v99

The installed direct Git interface has 23 options. Fluidd and Mainsail are active. Camera, calibration, advanced macros, restore and recovery have outstanding gates. Public installation remains disabled.

[23-option acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/701ba1f6d5085127c246ec01612eec44ba327c9f/docs/v106-physical-acceptance.md)

---

## Earlier records

## Current offline candidate — 0.3.103-dev / v96

The 23-option feature freeze adds independently managed advanced macros and
scoped native restoration. The installed baseline remains 0.3.99-dev / v96.
Public installation is disabled. No physical acceptance was performed.

[Advanced macros](advanced-klipper-macros.md) · [Native restoration](native-restoration.md) ·
[23-option preview](final-feature-interface-preview.html) ·
[Acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/94f5167572c3bfddeb41d2f88903c67e8b45192f/docs/final-physical-acceptance.md)

The material below retains historical development evidence.

---

# Helper Script interface

Core 0.3.101-dev / Recovery v96 is a source-only review. The development
printer remains on 0.3.99-dev / v96. Public installation is disabled.

[Current calibration and menu preview](calibration-interface-preview.html) |
[Functional requirements review](final-functional-review.md) |
[Physical acceptance register](final-physical-acceptance.md)

Option 06 is blocked for safe automatic saving and the active motion hold.
Its existing read-only analysis remains available. Option 08 supports a
separate Linux desktop; native touchscreen integration remains locked.
[Advanced Klipper Macros assessment](advanced-macro-assessment.md) is research only.

## Current offline menu

| Option | Function | Guide |
| --- | --- | --- |
| 01 | Stock Reference & Recovery Library | [Guide](stock-reference-library.md) |
| 02 | Install / Restore Stock Moonraker | [Guide](moonraker-k2plus.md) |
| 03 | Install / Update Full Fluidd | [Guide](fluidd-k2plus.md) |
| 04 | Install / Update Full Mainsail | [Guide](mainsail-k2plus.md) |
| 05 | Camera Support | [Guide](../configurations/configure-camera.md) |
| 06 | A Better Input Calibration — blocked | [Guide](improved-shapers-calibrations-k2plus.md) |
| 07 | Timelapse | [Guide](moonraker-timelapse-k2plus.md) |
| 08 | HelixScreen | [Guide](helixscreen-k2plus.md) |
| 09 | Entware Package Manager | [Guide](entware-k2plus.md) |
| 10 | OctoEverywhere | [Guide](octoeverywhere.md) |
| 11 | Mobileraker Companion | [Guide](mobileraker-companion-k2plus.md) |
| 12 | GitHub Configuration Backup | [Guide](git-backup.md) |
| 13 | Backup Klipper Configuration | [Guide](backup-and-restore-klipper-configuration-files.md) |
| 14 | Prepare Selective Configuration Restore | [Guide](backup-and-restore-klipper-configuration-files.md) |
| 15 | View Klipper log | [Guide](index.md) |
| 16 | View Moonraker log | [Guide](index.md) |
| 17 | Show Installed Features | [Guide](index.md) |
| 18 | Check Add-on Updates | [Guide](modular-git-releases.md) |
| 19 | Audit Moonraker configuration | [Guide](moonraker-k2plus.md) |
| 20 | K2 Plus Firmware Inspector | [Guide](index.md) |
| 21 | Disable All Add-ons (Stock Mode) | [Guide](recovery.md) |
| 22 | Uninstall Helper Script and Restore Stock | [Guide](recovery.md) |

Use 0 to exit or go back and R to refresh display observations. Installed status comes from the ownership record; it does not prove a service is healthy. Each state-changing action explains its scope and asks `Do you want to proceed: yes (y) / no (n)?`. Empty input, no, EOF and Ctrl+C cancel. Native restoration remains separately restricted.

Options 21 and 22 preserve the stock reference and independent recovery. Option 22 requires its own confirmation. Cloud pairing, live private uploads, native configuration restoration and hardware operations require separate authorization.
