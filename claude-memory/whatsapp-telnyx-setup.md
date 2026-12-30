---
name: whatsapp-telnyx-setup
description: "WhatsApp for client questions through Telnyx (2026-12-28): Meta account, number, routing and templates set up; blocked on Meta's account review; WHATSAPP_FROM deliberately not in .env yet; traps (leading variable in the template, Telnyx-only number, separate WhatsApp messaging profile)"
metadata:
  node_type: memory
  type: project
  originSessionId: 457a3da0-6526-496b-a123-f26e96d4e666
  modified: 2026-12-29T02:38:37.437Z
---

State 2026-12-28 (details: va-dashboard2 `docs/ops/local-reports/WHATSAPP-AZURE-PUSH-2026-12-28.md`):
- Meta WhatsApp account made under the business portfolio "City Design Apps" through Telnyx Embedded Signup (owner said yes to Meta's terms; the three optional data-sharing boxes were switched off). Number = the app's Telnyx number (`TELNYX_FROM`, ends 1446), display name VoiceAccountant.
- Blocked: Telnyx could not register the number ("Unverified WABA") while Meta's account review is in progress. The portfolio's business verification (City Design Inc.) was rejected some time before and may need the owner's documents if the review does not clear it.
- `WHATSAPP_FROM` is deliberately NOT in the production `.env` until the number is CONNECTED and a template is approved: with it set, users would see a "Link WhatsApp" that does not work.
- Templates `accountant_question` in en, fr, fa are submitted (pending). Meta refuses a body that starts or ends with the variable, so they read "Hello. {{1}} has a question about your books. Reply to this message to see it."
- Routing: Telnyx has no per-number WhatsApp webhook. The WhatsApp side of a number is linked to a messaging profile of its own (`PATCH /v2/whatsapp/phone_numbers/{number}/profile`, `profile_id`), separate from the number's SMS profile. The profile "VoiceAccountant WhatsApp" points at `/webhooks/whatsapp/telnyx`.
- The code works only with a number that is on Telnyx (its send has no `messaging_profile_id`). Client question texts go from the Twilio shared number (ends 4448); the Telnyx number (ends 1446) sends invitations and alerts. So clients see two numbers.
- Meta's SMS code to a Telnyx number can be read through the Telnyx API (detail_records, then messages/{id}); temporary helper scripts `~/bin/qf-wa-*.php` on the server.
- Logins: the Telnyx portal login sends its code to Kamyar; Meta is signed in in ego Profile 53.

**Why:** the setup spans Meta, Telnyx and the server, and it stops on Meta's review, so the next session must not start over.
**How to apply:** before touching WhatsApp, read the report and continue from "What is left". Never set `WHATSAPP_FROM` before the number is CONNECTED. Related: [[go-live-stripe-telnyx-2026-12]], [[sync2all-direct-telnyx-direction]], [[owner-questions-voice-plan]], [[qa-live-run-owner-decisions]].
