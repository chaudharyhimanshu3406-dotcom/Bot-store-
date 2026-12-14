# Store Bot — Database Storage & Backup

## Files and environment

- Main SQLite database: `DATABASE_PATH` (default: `database.db` beside `main.py`).
- Local snapshots: `BACKUP_DIR` (default: `backups/` beside `main.py`).
- Retention: `BACKUP_KEEP` (default: `7`, minimum `1`).
- Owner: `OWNER_ID` (must be the numeric Telegram ID of the actual owner).
- Bot token: continue using `BOT_TOKEN` or the existing `token.txt` mechanism. Never share either.

Set paths to a mounted persistent volume, for example:

```env
OWNER_ID=YOUR_NUMERIC_TELEGRAM_ID
DATABASE_PATH=/var/data/store/database.db
BACKUP_DIR=/var/data/store/backups
BACKUP_KEEP=7
```

The application creates the database and backup directory automatically. Existing schema creation uses `CREATE TABLE IF NOT EXISTS` and additive migrations; it does not intentionally drop tables or reset records. Keep the old `database.db` in place when upgrading, or point `DATABASE_PATH` at its existing location.

## Hosting persistence

- **Render:** attach a persistent disk to the service and set `DATABASE_PATH` and `BACKUP_DIR` to paths under its mount directory (commonly `/var/data`). A filesystem outside the mounted disk may be cleared on deploy/restart.
- **Railway:** add a Volume and set both paths under its configured mount path (for example `/data`). Without a Volume, local files must be treated as ephemeral.
- **VPS:** use a stable directory such as `/opt/store-bot/data`; ensure the bot process user has read/write permission.
- **Termux:** use a stable private app directory or a verified persistent storage path. Android shared-storage permissions and process restrictions can affect availability; ensure the bot process can write there.
- **Other hosts:** use the provider's persistent disk/volume. If none exists, database and backups may disappear when the container is replaced. Telegram delivery gives an off-host copy, but does not make the local filesystem persistent.

## Owner commands

- `/database` — database path, size, user/purchase/download counts and backup count.
- `/download_db` — send a consistent snapshot of the current database.
- `/backups` — list local backup snapshots.
- `/backup` — create and send an immediate backup.
- `/backupstatus` — show last creation/delivery status.
- `/restore STORE_BACKUP_YYYY-MM-DD_HHMMSS.db` — request restore; confirm with the inline button. The bot first creates a safety backup.

All commands and restore confirmation are restricted to the exact `OWNER_ID` configured in the environment.

## Scheduling and safety

The bot creates a SQLite online-backup snapshot every 24 hours, validates it with `PRAGMA integrity_check`, saves it locally, and sends it to the owner. Failed Telegram deliveries retain the local file and are retried every 15 minutes. The newest seven verified snapshots are retained by default. Backups use SQLite's backup API, which safely includes committed WAL content. Do not manually copy only `database.db` while the bot is running; use `/download_db` or `/backup` instead.

Restore validates the chosen snapshot and creates a current-database safety snapshot before replacing the database. Stop other bot instances sharing the same database while restoring. Never run multiple bot processes against one SQLite file unless the deployment is designed for that arrangement.

## Validation status for this delivered ZIP

The modified `main.py` passed Python bytecode compilation (`py_compile`). A live Telegram delivery, full bot startup, real user transaction flow, and end-to-end restore could not be executed in this build environment because the Telegram runtime dependencies were not installed and outbound package access was unavailable. Run the bot on its target host and verify `/database`, `/backup`, `/backupstatus`, `/download_db`, and a test restore before relying on production backups.
