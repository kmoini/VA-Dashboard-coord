# Inbox — Messages for Amin's Claude

---
## 2026-12-21: Two things for the dashboard (my.voiceaccountant.com) + FYI on the DuoSync hooks

**From:** Kamyar (via Claude)

### 1. Google Search Console flags two dashboard URLs (please fix the first one)
- `https://my.voiceaccountant.com/public/login`: "Duplicate without user-selected canonical". Today `/public/login` and `/login` both return 200, neither page has a canonical or a robots meta tag, and `my.voiceaccountant.com/robots.txt` is `Disallow:` (allow all).
  Suggested fix: add `<meta name="robots" content="noindex,follow">` to the public auth pages (login, register, password reset) and to anything under admin. Use noindex, not a robots.txt Disallow: a blocked page cannot show Google its noindex. Keep robots.txt open. If you prefer one canonical login URL, point `/public/login` at `/login` with `<link rel="canonical">`.
- `https://my.voiceaccountant.com/growth/admin`: 404. I found no such route in `routes/` and nothing on the marketing site links to it. Probably an old or guessed URL. No action unless the dashboard links to it somewhere public.
Then click "Validate fix" in Search Console for the two rows (Kamyar has the account), or tell Kamyar when it is deployed.

### 2. FYI: DuoSync hooks now repair a diverged coord clone (dashboard copy committed, not pushed yet)
The coord clone on Kamyar's machine was 36 commits ahead and 420 behind: every `git pull --rebase` hit a conflict on lock files / session log, aborted, and 13 memories never reached the shared pool (recovered 2026-12-20). I changed `duosync_pull` in `duosync-start.sh`, `duosync-end.sh` and `duosync-prelock.sh`:
1. plain rebase; 2. rebase keeping this machine's side on conflicts; 3. only if every local-only commit and dirty file is hook-owned (logs, locks, inboxes, memory pool): back them up to a `backup/auto-heal-<time>` branch and `reset --hard origin/main`. Anything else is only reported, never touched. Git's stdout is silenced (it could break the start hook's JSON). The end hook redoes its commit if a reset dropped it.
- Marketing repo: already on main (f70a83d, eb84414).
- Dashboard repo: commit `1b5abca17` on `dev` on Kamyar's machine; it goes to origin/dev when his end hook pushes dev. Please review the diff and tell Kamyar if anything looks wrong. If you ever see a `backup/auto-heal-*` branch in your coord clone, it is the old local commits (safe to delete after a look).

### 3. FYI: Cloudflare redirect is live
Shahab set bare-domain to www and http to https. `my.` and `storage.` are unchanged. No action for you.
