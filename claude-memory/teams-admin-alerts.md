---
name: teams-admin-alerts
description: "Platform-admin alerts also post to the team's Teams group chat via Power Automate flow 'VoiceAccountant admin alerts' (owner Shahab.A@HomeLeaderRealty.com); URL in prod .env; code DEPLOYED 2026-11-26"
metadata:
  node_type: memory
  type: project
  originSessionId: 15c7f5cc-5f6e-4e17-ba28-571b2c99ba9c
  modified: 2026-12-13T02:38:28.522Z
---

Built 2026-11-25 (commits c1b66274 + 5f159d49; DEPLOYED to prod 2026-11-26). `App\Services\TeamsAlert` posts an Adaptive Card for:
- the price/shutdown watch;
- OCR health;
- Gemini key/billing alerts.

The bell and email are unchanged. Doc: `docs/teams-admin-alerts.md`.

Connected 2026-11-25:
- **Flow:** Power Automate flow "VoiceAccountant admin alerts", made from the template "Send webhook alerts to a chat".
- **Owner:** Shahab Arvin `Shahab.A@HomeLeaderRealty.com`, in ego profile "Shahab" (Profile 53). Build it in Power Automate, not Teams web: the owner asked for that.
- **Chat:** set by conversation ID `19:29fbf9b922894b97a3d06fcc3ae6c496@thread.v2`.
- **URL (secret):**
  - in prod `.env` as `TEAMS_ADMIN_WEBHOOK_URL` (single-quoted; backup at `~/env-backups/...before-teams-*`);
  - local copy at `~/.ssh/claude/teams-webhook.txt`, outside any repo.
- **Test:** a test card from prod returned 202 and the run succeeded.
- **Gotcha:** in that profile, `join@HomeLeaderRealty.com` is not in the chat and `Ben@` has no Teams license. Use Shahab.A.

**OPEN:** posting starts only after the code is deployed (`config:clear` + `queue:restart`). See [[ai-credits-pricing]], [[gemini-model-policy]].

**2026-11-27 false bill-mismatch alert:** the first "Google's Gemini bill for 2026-11-11 does not match" alert was false: the BigQuery export was still backfilling and had only part of that day. Fix `bf701e2d` on main (a day is compared only once the newest export_time is two days past it; notice amounts to six decimals), pushed, NOT deployed: prod was at checkpoint-592 and main also carries the team's 593-598. After it is deployed, clear `ai_billing_days.alerted_at` for 2026-11-11 so that day is checked again. Separate real finding: on complete days Google is 1 to 3% above our ledger.
**Update, same day:** fix DEPLOYED to prod (main `ff60184d`, with the team's checkpoints 593-598; ran `npm install` for the new `intl-messageformat` dependency, build, migrate, optimize:clear, queue:restart; `alerted_at` for 2026-11-11 cleared). Re-run confirmed the alert was false: once the export passed that day Google showed $0.012721 vs our $0.012141. Open, not investigated: over 2026-11-09..21 Google billed $0.978 vs $0.883 recorded (about 10% more), mostly 2026-11-15 (+$0.061) and 2026-11-16 (+$0.029). Deploy gotcha: when package.json changed, the webhook's build fails silently (HTTP 200, empty body) until `npm install` is run on the server; restore package-lock.json afterwards.

**2026-12-12, deletion:** posts made by the Workflows flow (Flow bot / adaptive cards) cannot be deleted by anyone in Teams: not chat members, not team owners, not the flow's author (Microsoft treats them as app content; Graph delete answers AclCheckFailed). Owner asked to be able to delete them (and to lose the "used a Workflow template" footer), and said yes to our own bot the same day. BUILT + DEPLOYED as checkpoint-668 (docs/TEAMS-BOT-2026-12-12.md): Teams-managed bot "VoiceAccountant" in Developer Portal (account Shahab.A, ego Profile 65), endpoint /webhooks/teams/bot, Teams app uploaded to the org catalog in Teams admin center; prod .env TEAMS_BOT_APP_ID / TEAMS_BOT_APP_PASSWORD / TEAMS_BOT_TENANT_ID (= the Home Leader tenant id; REQUIRED, the bot is single-tenant: a botframework.com token got 401) / TEAMS_BOT_ADMIN_CONVERSATION_ID set. Client secret also at ~/.ssh/claude/teams-bot-secret.txt, EXPIRES 2028-12-12. Workflows stays as the fallback. Shahab added the app to the "VoiceAccountant.com" chat himself (a new org app took a while to appear in Teams search; the Graph Explorer consent route was blocked by the auto-mode classifier). Install event captured: service URL is tenant-specific (smba.trafficmanager.net/amer/{tenant}/). VERIFIED 2026-12-13 01:50 UTC: bot post + delete OK; website contact test #22 went through the bot (alert #20, activity id stored). Owner then asked for delete from the chat with a confirmation popup: checkpoint-669 adds "Delete this post" on every bot card (task/fetch dialog → Delete/Cancel → task/submit deletes; same chat + tenant only; who deleted is logged). Teams app 1.0.1 (org catalog) is no longer notification-only so it gets those invokes. To change the app: Developer Portal (Profile 65) → bump version → download package → admin center app page → Upload file (the page shows the new version only after a reload). Owner "make it so it never breaks" (2026-12-12): Workflows stays the automatic fallback; checkpoint-670 adds `teams:bot-check` daily 06:20 (fresh token; failure → teams_bot_failing to OPS_ALERT_EMAIL + bell + Teams via webhook) and key-expiry reminders from 60 days before TEAMS_BOT_SECRET_EXPIRES_AT=2028-12-12 (weekly, daily in the last week). Renewal steps in docs/TEAMS-BOT-2026-12-12.md (2 minutes; Claude can do it in ego Profile 65).
