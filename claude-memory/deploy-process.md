---
name: deploy-process
description: Production deploy via n8n webhook runs git pull + npm build (observed 2026-07-13) — migrations AND Laravel cache clears are NOT automatic; new routes 405 until optimize:clear.
metadata: 
  node_type: memory
  type: project
  originSessionId: 8f1fb65a-2016-4baf-8cf0-2fd6e4578a77
  modified: 2026-12-26T15:27:20.085Z
---

**⚠️ Before firing the production webhook (lesson 2026-12-26):** main carries teammates' commits too. Run `git log <prod HEAD>..origin/main` and read any handover / "deploy steps" doc in those commits for BEFORE-deploy steps. That day a teammate's handover said to set `BILLING_LEGACY_TIER_ONLY_EXEMPT=false` in prod `.env` BEFORE deploying; I deployed first, so the new legacy-tier lockout was live for ~8 minutes (one grandfathered firm) until the flag was set.

The deploy (the `/deploy` skill / n8n webhook on n8n.homeleaderrealty.com) runs **`git pull` + (as observed on the 2026-07-13 checkpoint-139 production deploy) `npm run build`** on the server. It does **NOT** run `php artisan migrate` and does **NOT clear any Laravel cache**.

**⚠️ Route-cache 405 gotcha (bit us 2026-07-13, checkpoint-139):** prod keeps a cached route table (`route:cache`/`optimize`), and the webhook never clears it — so **any deploy that adds/renames routes is not live until `php artisan optimize:clear` (then optionally `optimize`) runs on the server**. Symptom: the new endpoint errors in the UI; confirmed without SSH by unauthenticated curl probes — a NEW `POST` route answers **405** (URI falls through to an old cached pattern) while a pre-existing `POST` route answers **419** (CSRF). Use that 405-vs-419 probe to tell "stale route cache" from a real bug. Also remind `queue:restart` — long-running workers keep pre-deploy code in memory (new Job classes / changed services misbehave until restarted).

**Branch-aware + team-shared (2026-06-30):** `/deploy` reads the dashboard branch (`git -C ../va-dashboard2 branch --show-current`, falls back to the current repo's branch) and picks the target: `dev` → **pr staging** (`pr.voiceaccountant.com`, webhook `…/9b2e4f71…`), anything else (e.g. `main`) → **production** (`my.voiceaccountant.com`, webhook `…/f4c8d7a9…`). Announces the target in one line before firing. Both webhooks are git-pull-only. The command file `.claude/commands/deploy.md` is now **git-tracked** (committed `b8b59d1` on `dev`) via a `.gitignore` exception (`!/.claude/commands/deploy.md`, while other `.claude/commands/*` stay ignored) so the team gets it by pull. Team flow: **Kamyar works on `dev`** → pulls it now, `/deploy` → pr. **Amin works on `main`** → gets it when he merges `dev`→`main`, `/deploy` → production. Run `/deploy` from inside the dashboard repo so branch detection is correct. ⚠️ Repo is PRIVATE so the n8n Basic-Auth creds in the file are team-only, but still worth moving to a gitignored secrets file / rotating. If a teammate's `git pull` complains that untracked `.claude/commands/deploy.md` would be overwritten, they delete their local copy then pull. See [[pr-staging-box]].

**Webhook answers with n8n HTML (seen 2026-11-30, cp-612):** the production webhook replied HTTP 200 with the n8n editor HTML page instead of the `[{code,stdout}]` JSON, yet it DID pull and `npm run build` (server HEAD = new commit, fresh `public/build/manifest.json`). Don't report that as a failed deploy; verify over SSH (`connect.ps1 "cd ~/websites/my.voiceaccountant.com && git log --oneline -1"`), then run `php artisan migrate --force` there if the change has a migration.

**Config IS cached on prod now (seen 2026-12-07):** at the 03:03 UTC deploy, `bootstrap/cache/config.php` was written 3 s after `public/build/manifest.json`, so the deploy now runs `config:cache` after the build (no route cache). The seven 2026-12-06 migrations had also already run (batches 167, 168) before anyone asked. So: after a `config:clear` on prod, run `config:cache` again to leave it as the deploy does; check `migrate:status --pending` before assuming migrations are owed.

**Server layout gotchas (found 2026-12-07):**
- The document root of my.voiceaccountant.com is the PROJECT folder; a root `.htaccess` rewrites everything to `public/`. So an `<If "%{REQUEST_URI} …">` in `public/.htaccess` sees `/public/build/…` and must match `^/(public/)?…` (fixed in e65143b7 for the asset cache headers).
- A Laravel route with the same name as a folder in `public/` is shadowed by Apache: `/storage` (the `storage:link` symlink) gave 301 → 403. Never name a page route after a `public/` subfolder (the page moved to `/file-storage`).
- Run long deploy steps under `nohup … > ~/log &` and poll the log: the SSH session dropped in the middle of `migrate` once (each migration is a transaction on Postgres, so nothing was half-applied, but the later steps never ran).
- `vite:prune-build --days=7` runs weekly (Sun 03:23); old build files had grown to 1.3 GB.

**Why it matters:** Any change that includes a **DB migration** or **frontend (JSX/Vite) changes** is only half-deployed by the webhook. Code lands, but the schema/role data and compiled assets are stale.

**How to apply:** When a change includes migrations or frontend edits, after the webhook deploy tell Amin it needs `php artisan migrate --force && npm run build` on the server. Amin currently runs these **manually via SSH** (confirmed 2026-06-04, after the RBAC deploy where new signups would have broken because the `super_admin` role didn't exist on prod until the migration ran). Consider proposing the webhook be extended to run these (Kamyar owns n8n). Related: [[checkpoint-rule]].

**Lockfile gotcha (2026-06-09):** the webhook does `git pull --rebase`, so a **dirty prod working tree blocks the deploy** (`code 128: cannot pull with rebase: unstaged changes`). The usual culprit is `npm install` rewriting `package-lock.json` on prod. Rule: on prod use **`npm ci`** (not `npm install`) so the lock isn't touched — but `npm ci` requires `package.json` and `package-lock.json` to be **in sync in the repo**. If `npm ci` fails with "X missing from lock file" (happened with `react-is@19.2.7`), fix it in the repo: run `npm install` locally, confirm `npm ci --dry-run` says "up to date" + `npm run build` passes, commit the synced `package-lock.json`, push, deploy — then prod `npm ci && npm run build` works cleanly. If the tree is already dirty on prod: `git status` first, then `git checkout -- <file>` (generated files) or `git stash` (intentional changes) before re-firing the webhook.
