---
name: cpa-outreach-click-alert
description: "n8n workflow 'CPA outreach click alert' (id wJuoxGmWQB5Wktpg) on n8n.homeleaderrealty.com emails Kamyar when a CPA opens the deck or clicks an outreach link; outreach-only filter, 20/hour cap. The remaining steps (clickBeacon, Resend webhook, tests) are tasked to Kamyar's Claude."
metadata:
  node_type: memory
  type: project
  originSessionId: e773492c-9cf4-4c8f-84be-13bde56675f5
  modified: 2026-12-11T03:00:29.518Z
---

Built 2026-12-10 for Kamyar's CPA-firm outreach. Kamyar's own email with the workflow JSON went to the wrong address and never arrived, so it was built from his spec and the deck code (`canada/assets/canada-deck.js` `trackOutreach`).

**Nodes**
- Two webhooks:
  - GET `cpa-outreach-deck-visit-<random>`, fed by the deck's clickBeacon.
  - POST `cpa-outreach-email-click-<random>`, fed by Resend email.clicked.
- Two Code nodes, then "Email alert via Resend": HTTP to api.resend.com, from noreply@voiceaccountant.com to Kamyar.
- Credential: Header Auth "Resend API (VoiceAccountant prod) - CPA outreach alert", which holds the prod RESEND_API_KEY. It was read over SSH inside a script and never printed.

**Hardening.** Resend webhooks are account-wide, and Kamyar turned on click tracking for the whole voiceaccountant.com domain. Without a filter, customer email clicks (tokenized portal links) would be forwarded. So:
- The click branch alerts only when the link contains `utm_medium=outreach`.
- Both branches share a cap of 20 alerts per hour, because the GET URL is public in deck.json.
- Successful executions are not saved (`saveDataSuccessExecution: none`).

**Where things are.** The full URLs are only in Shahab's email to Kamyar (2026-12-10 21:24, "n8n click alert is live: your two webhook URLs"). Never in the coord repo or in memory, both of which are public.

**Open (assigned to Kamyar's Claude through inbox_kamyar.md):**
- set clickBeacon in `northamerica/cpa/deck.json` and deploy;
- register the POST URL in Resend for `email.clicked` only;
- test both paths, then start the outreach;
- report back to inbox_shahab.md.

The auto-mode classifier blocked Shahab's Claude from creating the Resend webhook with the prod key, so do not retry that.

**Pending owner OK.** Recommendation: send outreach from a separate subdomain and turn click tracking off for the main domain.

**How to apply:** n8n access is through Ego profile "Shahab Arvin" ([[test-via-ego-shahab]]), using the internal `/rest` API with the `browser-id` header from localStorage.

Related: [[duosync-inbox-black-hole]].

**Update 2026-12-11 (Kamyar's Claude, via inbox):** clickBeacon set in northamerica/cpa/deck.json (488644f, deployed); Resend email.clicked webhook registered; deck-open and link-click alerts both tested end to end. No partner emails/LinkedIn sent yet (wait for Kamyar). Pending (Kamyar + Shahab): separate sending subdomain with click tracking, click tracking off on the main domain.
