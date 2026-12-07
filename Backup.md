**English** · [Español](Backup-es)

# Backup

CyberGo keeps your agenda in a local database, so backups are plain files on your own disk that you can copy anywhere. Everything is in **Settings → Backup & data**.

## Automatic backups

| Option | Behavior |
|---|---|
| **Automatic backup** | Once a day, at launch when the last copy is more than 24 hours old |
| **Keep last** | How many automatic backups to keep (1–60); the default is seven |
| **Back up now** | Creates a backup immediately |
| **Restore** | Restores the data from a backup you select |

Automatic, manual and pre-restore copies are `.db` files named `cybergo-auto-…`, `cybergo-manual-…` and `cybergo-pre-restore-…`, kept in the `backups` folder beside the database.

If the local database file is damaged, the app still starts: CyberGo restores the newest usable backup and a notice at the top of the workspace tells you what happened.

## Before you import or upgrade

CyberGo is in alpha, so features and data formats may change. Keep a recent backup before importing a large CSV or trying a new build. If you lose both your password and your recovery code, restoring from a backup is the only remaining option.

## Import and export

These actions move individual items rather than the whole library, and they live in the same **Backup & data** section:

| Action | Format |
|---|---|
| **Export CSV** | Exports your items to a CSV file |
| **Import CSV** | Imports items from a CSV file |
| **Import ICS** | Imports events from a calendar file |

Imports validate the file first and report what was imported and what could not be read, so a malformed file never silently corrupts your agenda.

## Related

- [Settings](Settings) — the Backup & data section and the rest of the configuration
- [Installation & Setup](Installation-and-Setup) — where your data lives
- [FAQ](FAQ) — recovery code and alpha caveats
