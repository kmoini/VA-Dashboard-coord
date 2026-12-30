---
name: local-dev-run-windows
description: "How to run va-dashboard2 locally on Windows — composer dev gotchas (pail/pcntl, Vite IPv6 white screen, single-threaded serve)"
metadata: 
  node_type: memory
  type: project
  originSessionId: eaa51cfc-6d53-487f-b1cb-02b3d152a689
  modified: 2026-12-07T13:28:20.148Z
---

Running the dashboard locally on this Windows machine (verified 2026-06-16). The stock `composer dev` script does NOT work as-is here — three Windows-specific gotchas:

1. **`php artisan pail` crashes the whole stack.** Pail needs the `pcntl` PHP extension, which doesn't exist on Windows. Because `composer dev` runs the 4 processes with `--kill-others`, pail's crash kills server+queue+vite too. → Run the stack WITHOUT pail.

2. **Vite binds IPv6 `[::1]` → blank/white screen.** By default Vite writes `http://[::1]:5173` into `public/hot`; the browser on `127.0.0.1:8000` (IPv4) can't load the React entry from it, so the page renders blank. FIXED in [vite.config.js](vite.config.js): pinned `server.host: '127.0.0.1'` + `hmr.host: '127.0.0.1'` + `strictPort`. This is committed, so it applies to all devs (DuoSync — Kamyar/Shahab benefit too).

3. **`php artisan serve` is single-threaded → intermittent "Failed to fetch".** Overlapping XHRs (e.g. the ledger panel's attachment fetch + a save + an Inertia partial reload) get connection-refused. Fix: run with **`PHP_CLI_SERVER_WORKERS=10` AND the `--no-reload` flag** (workers are ignored without `--no-reload`). ⚠️ CORRECTION 2026-12-06: on Windows PHP prints "forking is not supported on this platform" and stays single-threaded anyway; expect slow uploads, do not rely on workers.

**Gotchas from the 2026-12-06 fast re-run:**
- The local `.env` has `LOG_LEVEL=warning`, which hides `MAIL_MAILER=log` output (mails are debug level): add `LOG_LEVEL=debug` per process when a test reads an email.
- Local platform admin = `dec-admin@example.test` (role `platform_admin`); Sarah is a FIRM super_admin and gets 403 on `/admin/*` and `/referrals/admin`. Reset with `php artisan platform:admin <email> --reset-password`.
- Voice tests without the browser mic prompt: override `navigator.mediaDevices.getUserMedia` in the page to build an `AudioContext` oscillator stream INSIDE the override (it runs in the click, so the context starts); awaiting `ctx.resume()` from a plain evaluate hangs.
- The developer Gemini key ([[gemini-key-rotation-2026-11]]) is free tier: its 500 requests/day were already used up at 02:25 UTC that day, so a local model step can be BLOCKED by Google 429.

**Gotchas from the test 30 run (2026-12-07):**
- `laravel.log` mails are already quoted-printable-decoded by Laravel's log transport: read them as is (decoding again corrupts `=17…` in links). The text part shows template escaping exactly (that is how LOC-39 `&amp;signature=` was found).
- Mail links use the request host (no `forceRootUrl`); CLI-sent mails use `APP_URL`, so override `APP_URL=http://127.0.0.1:8000`. For "private window" steps, log out (Log Out in the user menu, or POST `/logout` with the XSRF cookie) instead of switching hosts: signatures include the host.
- A per-process env change needs a restart of `artisan serve --no-reload` and the worker; kill only `php.exe` processes by command line (`Get-CimInstance Win32_Process -Filter "Name = 'php.exe'"`).
- The free developer Gemini key also gets HTTP 503 "high demand" on gemini-3.1-flash-lite (seven tries in 8 minutes): model steps then end BLOCKED.

**Working launch command (Git Bash):**
```
export PHP_CLI_SERVER_WORKERS=10; npx concurrently -c "#93c5fd,#c4b5fd,#fdba74" "php artisan serve --no-reload" "php artisan queue:listen --tries=1 --timeout=0" "npm run dev" --names=server,queue,vite --kill-others
```

App at **http://127.0.0.1:8000** (Vite assets on 5173). After stopping, orphan php/node may hold 8000/5173 — kill by PID from `netstat -ano`. Related: [[duosync-setup]].

**DB = Postgres `va_dashboard`, runs via LARAGON on D: (not a Windows service), PG 17.2 (checked 2026-12-05).** Binaries `D:\laragon\bin\postgresql\postgresql\bin\`; data dir `D:\laragon\data\postgresql`; PHP is `D:\laragon\bin\php\php-8.3.16-Win32-vs16-x64`. Connection: `DB_CONNECTION=pgsql DB_HOST=127.0.0.1 DB_PORT=5432 DB_USERNAME=postgres`, empty password. **It does NOT auto-start after a reboot** — when the app 500s with `SQLSTATE[08006] ... port 5432 failed: Connection refused`, Postgres is just down. Start it (no GUI needed; don't pipe its output, the pipe never closes):
```
"D:/laragon/bin/postgresql/postgresql/bin/pg_ctl.exe" -D "D:/laragon/data/postgresql" -w -l <logfile> start
```

**Gotchas from the December test run (2026-12-05):**
- ⚠️ NEVER run `php artisan test` in a shell that exported the local DB overrides: `phpunit.xml` sets `DB_CONNECTION=sqlite` WITHOUT `force`, so exported `DB_*` vars win and RefreshDatabase would wipe the local Postgres. Run tests in a fresh shell (optionally prefix `DB_CONNECTION=sqlite DB_DATABASE=:memory:`).
- The local `.env` has `QUEUE_CONNECTION=sync`: queued jobs run inside the request, and `POST /register` 500s (`RegisterFirmInMobileDirectoryJob`, local M2M keys missing). Use `QUEUE_CONNECTION=database` + `php artisan queue:work database --queue=default,mobile-sync` (like prod). Do NOT generate local M2M keys: their absence is what stops local jobs from calling the mobile API.
- PHP HTTPS fix without touching php.ini: an extra ini dir via `PHP_INI_SCAN_DIR` with `curl.cainfo` and `openssl.cafile` = `D:/laragon/etc/ssl/cacert.pem` (exists). With it PHP reached Gemini in ~1 s; the old "PHP to Gemini stall" did not occur.
- `php artisan tinker` stops at a PsySH "Trust and continue? (y/N)" prompt: run the same call from a small bootstrap PHP script instead.
- A server that must outlive the shell: start it with PowerShell `Start-Process` (env vars are inherited), not `&` in Git Bash.
(or open Laragon → Start All). Verify: `netstat -ano | grep :5432` listening, then `/login` → HTTP 200. There is no `*postgres*`/`*sql*` Windows service and no Docker container — don't look for those (verified 2026-06-18).

**HTTPS from local PHP is broken (found 2026-12-05):** `curl.cainfo` points at `F:\laragon\etc\ssl\cacert.pem`, which does not exist, so every outbound HTTPS call from PHP fails on this machine (Bank of Canada FX, Gemini, Intuit). Tests whose fixtures trigger such a call (e.g. currency conversion on a CAD row of a USD client) pass here and fail in CI, which has network. When a test differs between here and CI, suspect this first. The local `.env` is production-shaped (APP_ENV=production, pgsql): override per process, never edit it.
