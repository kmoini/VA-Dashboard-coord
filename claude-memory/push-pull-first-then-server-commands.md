---
name: push-pull-first-then-server-commands
description: "When Amin says push - always pull first (a teammate may have pushed), then hand him the server deploy commands"
metadata:
  node_type: memory
  type: feedback
  originSessionId: b880d68a-7188-470a-97d2-8d814deceb74
  modified: 2026-12-04T23:48:39.262Z
---

Amin, 2026-12-04: "From now on, when I say push, always pull first, maybe my colleague pushed something, and afterwards give me the commands to run on the server for the deploy."

**Why:** a teammate (Shahab) pushes to main the same day (checkpoint-662 landed hours before checkpoint-663 on the same files); pushing without integrating first risks a rejected push or an untested combination.

**How to apply:**
- Push only when Amin says so ([[wait-for-user-test-before-deploy]] still holds).
- Before pushing: `git fetch` + merge/rebase origin/main, read what the teammate changed, re-run the affected tests if their change touches the same files.
- After pushing: give the exact server block, e.g. `cd ~/websites/my.voiceaccountant.com && git pull && git log --oneline -1 && npm ci && npm run build && php artisan optimize:clear && php artisan config:cache && php artisan queue:restart`, adding `php artisan migrate --force` only when there is a migration, and the expected `git log` hash. See [[deploy-process]], [[deploy-queue-restart]].

**Reaffirmed 2026-12-16 (Amin, on team access package 0): "commit and push, but always remember to pull first."** That day origin/main moved 164 commits ahead (QA live slices + an i18n move of server-only sentences to lang/*/server.json) and moved twice more during the push, so: commit named paths, `git fetch` + `git rebase --autostash origin/main` (another session's uncommitted files were present), resolve, re-run affected tests + `npm run build` on the new base, fetch again right before `git push`, retry the fetch-rebase-push if rejected. lang/*/ui.json conflicts are usually both sides appending keys at the end: keep both (files are CRLF).


⚠️ 2026-12-21: deploy block without migrate broke /client/records (500, transaction_notes.withdrawn_at missing): MY commit had no migration but the teammate commits pulled with it did. Rule: before giving the server block, run `git diff --name-only <server HEAD>..origin/main -- database/migrations` (server HEAD = last deployed hash) and add `php artisan migrate --force` whenever ANY pulled commit adds a migration. When unsure, always include migrate (it is a no-op when nothing is pending).
