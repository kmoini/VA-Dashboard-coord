---
name: marketing-site-serves-repo-files
description: "www.voiceaccountant.com is served straight from the repo root; since 2026-12-28 a server-only .htaccess 404s repo internals (root CLAUDE*.md, docs/*.md, scripts/, tests/, package.json...), but any other tracked non-dot file is still public"
metadata:
  node_type: memory
  type: project
  originSessionId: 956c48b9-8c8c-4866-a418-426415a84771
  modified: 2026-12-28T14:56:07.305Z
---

www.voiceaccountant.com is served straight from the repo root (git pull on the server). Until 2026-12-28 root `*.md` (including CLAUDE.md), `docs/*.md`, `scripts/`, `tests/` and `package.json` answered HTTP 200.

Since 2026-12-28 (security plan Phase 0 item 1, VA-Dashboard `docs/security/MARKETING-SITE-PROMPT-2026-12-27.md`) the site's `.htaccess` starts with `RedirectMatch 404` rules: root `CLAUDE|AGENTS|README|HANDOVER*.md`, `docs/*.md`, `scripts/`, `tests/`, `node_modules`, `package(-lock).json`, `composer.*`, `tailwind.config.js`, `input.css`, `.env*` answer 404. Dot paths stay 403 (account-wide home `.htaccess`, which keeps `/.well-known/` open). `/.well-known/security.txt` is in the repo and live.

**Why:** anything committed to the marketing repo is public after the next deploy, and the repo auto-commits and auto-pushes.

**How to apply:**
- The `.htaccess` is server-only and untracked (cPanel PHP handler block): never commit one, the webhook's `git pull` would fail on the untracked file. Edit it on the server with a backup in `~/htaccess-backups/` (outside the web root). A new kind of internal file needs a new rule there.
- Still never write internal notes, credentials or private data into tracked files of the marketing repo: only the listed patterns are hidden. Local notes go in gitignored paths (`outreach/`, `HANDOFF.md`).
- Cloudflare caches `.js`/`.css` at the edge (about 4 h): after hiding such a file at the origin, purge it in the Cloudflare dashboard (zone voiceaccountant.com > Caching > Configuration > Custom Purge > URL; ego Profile 54, "Continue as ... using Google" when the session expired). Done 2026-12-28 for tailwind.config.js, input.css, scripts/css-version.js, tests/seo/video-schema.test.js.
- Owner decision 2026-12-22: the deploy webhook URL and Basic auth in CLAUDE.md are there on purpose and are NOT a security risk (the webhook only runs `git pull`; work is pushed only when finished). Never flag them or propose rotating or blocking; a note in CLAUDE.md says so (9a7f3b0).
- Related: [[autocommit-leaks-secrets]], [[cloudflare-canonical-redirect]], [[claude-usage-check]].
