---
name: intuit-production-keys-va
description: "VoiceAccountant's Intuit app got production keys 2026-11-14 (questionnaire Approved) and prod now RUNS on them (sandbox off); support desk + /quickbooks/disconnected live (checkpoint-493, migrated)"
metadata:
  node_type: memory
  type: project
  originSessionId: 3c704b30-2610-4858-85d2-38d997aade01
  modified: 2026-11-18T18:52:31.508Z
---

**Intuit app (Kamyar's Intuit account, Workspace "dashboard" ID 9341457268640588):**
- VA's app was named "Dashboard"; renamed **VoiceAccountant** 2026-11-14 (App ID 8e1591a0-…). The **SameBooks** app (created 2026-11-09) is in the same Workspace, still in development. See [[samebooks-integration]].
- App assessment questionnaire submitted by the user and **Approved** 2026-11-14 → production Client ID/Secret available under Keys & credentials → Production. Never put them in the repo or the chat.
- Production redirect URIs: Intuit's OAuth playground default + `https://my.voiceaccountant.com/quickbooks/callback`. (A SameBooks callback added 2026-11-17 was removed 2026-11-18; SameBooks has its own app, see [[samebooks-integration]].)
- ego-browser: developer.intuit.com/app/developer/dashboard redirects to the homepage; go via My Hub → App dashboard, or open `appdetail/...?appId=djQuMTo6OGQzYmJlYTI3Yg:<app id>&id=9341457268640588` directly. The questionnaire lives on help.developer.intuit.com (Salesforce, shadow DOM); a scrolled page hides its tab list under the sticky header.
- App URLs: Launch `https://my.voiceaccountant.com`, Disconnect `https://my.voiceaccountant.com/quickbooks/disconnected`, Connect/Reconnect `/integration`. Categories: Invoicing & payments, Expenses, Data & documents, Tax & compliance.
- Answers worth knowing if Intuit asks: intuit_tid **not** captured (No), OAuth discovery document **not** used (No), anticipated customers 200, CDC polled every 15 min, in-app support = Yes (the /support page). Capturing intuit_tid is a cheap improvement that would flip that answer.

**Dashboard (checkpoint-493, efe73512, deployed 2026-11-14):** /support (customer tickets), /admin/support (platform_admin desk), table support_ticket_replies, public /quickbooks/disconnected, SUPPORT_EMAIL default support@voiceaccountant.com. Doc: va-dashboard2/docs/SUPPORT-TICKETS-AND-QUICKBOOKS-DISCONNECT-2026-11-14.md.

**Why:** the user wants VA on production QuickBooks; the support page and disconnect page back answers given to Intuit.

**How to apply:**
- DONE 2026-11-14 over SSH (`~/.ssh/claude/connect.ps1`, app at ~/websites/my.voiceaccountant.com, config/routes NOT cached there): migrate (support_ticket_replies), prod `.env` switched to the production Client ID/Secret + `QUICKBOOKS_SANDBOX=false`, queue:restart. Pre-switch `.env` backed up to ~/env-backups/my.voiceaccountant.com.env.before-qbo-production-20261114 (outside the repo). Intuit accepted the keys (bogus code → invalid_grant, not invalid_client).
- 2026-11-15 (checkpoint-494/495): sandbox AND production run side by side. `quickbooks_connections.environment` (NULL = install default) drives keys + host per connection; `accountant_accounts.quickbooks_environment` decides where a workspace's NEXT Connect goes; platform admins set it on /admin/quickbooks-mode. Prod `.env` holds `QUICKBOOKS_SANDBOX_CLIENT_ID/SECRET` (= the same app's development keys, identical to the pre-switch keys). The 4 old sandbox connections were backfilled `sandbox` and work again; their workspaces (Amin Test2/Test Australia/Test GB personal workspaces, Mahdi Yousefi's Firm) are set to sandbox. Connection #2 (Mahdi) genuinely needs reconnect since 2026-10-20.
- Verified live 2026-11-15 as platform_admin (Google login shahab.arvin.sadr@gmail.com): prod Connect → production client_id, Intuit consent "VoiceAccountant"; sandbox Connect → development client_id, full connect/disconnect round trip OK.
- Intuit app logo uploaded 2026-11-15: 100×100 PNG resized from the marketing repo `assets/Logo.png` (1024×1024).
- Pre-existing, not fixed: the notification bell polls often enough to race a redirect for the session and drop its flash (seen on /support store → show).
- Pre-existing, unrelated: `quickbooks:snapshot-accounts` fails daily at 04:20 (seen 2026-11-14 and -15).
- The user said the deploy needs no test sign-off from Amin for this change (2026-11-14); don't generalise that beyond it ([[wait-for-user-test-before-deploy]] still stands elsewhere).
