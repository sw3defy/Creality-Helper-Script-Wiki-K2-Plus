# Creality K2 Plus Helper Script

> The historical topics below describe features and older installations. Use the [maintenance reference](helper-script--maintenance-candidate) for the current candidate menu.

The Helper Script extends the Creality K2 Plus and K2 Plus Combo with optional Klipper and web-interface features. **Preserving Creality's original printer functionality is the primary compatibility requirement.**

> **November 2026 development audit**
> Several legacy installers and removal paths are blocked on the unmerged maintenance branch pending compatibility, backup, and rollback validation. The published `main` script may still contain older behavior. Do not run an unattended install-all sequence.

## Start here

- [Installation and current limitations](helper-script--helper-script-installation)
- [Safe update audit and verified findings](helper-script--safe-update-audit)
- [Moonraker configuration and updater policy](helper-script--moonraker-k2plus)
- [Fan controls](helper-script--fans-control-macros-k2plus)
- [HelixScreen](helper-script--helixscreen-k2plus)
- [Backup and restore](helper-script--backup-and-restore-klipper-configuration-files)

## Design rules

1. Do not override stock `M106`/`M107`, CFS, homing, motor, or print-control macros merely to add web-interface conveniences.
2. Verify that Mainsail and Fluidd fan sliders preserve stock behavior; this is **not yet implemented or confirmed**.
3. Respect existing Moonraker startup configuration and avoid recursive includes.
4. Never delete a shared configuration or component without confirming ownership and providing rollback.
5. HelixScreen installation requires a confirmed immediate reboot and extra patience during first startup.
6. Audit, back up, and test each feature independently before enabling it.

See the [November 2026 changelog](changelog) for development changes.
