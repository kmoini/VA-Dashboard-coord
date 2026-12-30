---
name: azure-microsoft-app
description: "Sign in with Microsoft / firm mailbox: Azure app VoiceAccountant (…2069) in the Home Leader Realty tenant, secret expiry, and the Exchange accepted-domain trap."
metadata:
  node_type: memory
  type: project
  originSessionId: 42381dd7-7977-4afd-91c1-39576d50875b
  modified: 2026-12-12T19:48:52.043Z
---

- The dashboard's Microsoft app is "VoiceAccountant", client ID ending 2069, in the Home Leader Realty tenant (sign in as Shahab.A@HomeLeaderRealty.com, ego Profile 53). Multitenant + personal accounts, 9 delegated Graph permissions, no admin consent. Publisher domain voiceaccountant.com; publisher verification (MPN ID) is the owner's.
- **Client secret expires 2028-12-06.** When it expires, Microsoft sign-in stops and Microsoft mailboxes fall back to the system sender. Values only in the server `.env` (`MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_MAIL_TENANT=common`).
- The OLDER app "Voice Accountant" (client ID ending dec4, March 2026) belongs to the MOBILE app (va-mobile config/auth.ts). Never change it from dashboard work.
- Trap: verifying a domain in this tenant makes Exchange Online list it as an AUTHORITATIVE accepted domain, so tenant users' mail to that domain bounces unless it is set to Internal relay. voiceaccountant.com (MX host inbound-smtp.us-east-1.amazonaws.com = Resend Inbound, see [[team-mailbox-info]]) was verified 2026-12-07. The auto-mode check refused Claude changing it to Internal relay; the owner must do it in the Exchange admin center (Accepted domains). **Confirmed 2026-12-12 as the reason the team's mail to info@/support@/client forwarding addresses "never arrives"** (still Authoritative at admin.cloud.microsoft/exchange#/accepteddomains, ego Profile 53 signs in as Shahab.A@ without a password). Owner's yes to switch it to Internal relay was asked 2026-12-12. Second try the same day (after Shahab sent an NDR screenshot "support wasn't found at voiceaccountant.com"): in EAC the domain panel opens by clicking the name, "Internal relay" is chosen by clicking its label text (the radio input is covered), checkboxes stay as they are (subdomains off, allow sending on); auto mode blocked the Save click. It needs Shahab's explicit «بله» in words first. **RESOLVED 2026-12-12 ~19:45 UTC on Shahab's "yes": voiceaccountant.com is now InternalRelay**; an Outlook test from Shahab.A@ to support@ arrived in the info@ Maildir at 19:47 UTC. If the domain is ever re-added or verified again in another tenant, the same trap returns.
