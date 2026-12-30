---
name: prod-backups
description: "⚠️ Production backups (checked 2026-12-07): the Postgres DB has NO automatic backup; files only in cPanel's 2-day backups; nothing off-server. R2 free tier, no documents bucket yet."
metadata:
  node_type: memory
  type: project
  originSessionId: 42381dd7-7977-4afd-91c1-39576d50875b
  modified: 2026-12-08T00:21:25.706Z
---

- Database `va_dashboard` (Postgres 17, 225 MB on 2026-12-07) is NOT a cPanel-managed DB (no `hlrihub_` prefix, UAPI Postgresql list is empty), so cPanel account backups do not include it. **Since 2026-12-08 00:20 UTC:** nightly cron `40 2 * * * $HOME/bin/va-db-backup.sh` → `~/db-backups/va_dashboard-YYYYMMDD.dump` (pg_dump -Fc, ~33 MB, checked with `pg_restore --list`), keeps 14, dir 700 / files 600, failures to `~/db-backups/backup-failures.log`, `last-success` timestamp. Still ON THE SAME SERVER: the off-server copy to a private R2 bucket waits for the owner's approval.
- cPanel/WHM backups: `uapi Backup list_backups` showed only 2 dates (daily, 2 kept), stored in root-only `/backup`; whether they go off-server is unknown (host must say). No JetBackup.
- All documents and attachments live on the server's local disk (`storage/app`, 848 MB; `FILESYSTEM_DISK=local`, dashboard `AWS_*` empty). The cloud session is building R2 storage and a move command.
- R2 (Kamyar's Cloudflare, ego Profile 54): buckets `voiceaccountant-media` (public, storage.voiceaccountant.com) and `snapdance-media`; $0 billable (free tier). A private documents bucket + scoped token need the owner's approval first.
