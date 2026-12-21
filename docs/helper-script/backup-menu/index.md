# Backup & Restore Menu

## Current development — 21 December 2026

Core 0.3.91-dev / Recovery v94 is installed on the development printer. The first pinned Git update succeeded; scoped native guards and service readiness passed, and existing feature states and recovery were preserved. The 97.723 s update exceeded the 30 s maximum. Public installation remains disabled. Current work focuses on simplifying installation while protecting native Creality files and native Moonraker. [Latest project status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/) · [Installation outcome](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/commit/5a7be204739f5f9b72085e12522db2639adc1ca3). Earlier status and measurements below are historical.

Option 17 now provides guided private GitHub repository setup and backup history; live synchronization remains pending. Options 19 and 20 retain their independent local archive and selective review roles.

## Current scope — 19 December 2026

Option 19 remains independent local backup. Option 17 live GitHub setup is pending. Option 20 reviews verified backups without applying native configuration.

[Physical report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-physical-acceptance.md) · [Offline correction](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v81-functional-review.md)

Earlier instructions below are historical.

## Current scope — v80 offline

Options 17, 19 and 20 provide private GitHub history and encrypted recovery, independent local archives, and guarded selective review respectively. Option 19 requires neither GitHub nor Entware.

Earlier instructions below are historical.

## Current scope — v79 offline

Options 17, 19 and 20 have distinct roles. Option 17 provides opt-in sanitized GitHub history; 19 creates independent private full archives; 20 reviews selected files.

Earlier instructions below are historical.

## Current scope — 18 December 2026

Option 19 preserves private backups. Offline v78 Option 20 provides private comparisons and guarded transactional restore. Native application remains locked.

Earlier instructions below are historical. See the [current development status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/).

## Current backup and restore status

Option 19 creates a private backup. The offline v77 candidate prepares a
selective review in Option 20 and does not apply changes to native files.
Older menu numbers and restore procedures below are historical.

Earlier dated instructions below are historical. See the [current status](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/).

!!! warning "November 2026 compatibility review"
    Backups should be checked for completeness and restore capability **before** any migration. The current review has not validated that every Helper Script restore routine is safe on all K2 Plus firmware revisions. Do not restore live configuration automatically based solely on this guide.


---

# Backup & Restore Klipper Configuration Files — K2 Plus

Regular backups protect your Klipper configuration from accidental deletion, factory resets, and firmware updates.

---

## Backup from Helper Script

From the helper script menu, select **option 18 — Backup Klipper configuration**.

The script creates a compressed archive of your entire `/mnt/UDISK/printer_data/config/` directory and saves it to `/mnt/UDISK/helper-script/backups/`. The last 5 backups are kept automatically.

---

## Restore from Helper Script

From the helper script menu, select **option 19 — Restore Klipper configuration**.

The script shows a numbered list of available backups with dates and sizes. Select the one you want to restore, confirm, and Klipper restarts automatically.

---

## Backup from Fluidd / Mainsail Console

Once **Useful Macros** are installed, you can trigger a backup directly from the printer interface:

```gcode
KLIPPER_BACKUP_CONFIG
```

The backup is saved as `backup_config.tar.gz` in your config folder, accessible via the Fluidd file manager.

---

## Backup via SSH

```bash
# Create a timestamped backup
tar -czf /mnt/UDISK/printer_data/config_backup_$(date +%Y%m%d_%H%M%S).tar.gz \
    -C /mnt/UDISK/printer_data config/

# List backups
ls -lh /mnt/UDISK/printer_data/config_backup_*.tar.gz
```

---

## Download Backups

You can download config backups via:

- **Fluidd File Manager** — navigate to the config folder, select the `.tar.gz` file, and download
- **SCP** from your computer:
    ```bash
    scp root@<printer-ip>:/mnt/UDISK/printer_data/config_backup_20260601.tar.gz ./
    ```
- **MobaXterm** — use the left panel file browser to download any file

---

## What to Back Up

At minimum, back up these files before any firmware update or factory reset:

| File | Contains |
|---|---|
| `printer.cfg` | Main Klipper config including SAVE_CONFIG block (Z offset, input shaper, CFS cut position) |
| `box.cfg` | CFS positions and calibration |
| `gcode_macro.cfg` | Stock Creality macros |
| `printer_params.cfg` | Print parameters |
| `useful_macros.cfg` | Helper script macros |
| `moonraker.conf` | Moonraker extensions config |

The `SAVE_CONFIG` block at the bottom of `printer.cfg` is especially important — it contains your calibrated values for bed mesh, input shaper, and CFS cut position.

!!! warning "After factory reset"
    All data under `/mnt/UDISK/printer_data/` is wiped by a factory reset. Always download a backup to your computer before performing a reset.


---

