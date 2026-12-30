---
name: sync2all-direct-telnyx-direction
description: "Owner 2026-12-25 (Teams): the sync2all engine is unreliable; the dashboard should talk to Telnyx or Twilio directly; do not build more on sync2all"
metadata:
  node_type: memory
  type: project
  originSessionId: 457a3da0-6526-496b-a123-f26e96d4e666
  modified: 2026-12-25T14:42:22.432Z
---

On 2026-12-25 04:40 UTC the owner wrote in the team Teams chat that the sync2all connection has problems, that he does not recommend using it, and that the system should connect directly to Telnyx or Twilio ("the middleman only adds work").
Context: sync2all is a separate company app hosted on Render that does bulk SMS/voicemail campaigns, campaign number purchase and STOP sync for Growth, on the same Telnyx account. On 2026-12-24 its smsCapableCountries call timed out at 30 s (it sleeps when idle); countryBuyableTypes answered in about 12 s.

**Why:** it is a product direction, not yet a built change.
**How to apply:** do not add features on sync2all; propose direct Telnyx/Twilio for campaign numbers and STOP sync. Do not buy a campaign number through sync2all for QA (T119-03) unless the owner says so again. Related: [[go-live-stripe-telnyx-2026-12]], [[qa-live-run-owner-decisions]].
