---
name: prod-qa-client-a-owner-phone
description: "Since 2026-12-18 the owner's REAL mobile has text + call consent IN FORCE on production QA Client A (client 101, QA Firm A; rows 13/14, confirmed by his YES 12:00 Toronto): owner questions can text and call it; withdraw when he says his calls are done."
metadata:
  node_type: memory
  type: project
  originSessionId: 8ed60ad4-bd3b-46f0-bff0-c2478be4535d
  modified: 2026-12-20T03:17:11.986Z
---

2026-12-18, at the owner's request (his own call test session; he makes the calls, I place none): consent on
PRODUCTION for QA Client A (client 101, QA Firm A, qa-a-admin session in ego Profile 57): Phone calls + Text messages,
"Said so out loud", on the owner's own mobile. The number is NOT stored here (the coord memory repo is public); it is
on the client's Contacts & consent page.

- First recorded 09:33 Toronto as contact_consents 11 (sms) and 12 (call), in force at once because production then had
  the YES step off. Withdrawn 11:22 when the owner had the YES step turned on ([[prod-consent-confirm-by-text-on]]).
- **Re-recorded 11:23 Toronto: contact_consents 13 (sms) and 14 (call), status pending.** His first YES (11:27) went to Vapi ([[prod-shared-number-sms-to-vapi]]); after that fix his second YES (12:00:23)
  confirmed both rows (granted 12:00 Toronto, mirrored into voice_consents sms + call) and he got the thank-you text. The confirmation text went out
  at once from the shared number (client_messages 307, accepted by the provider). In force only after he replies YES
  (confirmByReply then mirrors them into voice_consents); the YES window is 30 days. Call recording not recorded (he
  did not ask): no recording is kept, but an INBOUND call's greeting still says "This call is recorded" (always in
  `greeting`/`greeting_nofirm`; logged OPEN in FAILURES.md 2026-12-19).
- 2026-12-19: his third inbound call worked end to end (T044-02 pass); the first two were refused by the provider
  (see [[prod-voice-calls-live]]).
- **Side effect once in force**: QA Firm A has owner questions ON, follow-up mode auto, questions to the business owner,
  and no business-owner user with a verified phone, so NEW owner questions for client 101 store this consented phone:
  in-app first, a text after 72 h (sms_after_hours), a call after another 72 h (09:00-17:00 Toronto, Mon-Fri,
  3 attempts 120 min apart). The 17 open questions of client 101 have no phone saved and stay silent unless someone
  presses Call now (QA-23 then takes the consented phone). Settings checked the same day: customer calls/texts on,
  English, Never forward, post-call summary on, client not excluded, number not on the Do-Not-Call list.
- **2026-12-19 ~22:00 Toronto, at his request («شماره صاحب کسب و کار رو برای qa همین شماره من کن»): his phone MOVED
  from his own account (user 6 "Shahab Arvin", Shahab Arvin's Firm; verified since 2026-10-21) to QA Client A's
  business owner (user 75 "QA Portal A", qa-a-portal@example.com), phone_verified_at now.** One active user per phone
  (unique index users_phone_active_unique). Effects: his calls reach QA Client A as the owner (no "which business"),
  the owner name check wants "QA Portal A"; his own account cannot sign in with a phone code until it is moved back;
  phone sign-in with his number now opens QA Portal A. Activity notes on both users. Same evening user 75's name was
  changed "QA Portal A" -> "Shahab Arvin" so the owner name check takes his real name. **Undo when his tests are done:
  user 75 phone/phone_verified_at = null and name = "QA Portal A", user 6 phone = his number, phone_verified_at =
  2026-10-21 17:09:04, then CallerDirectory::forget.**
- To undo the consent: QA Client A > Contacts & consent > Withdraw on Phone calls and Text messages (the record is kept).

**Why:** a real person's phone is reachable from a QA client; any call/text test on production client 101 rings the owner.
**How to apply:** never run call/SMS tests on production client 101 without him; withdraw when he says he is done (or asks),
then update this note. Related: [[prod-email-test-qa-firm-a]], [[prod-voice-calls-live]], [[go-live-stripe-telnyx-2026-12]].
