# Helper Script interface

The source-only Core 0.3.100-dev / Recovery v96 interface is ready for owner review. The development printer remains on its previously accepted version. This interface has not received physical acceptance. Public installation remains disabled.

[Colored terminal previews](interface-preview.html) · [Source dispatch and confirmation details](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/545a01a766368e7b6e52ed929d3e046293f9cab1/docs/interface-finalization.md)

## Current release acceptance plan

- **Option 06 — A Better Input Calibration (planned):** shared Fluidd/Mainsail macro using the verified native Klipper X/Y calibration and automatic saving only after both axes succeed. Preserve native Creality calibration and unrelated settings.
- **Printer and CFS information:** verify actual model, firmware, architecture, OS, platform, IP, printer state, CFS connection/unit count and detected capacity; refresh automatically and with R. Unknown remains unknown; capacity is not mechanical readiness.
- **Feature review:** compare all 22 options with original requirements. Distinguish implemented functionality, limitations, and pending physical acceptance.
- **Additional macro research:** compare useful calibration, diagnostic and maintenance macros against native Creality capability. Only owner-approved, verified-compatible additions may be implemented; no duplicate macro collections.
- **Physical acceptance:** after owner approval, guarded complete uninstall, stock checks, fresh installation and feature-by-feature acceptance in order. Existing safety holds remain; no motion or native configuration save is authorized here.

[Calibration development](improved-shapers-calibrations-k2plus.md) · [Acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/final-physical-acceptance.md)

## Current offline menu (not the final approved menu)

| Option | Function | Guide |
| --- | --- | --- |
| 01 | Stock Reference & Recovery Library | [Guide](stock-reference-library.md) |
| 02 | Install / Restore Stock Moonraker | [Guide](moonraker-k2plus.md) |
| 03 | Install / Update Full Fluidd | [Guide](fluidd-k2plus.md) |
| 04 | Install / Update Full Mainsail | [Guide](mainsail-k2plus.md) |
| 05 | Camera Support | [Guide](../configurations/configure-camera.md) |
| 06 | Input Shaper Analysis — A Better Input Calibration planned | [Guide](improved-shapers-calibrations-k2plus.md) |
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

Use 0 to exit or go back and R to refresh display observations. Installed status comes from the ownership record; it does not prove a service is healthy. Each state-changing action explains its scope and asks `Do you want to proceed? (y/n):`. Empty input, no, EOF and Ctrl+C cancel. Native restoration remains separately restricted.

Options 21 and 22 preserve the stock reference and independent recovery. Option 22 requires its own confirmation. Cloud pairing, live private uploads, native configuration restoration and hardware operations require separate authorization.
