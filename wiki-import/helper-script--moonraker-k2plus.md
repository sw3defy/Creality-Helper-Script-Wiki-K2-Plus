# Moonraker and Nginx — K2 Plus

> **28 November 2026 — development only**
> Public Helper Script installation remains suspended. The legacy distribution was withdrawn. No replacement release is approved. See the [maintenance reference](helper-script--maintenance-candidate) for candidate behavior and outstanding validation.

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

See [Safe Update Audit](helper-script--safe-update-audit) and [Moonraker Timelapse](helper-script--moonraker-timelapse-k2plus).
