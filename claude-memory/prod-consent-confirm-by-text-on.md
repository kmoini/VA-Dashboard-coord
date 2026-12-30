---
name: prod-consent-confirm-by-text-on
description: "Owner decision 2026-12-18: production VOICE_CONSENT_CONFIRM_BY_TEXT=true; a text/call consent a firm records waits for the contact's YES to a confirmation text. Never turn it off without the owner."
metadata:
  node_type: memory
  type: project
  originSessionId: 8ed60ad4-bd3b-46f0-bff0-c2478be4535d
  modified: 2026-12-18T16:25:50.439Z
---

Owner decision 2026-12-18 (his words: «رضایت رو روی سرور روشن کن», then «با پیامک بگیره»): production `.env` has
`VOICE_CONSENT_CONFIRM_BY_TEXT=true` since 11:21 Toronto (it was false since at least 2026-12-08; the reason was never
found). Applied with config:cache + queue:restart; `.env` backup
`~/env-backups/my.voiceaccountant.com.env.20261218-162136.before-confirm-by-text`; recorded in dashboard
docs/HANDOVER.md and the feature catalog (commit cd4ee5447).

- Effect: a text or call consent a firm records (client consent page, mobile contact consent) stays pending until the
  contact replies YES. The confirmation text goes out at once inside 08:00-21:00 where the phone is, otherwise on the
  15-minute consent:send-confirmations run. Email consent is still in force at once.
- Not retroactive: consents already in force stay in force (the flag is read only when a consent is recorded;
  sendConfirmations is not gated by it). No consent was pending when it was switched, so nobody got a text from it.
- Production now does what the consent pages (Consent.jsx, ConsentD.jsx, ConsentObtainedFields.jsx) tell firms and
  what the 2026-12-08 decision (item 3, compliance review G3) asked for.

**Why:** compliance: texts and calls only after the contact confirms by text; the UI already promised it.
**How to apply:** treat it as settled; never set it to false on production without the owner's own words. A consent
test on production now sends a real text to the number used, so only use numbers the owner gave for it.
Related: [[prod-qa-client-a-owner-phone]], [[prod-voice-calls-live]], [[relayed-approval-needs-user-words]].
