---
name: security-claims-to-customers
description: "Verified 2026-12-17: which security claims VoiceAccountant may make to customers, which are false (HIPAA, certified, end-to-end, 'nothing stays at Google', 'only Gemini'), and which are not built yet"
metadata:
  node_type: memory
  type: project
  originSessionId: cd476639-e975-4544-b5e5-1908cc798d7e
  modified: 2026-12-18T00:06:07.901Z
---

Checked on 2026-12-17 against dashboard code (origin/main 314ee0c2a), production settings and Google's Gemini API terms, when Shahab asked for a list of security claims for customers.

True on 2026-12-17 (may be said): HTTPS only with HSTS; web app database hosted in Toronto, Canada; mobile app files in AWS Montreal; documents in private encrypted cloud storage (Cloudflare R2); connection tokens, 2FA secrets and saved bank account numbers encrypted in the DB; hashed passwords and sign-in lockout; optional authenticator 2FA; firm/client separation audited in December 2026 and guarded by route tests; audit trail that cannot be edited in the app; AI makes drafts that a person approves; Gemini on the paid tier (no training, `store:false` sent); our own AI call logs purged after 30 days; cards held by Stripe; nightly DB backup with an off-server copy kept 30 days, restore tested; support "View as" sessions are 2 hours, logged, owner emailed; per-client export.

Never say: HIPAA (not a health product, and the Gemini Developer API is not under Google's BAA, only Vertex AI is); GDPR, SOC 2 or ISO "certified/compliant"; "end-to-end encrypted"; "data never leaves Canada"; "nothing stays at Google" (Google keeps abuse-monitoring logs up to 55 days even on the paid tier, `store:false` does not change that); "only Gemini gets data" (Stripe, Twilio/Telnyx, Resend, Vapi/Deepgram/ElevenLabs, Cloudflare and connected services also handle data).

Not built on 2026-12-17 (claim only with a date): 2FA required for staff, idle sign-out, full erasure of closed accounts, tax/business numbers encrypted, database encryption at rest, DPA plus a full list of service providers.

Also verified 2026-12-17 and used on the page: TLS 1.0/1.1 refused on my.voiceaccountant.com and the n8n mobile backend (1.2/1.3 only); dashboard field encryption is AES-256-CBC; sign-in locks 15 minutes after 10 failed attempts; provider certifications: Akamai Connected Cloud ISO 27001/27017/27018 (its compute SOC 2 is Type 1), Cloudflare and AWS ISO 27001 + SOC 2 Type II, Stripe PCI DSS Level 1. Say "certified infrastructure", never that VoiceAccountant itself is certified. SOC 2 Type I for us: about 3 to 6 months and US$15k to 40k in year one (owner's money decision, not started).

Shahab (2026-12-17) wants confident copy: precise technical terms, no "not yet" or "we follow the principles" lines, and no public HIPAA or SOC 2 FAQ entries (answer those only when asked).

Public page since 2026-12-17: https://www.voiceaccountant.com/security.html (marketing repo `security.html`, built by a generator script from partners.html, latest commit 3817ded; `/security` redirects there). Its roadmap dates (Jan, Mar, Jun 2027) are public commitments: when an item ships or slips, update the page, `llms.txt` and its "Last reviewed" date.

The roadmap to independent verification (current state, phases, claim ladder, owner decisions with costs) is va-dashboard2 `docs/SECURITY-ASSURANCE-PLAN-2026-12.md` (2026-12-17). Read it before any security work or new security claim.

**Why:** accounting firms check security claims (questionnaires, contracts), and a false one is the first thing used against us after an incident.
**How to apply:** before moving an item from "not built" to "true", re-check it in code and on production. Related: [[privacy-between-parties-standard]], [[gemini-billing-account]], [[prod-backups]].
