<div align="center">

# Pterodactyl — Server Backups with MySQL

**Admin backup manager for Pterodactyl: file backups (Wings), MySQL database dumps, lock/unlock, scheduling and one-click "backup now".**

A new **Backups** tab in the admin panel (MANAGEMENT section) that extends Pterodactyl with database backups and a per-server daily schedule — installed by a **single self-contained Bash script**, no frontend build required.

[![Node.js ≥ 22](https://img.shields.io/badge/Node.js-%E2%89%A5%2022-339933?logo=nodedotjs&logoColor=white)](#requirements)
[![PHP / Blade](https://img.shields.io/badge/PHP-Blade-777bb4?logo=php&logoColor=white)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

<p align="center">
  <img src="screenshots/backups.png" alt="Admin Backups tab: per-server file and database backups with schedule and lock" width="900">
</p>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [The three stages](#the-three-stages)
- [How database backups work](#how-database-backups-work)
- [How scheduling works](#how-scheduling-works)
- [Safety & rollback](#safety--rollback)
- [Uninstall](#uninstall)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Disclaimer](#disclaimer)

---

## Overview

This adds an **admin-side Backups manager** to Pterodactyl. For every server it shows:

- **File backups** (the panel's built-in Wings backups) — list, **lock/unlock**, download, and **create on demand**.
- **Database backups** — `mysqldump` of the server's databases (single or all), with **lock/unlock**, download (`.sql.gz`) and delete.
- **A daily schedule** — pick an hour and whether to back up files and/or databases; it runs automatically via the Laravel scheduler.

Everything ships as **one self-contained Bash script** (all source embedded as base64; it runs the three install stages in sequence). It is **PHP + Blade only** — no `yarn`/Node frontend build, so installation is fast and low-risk.

> Intended for single-operator panels. The admin tab manages all servers.

---

## Features

| Feature | Description |
| --- | --- |
| **Admin Backups tab** | New entry under MANAGEMENT, lists every server's backups |
| **File backups (Wings)** | Uses the panel's `InitiateBackupService`; lock/unlock + download + "backup now" |
| **Database backups** | `mysqldump` per database or all of a server's databases → `.sql.gz` |
| **Lock / Unlock** | Locked backups can't be deleted (files and databases) |
| **Download** | Files (signed Wings URL) and databases (local `.sql.gz`) |
| **Daily schedule** | Per server: hour + files/databases toggles, runs once a day |
| **Native dark theme** | Matches the panel's slate-navy admin styling |

---

## Requirements

| Component | Requirement |
| --- | --- |
| **Pterodactyl panel** | Installed at `/var/www/pterodactyl` |
| **mysqldump** | In `PATH` (stage 2) — `apt install mariadb-client` if missing |
| **gzip** | In `PATH` (stage 2) |
| **Laravel cron** | `* * * * * php artisan schedule:run` must be active for stage 3 |
| **Access** | `root` (SSH) |
| **Backup** | Take a full panel + database backup before installing |

---

## Installation

One script installs everything. It is interactive (asks once before starting), runs the three stages in order, backs up every edited file, validates PHP syntax, and rolls back on failure.

### Option A — manual upload

```bash
# from your local machine:
scp pterodactyl-server-backup-with-mysql.sh root@YOUR_SERVER_IP:/root/

# on the server:
cd /root
chmod +x pterodactyl-server-backup-with-mysql.sh
sudo ./pterodactyl-server-backup-with-mysql.sh
```

### Option B — one-liner

```bash
curl -fsSL https://raw.githubusercontent.com/maateusz6666/pterodactyl-server-backup-with-mysql/main/pterodactyl-server-backup-with-mysql.sh -o backups.sh
chmod +x backups.sh
sudo ./backups.sh
```

When it finishes, open the panel admin → **MANAGEMENT → Backups** and hard-refresh (`Ctrl+Shift+R`).

The script is **idempotent** — re-running it re-applies only the missing pieces. If a stage fails it rolls **itself** back and stops; fix the cause and re-run (already-installed stages are skipped).

---

## The three stages

The single script runs these three stages back-to-back. Each stage has its own pre-flight check, backups and rollback, so they are still installed independently and safely.

| Stage | Adds | Risk |
| --- | --- | --- |
| **1** | Backups admin tab + list + file backup **lock/unlock** | Low (read + flag toggle) |
| **2** | `database_backups` table + `mysqldump` service + DB backup actions | Medium |
| **3** | `backup_schedules` table + scheduler command + schedule UI + **backup now** + downloads | Medium |

Stage 2 requires stage 1; stage 3 requires stages 1 and 2. Each stage checks this and refuses to run out of order — and because every stage is idempotent, re-running the whole script after a fix simply skips what's already in place.

---

## How database backups work

Database credentials are resolved exactly like Pterodactyl core does: host, port and username from the `DatabaseHost`, and the password is decrypted via Laravel's `Encrypter` (the same approach as `DynamicDatabaseConnection`).

**Integrity matters for backups.** The dump is **not** produced with a naive `mysqldump | gzip` shell pipe — that hides a `mysqldump` failure behind `gzip`'s exit code and would record an empty/corrupt dump as "successful". Instead the service:

1. runs `mysqldump --result-file=…` as its own process and checks **its** exit code + stderr,
2. validates the `.sql` file is non-empty,
3. compresses it with a separate `gzip` step.

Dumps are stored in `storage/app/database-backups/` as `<db>-<timestamp>.sql.gz`.

---

## How scheduling works

A per-server row in `backup_schedules` holds: hour (0–23), `backup_files`, `backup_databases`, `enabled`, `last_run_at`.

The artisan command `backups:run-scheduled` is registered in the Laravel scheduler to run **every minute** (`withoutOverlapping`). Each minute it backs up servers whose hour matches the current hour and that haven't run yet today, then stamps `last_run_at` — so each schedule fires **once per day**.

This relies on the standard Pterodactyl cron (`* * * * * php artisan schedule:run`). You can trigger it manually:

```bash
php artisan backups:run-scheduled   # acts on schedules set to the CURRENT hour
```

---

## Safety & rollback

- **Pre-change backups** — every edited file is copied to `*.s2bak.<timestamp>` / `*.s3bak.<timestamp>` (and `*.sbmbak.*` for stage 1).
- **Automatic rollback** — on any failure each script restores edited files, removes newly created files, rolls back **only its own** migration (`migrate:rollback --path=…`), and clears cache.
- **PHP validation** — every edited PHP file is checked with `php -l` before proceeding.
- **Locked backups are protected** — deletion is blocked until unlocked.

---

## Uninstall

Reverse order (stage 3 → 1). Restore the `*.bak` copies created during install and roll back the migrations:

```bash
cd /var/www/pterodactyl

# stage 3
php artisan migrate:rollback --path=database/migrations/2024_03_01_000000_create_backup_schedules_table.php --force
rm -f app/Models/BackupSchedule.php app/Console/Commands/RunScheduledBackups.php

# stage 2
php artisan migrate:rollback --path=database/migrations/2024_02_01_000000_create_database_backups_table.php --force
rm -f app/Models/DatabaseBackup.php app/Services/Backups/DatabaseBackupService.php

# restore edited core files from the timestamped backups, e.g.:
ls -1 routes/admin.php.*bak.* app/Console/Kernel.php.*bak.* app/Http/Controllers/Admin/BackupController.php.*bak.*
#   cp <file>.<bak>.<timestamp> <file>   for each

# remove the admin tab files (stage 1) + menu link / route (restore admin.blade.php + admin.php backups)
rm -rf resources/views/admin/backups
rm -f app/Http/Controllers/Admin/BackupController.php

php artisan optimize:clear
```

> If you kept a full panel backup from before installing, restoring it is the cleanest uninstall.

---

## Troubleshooting

**Server Error on `/admin/backups` after re-running a stage.**
Usually a route the view references wasn't added (a guard skipped the route block). The scripts add each route independently now; if you still hit it, confirm the route exists: `php artisan route:list | grep admin.backups`.

**Database backup reported success but the file is tiny/empty.**
Shouldn't happen — the service validates the dump. If `mysqldump` can't authenticate, the backup fails loudly with the real error instead.

**Schedule never runs.**
Verify the cron: `crontab -l | grep schedule:run`. Without it, the Laravel scheduler (and therefore the backup schedule) never fires.

**File backup download does nothing.**
File backups live on the node; the button generates a signed Wings URL and redirects. The backup must be completed and successful.

---

## License

Released under the [MIT License](LICENSE).

Built on top of Pterodactyl's own backup services (`InitiateBackupService`, `DownloadLinkService`) and the standard admin UI conventions.

---

## Disclaimer

Provided "as is", without warranty. It modifies a production panel, its routes, its scheduler and its database, and it runs `mysqldump`. **Always take a full panel + database backup before installing.** Use at your own risk.
