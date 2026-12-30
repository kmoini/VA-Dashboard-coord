---
name: prod-error-log-sources
description: "Where dashboard production errors are kept (live log + weekly gz archives), how the hourly Teams 'New errors on production' post is built, and that hand-run scripts are tagged and left out of it since 2026-12-25"
metadata:
  node_type: memory
  type: reference
  originSessionId: 487af0ae-2528-4036-b78f-4576d6c736de
  modified: 2026-12-25T06:54:03.464Z
---

**Where the errors are (dashboard production, my.voiceaccountant.com):**
- The Teams post "New errors on production" is an hourly digest (`ops:error-alert`, `App\Console\Commands\ProductionErrorAlert`) of the ERROR-and-above lines newly written to `storage/logs/laravel.log`, plus failed jobs.
- The log is emptied every Sunday 03:35 by `~/bin/va-log-rotate.sh`. Each week is kept as `~/log-archive/laravel-YYYYMMDD-HHMM.log.gz` (the worker log beside it). So "the last two weeks" = two archives + the live file.
- `admin_alerts` keeps each post's title only (no body). Telescope keeps about two days.
- A SQL error's log entry runs over several lines and its context JSON (url, console, error_code) is at the END of the message: read whole entries, not first lines.

**Since 2026-12-25 (dashboard commit 27b10c09f, deployed and checked live):**
- Each error is ONE log line (it was two, so every count in a post was doubled).
- The context carries `console`: `artisan <command>` for the app's own commands and workers, or the script's file name for anything else. The hourly post leaves out errors whose origin is not artisan and says how many it left out.
- Not written as errors at all: an `ApiException` below 500 ("Not found." for a deleted record), a mistyped artisan command, a non-numeric id in an address (now a 404).
- Review with the full list and what is still open: va-dashboard2 `docs/ops/ERROR-ALERT-REVIEW-2026-12-25.md`.

**Why:** Shahab asked on 2026-12-25 to read two weeks of those posts. Of 744 lines in 55 kinds, about 30 kinds were one-off scripts run by hand on the server by Claude sessions (wrong column or table names), two of them from that very session.

**How to apply (my own working rule, not the owner's words):**
- A one-off PHP script on production that boots Laravel: wrap the body in `try { ... } catch (Throwable $e) { echo ... }`. An uncaught exception is still written to the production log (no longer posted to Teams).
- Take column names from `information_schema.columns` before writing a query; do not guess them.
- To see what a post was about, group the log entries by message on the server and print only the summary.

Related: [[teams-admin-alerts]], [[one-off-code-and-alert-rules]], [[prod-voice-calls-live]] (the base64 way to run a script on production).
