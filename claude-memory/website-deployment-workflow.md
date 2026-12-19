---
name: website-deployment-workflow
description: Marketing website commit/push/deploy workflow and n8n webhook deployment
metadata:
  node_type: memory
  type: feedback
  originSessionId: b0dc3d2e-0449-4659-85ce-aeaafc64ddd6
  modified: 2026-10-03T19:00:26.173Z
---

**When user says "commit and push":** Automatically execute both. Don't wait for separate approval — treat as one atomic action.

**If n8n webhook deployment fails:** Don't just report the error. Immediately tell the user: "Ask Shahab to pull the server" — the manual git pull is the fallback.

**Deployment process:**
1. Make change to website code
2. Commit + push to GitHub automatically (when user says commit/push or when making changes on their request)
3. Trigger n8n webhook: POST to `https://n8n.homeleaderrealty.com/webhook/2e4f71c8a5d03f6a1e9c4b7d8f25a` with Basic auth (user kamyar, password is in this repo's CLAUDE.md Deployment workflow section, not copied here) and body `{"update": true}`
4. Webhook runs `git pull` on the server
5. If webhook fails, tell user to ask Shahab for manual pull

**This applies to:** The VA-Website (marketing site at voiceaccountant.com) project in this workspace.
