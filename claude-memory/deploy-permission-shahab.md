---
name: deploy-permission-shahab
description: "Shahab (2026-11-30) gave standing permission to deploy the dashboard to production and run migrations there; do it with the change, report after."
metadata:
  node_type: memory
  type: feedback
  originSessionId: b0306f87-ba9d-4928-be92-a087c4f4f8e5
  modified: 2026-11-30T23:04:16.799Z
---

2026-11-30, Shahab: "برای دپلوی اجازه داری و مایگریت هم همینطور" (you may deploy, and migrate too). Said after a deploy was blocked by the Claude Code permission check while he was waiting on an urgent fix.

**Why:** he is close to decision burnout and wants urgent fixes live without being asked again; a deploy without its migration leaves prod half-broken, so the two go together.

**How to apply:** for Shahab's own requests on the dashboard, once tests + build pass: commit as the next checkpoint, push, fire the production webhook, verify over SSH (server HEAD, fresh `public/build/manifest.json`), run `php artisan migrate --force` if the change has a migration, then report in one line. This replaces [[wait-for-user-test-before-deploy]] for Shahab's requests; that rule still holds when Amin asked for the change. The webhook's HTML reply is not a failure ([[deploy-process]]). The harness permission check may still block the webhook; then say so, do not route around it.
