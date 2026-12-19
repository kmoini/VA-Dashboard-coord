---
name: project-ga4-setup-state
description: "GA4 for voiceaccountant.com (G-W49DXLB392) state as of 2026-12-11, what is done and what still needs a human or a later pass"
metadata:
  node_type: memory
  type: project
  originSessionId: 9d4a9c49-094d-48bf-874c-6d6541986b4d
  modified: 2026-12-12T03:00:39.571Z
---

GA4 property "VoiceAccountant Website", measurement ID G-W49DXLB392 (public id). Tag is loaded by `assets/clarity.js` on the marketing site (consent rules: EU banner, GPC respected). Key events fire via `window.vaTrack`: sign_up_click, login_click, partner_request_click, investor_request_click, generate_lead, deck_slide_view.

Done 2026-12-11 in GA admin: event data retention 14 months, internal-traffic rule "Kamyar office and home" (IP 99.240.66.49/32, a home IP that may change), Search Console domain property linked to the web stream. Realtime confirmed page_view, sign_up_click, partner_request_click, deck_slide_view.

**Still open:** (1) Mark sign_up_click, generate_lead, partner_request_click, investor_request_click as key events: GA only lists a custom event after it has processed it (up to about 24h), then star it in Admin, Events, Recent events. (2) The "Internal Traffic" data filter is still in Testing, activate it only after step 1, because an active filter drops Kamyar's own test hits before the events appear. (3) The dashboard app (my.voiceaccountant.com) GA tag was pushed to VA-Dashboard main as b063b33c (guest pages only) on 2026-12-11 and Amin and Shahab were asked via inbox to deploy it; confirm it is live (GA Realtime from my.voiceaccountant.com/register) before calling it done.

(4) Search Console is linked (2026-12-11); the Search Console collection (Organic Search Queries/Google organic traffic reports) is hidden in GA4 Reports > Library until published: Kamyar asked to publish it on 2026-12-12, same pass as steps 1-2.

**Why:** the same `_ga` cookie spans voiceaccountant.com and my.voiceaccountant.com, so no cross-domain linker is needed, but the app must carry the same tag.
**How to apply:** check these before telling the user GA is "fully done".
