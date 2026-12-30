---
name: team-mailbox-info
description: "Where @voiceaccountant.com mail goes: MX = Resend Forge (since 2026-12-12); info@ + support@ → ONE cPanel mailbox (info) read in Outlook; c-/f- → AI drafts; other addresses dropped as `ignored`. Team mail from homeleaderrealty.com bounces in Microsoft (Exchange trap)."
metadata:
  node_type: memory
  type: project
  originSessionId: 8a30220f-488f-49ed-a047-a36f1deb41bc
  modified: 2026-12-12T23:52:18.007Z
---

Routing of @voiceaccountant.com mail (verified on prod 2026-12-12):

- **MX since 2026-12-12 ~18:30 UTC = `receive.forge.rmta.net` (priority 0), Resend Forge (KumoMTA)**, plus CNAME `frg` → `send.forge.rmta.net` (DNS only, the Forge Return-Path). Done on Shahab's request; Resend shows all records verified; a test to info@ came in `by receive.forge.rmta.net` and reached the Maildir in 4 s. Before: MX `inbound-smtp.us-east-1.amazonaws.com` (0), Resend's old SES-based inbound. Resend says a domain cannot be switched back from Forge. Sending stays on the old engine while click tracking is on.
- DNS is in Cloudflare, account moinikamyar@gmail.com (ego Profile 54; sign in with "Continue with Google"). The Resend account that owns voiceaccountant.com (domain id 6043de26-…) is NOT Kamyar's own Resend team (that one only has snapdance.app); no ego profile is signed in to it. The prod `RESEND_API_KEY` is full access: `GET/POST https://api.resend.com/domains/{id}[/verify]` from the server reads and re-checks the domain (= the dashboard's "I've added the records").
- Resend webhook → dashboard `InboundEmailService`: client forward addresses (`c-…@`, `f-…@`, named inboxes) → AI draft pipeline ([[email-integration-forwarding]]); addresses in `EMAIL_TEAM_MAILBOXES` → written into a cPanel Maildir; everything else → `inbound_emails` row `ignored` ("No matching active inbox for recipient"), nobody is told.
- Prod `EMAIL_TEAM_MAILBOXES`: `info` → info Maildir, and since 2026-12-08 `support` → ALSO the info Maildir (one Outlook inbox for both). A cPanel `support@` mailbox exists but receives nothing, so looking there shows nothing.
- "No mail arrives" from the team (2026-12-07 → 2026-12-12) was the Exchange trap ([[azure-microsoft-app]]): voiceaccountant.com was an Authoritative accepted domain in the Home Leader Realty Microsoft 365, so mail from homeleaderrealty.com accounts to any @voiceaccountant.com address bounced inside Microsoft ("support wasn't found at voiceaccountant.com"). FIXED 2026-12-12 19:45 UTC (Internal relay); an Office 365 test to support@ arrived at 19:47 UTC. If company mail bounces like that again, check the accepted domain type first.

- The 21 support@ mails that were dropped before 2026-12-08 (Jul 14 → Dec 2; spam/tests plus one beg-bounty security report) were put on 2026-12-12 into the info@ IMAP folder `Support-before-Dec8` (Maildir++ `.Support-before-Dec8`, added to `subscriptions`, file mtime = received_at): 12 as Resend's original raw, 9 rebuilt from `inbound_emails` (Resend no longer had them). Re-running the script skips what is there.
- Support channels: the in-app Support page (`/support`, signed-in users) creates a ticket in `/admin/support` and emails "[Support] New ticket #N" to support@ (tested 2026-12-12, test ticket #17 closed). The website contact form (`contact.html`) since 2026-12-12 (checkpoint-666, deployed, live test ticket #18 closed) posts to `POST /api/website/contact`: a ticket in `/admin/support` (Website badge, source/UTM/referrer), a copy "[Website] #N ..." to info@ (Reply-To the visitor) and a Teams post (type `website_contact`, own cap; `TEAMS_SUPPORT_WEBHOOK_URL` moves it to a separate chat later, owner plans that). Owner rule: the form never opens the visitor's mail app.

Built 2026-11-27 as checkpoint-601 (c6695dd0): `App\Services\Email\TeamMailbox` + `ResendInboundClient::downloadRaw()` + an early branch in `InboundEmailService::process()`. Doc: va-dashboard2 docs/TEAM-MAILBOX-INFO-2026-11-27.md.

**Why:** Outlook needs IMAP; Resend only delivers by webhook, and the MX cannot move away from Resend without breaking client forwarding.

**How to apply:** another team address = cPanel mailbox + append `name=/home/<cpanel-user>/mail/voiceaccountant.com/<box>` to `EMAIL_TEAM_MAILBOXES` (or point it at the info Maildir), then config:clear + queue:restart; no code change. To see dropped mail: `inbound_emails` where status = ignored. To test inbound: `Mail::raw` to info@ from prod (sender noreply@) and watch `inbound_emails`. Outlook: IMAP mail.voiceaccountant.com:993 (mailbox password), SMTP smtp.resend.com:465 user `resend` + API key; the IMAP wizard takes one password, so set up cPanel SMTP first and switch outgoing to Resend afterwards. Resend rejects an empty subject (550), which Outlook shows as "Undeliverable". Maildir write only works while app and mail share the host; on Railway switch to IMAP append ([[s3-write-railway-migration]]).
