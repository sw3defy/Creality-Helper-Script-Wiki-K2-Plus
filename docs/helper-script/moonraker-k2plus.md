## Current status — 24 December 2026

**Option 02 — Stock Moonraker** retains its prior scoped native assessment PASS. Option 20 audits Moonraker configuration. Native service remains authoritative; actual native restoration requires exact supported changes and applicable approval.

[Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md). Public installation remains disabled.

---

**Historical development records below:** versions, option numbers, examples and installation instructions are retained as evidence, not current deployment instructions.

## Current native restoration scope

Visible Option 02 restores only verified native Moonraker Python source from the approved device reference and read-only ROM. Configuration and databases remain untouched. See [native restoration](native-restoration.md).

---

> **Interface review** — [Current 22-option menu](interface.md). Current options 02 Install / Restore Stock Moonraker and 19 Audit Moonraker configuration. The revised interface is an offline source candidate; public installation remains disabled. Older screenshots and instructions below describe historical versions.

## Current scope — 19 December 2026

Native Moonraker remains authoritative on port 7125. Its configuration and authentication were not changed.

[Physical report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-physical-acceptance.md) · [Offline correction](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v81-functional-review.md)

Earlier instructions below are historical.

## Current scope — v80 offline

Native Moonraker remains authoritative on port 7125. The candidate does not replace it or change authentication.

Earlier instructions below are historical.

## Current scope — v79 offline

Native Moonraker remains authoritative on 7125. v79 does not replace it or change authentication.

Earlier instructions below are historical.

## Current scope — 18 December 2026

Native Moonraker remains authoritative on 7125. The v78 candidate does not change native Moonraker or authentication.

Earlier instructions below are historical. See the [current development status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/).

## Current native service

Native Moonraker remains authoritative on port 7125. Full Fluidd and Mainsail
use 4408 and 4409. No native Moonraker configuration or authentication changes
were part of the v76 core update.

Earlier dated instructions below are historical. See the [current status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/).

!!! warning "Historical guidance — not current deployment instructions"
    This page may describe retired menu numbers, ports, service changes, or stock-file edits. The public installer is disabled. Follow the [current Stock First status](index.md) and do not apply old changes to a printer.

# Moonraker and Nginx — K2 Plus

!!! warning "28 November 2026 — development only"
    Option 1 (Moonraker Extensions) has passed 25/25 isolated lifecycle tests and all four repository test suites. Final transaction safety review and live deployment remain pending. On the inspected K2 Plus, existing object-processing corrections and metadata processing were verified; Mainsail v2.19.0 was updated and its camera checked in a browser. Fluidd replacement remains blocked by an overlay filesystem rename failure. Fresh activation, reboot persistence, physical CFS and printing are not yet validated. Native Moonraker Update Manager remains disabled; the separate Safe Update Manager is not released. See the [development regression report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/61ba25f1d5b8747503a2689d51ea32808bf4d117/docs/moonraker-option-1-regression-2026-11-28.md). Do not patch startup scripts or add reverse includes.

## Verified K2 Plus startup configuration

A targeted diagnostic of an actual K2 Plus found:

- `/etc/rc.d/S56moonraker` links to `../init.d/moonraker`.
- The canonical service passes `/usr/share/moonraker/moonraker.conf` to Moonraker with `-c`; one instance was verified on firmware 1.1.5.5.
- `/usr/share/moonraker/moonraker.conf` includes `/mnt/UDISK/printer_data/config/moonraker.conf`.
- The user configuration contains `[file_manager]` and `[timelapse]` sections.

These are observations from the inspected printer, not a guarantee for every firmware version.

## Do not create a recursive include

**Do not add** `[include /usr/share/moonraker/moonraker.conf]` to the user config when the stock file already includes the user config. That produces an include cycle.

The previous installer tried to add this reverse include, patch the service startup, and restart Moonraker. The mutation code was removed from `scripts/moonraker.sh` in the development branch. The replacement development lifecycle supports verified adoption, owned removal and guarded recovery; it is not released.

## Update Manager

The Helper Script's intended Update Manager support must preserve the existing Moonraker configuration, avoid duplicate sections, and distinguish stock components from Helper Script-owned files. **Native Update Manager remains disabled.** A separate allowlisted Safe Update Manager (option 29) remains blocked. Do not infer that installing Mainsail or Fluidd requires replacing Moonraker.

## Timelapse and camera compatibility

Existing `[timelapse]` configuration may be used by other features. Never delete or archive the entire `moonraker.conf` as an uninstall shortcut. The camera, streaming routes, and installed Moonraker components must be inventoried before migration.

## Read-only audit

The maintenance branch provides `scripts/moonraker_audit.sh` for a read-only topology inspection and `scripts/migration_assessment.py` for **offline copies** of configuration files. These tools do not authorize modifying the live printer.

## Before enabling installation

A safe implementation must verify the active service config path, follow includes in both directions, detect duplicate sections, back up owned files, propose exact changes, and provide a tested rollback. Restart commands must be verified for the firmware in use. No service restart or printer reboot is part of this documentation update.

See [Safe Update Audit](safe-update-audit.md) and [Moonraker Timelapse](moonraker-timelapse-k2plus.md).
