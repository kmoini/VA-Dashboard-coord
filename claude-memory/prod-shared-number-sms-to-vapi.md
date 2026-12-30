---
name: prod-shared-number-sms-to-vapi
description: "FIXED 2026-12-18: production's shared number (...4448) had its Twilio SMS webhook on Vapi, so no inbound text reached the dashboard; now SmsUrl = our /voice/sms/inbound + Vapi smsEnabled=false, verified end to end. Check after any re-import."
metadata:
  node_type: memory
  type: project
  originSessionId: 8ed60ad4-bd3b-46f0-bff0-c2478be4535d
  modified: 2026-12-20T03:55:03.974Z
---

Found 2026-12-18 when the owner's consent YES got "That code did not match" back. Production's shared number
(`FirmNumberService::defaultNumber()` = the voice_numbers row with firm_id NULL, ending 4448, Twilio) has
Twilio `sms_url = https://api.vapi.ai/twilio/sms` (POST); voice_url `api.vapi.ai/twilio/inbound_call` (correct).
The Vapi phone-number object was created 2025-12-11, before the "smsEnabled=false, SMS stays with us" rule
(architecture X7, `VapiProvider::importTwilioNumber`); Vapi's response has no smsEnabled field (default = true).

- Effect: every text to that number goes to Vapi as an SMS chat → `assistant-request` → VoiceInboundResolver makes an
  inbound voice_calls row (status stays `ringing`) and texts a code → InboundSession treats the text as the code.
  So consent YES never confirms, client replies to firm texts never reach the firm (prod has no firm numbers, so ALL
  firm texts go out from this number), and STOP never reaches our Do-Not-Contact list (Twilio's own STOP still blocks).
- **FIXED 2026-12-18 ~11:50 Toronto** after the owner's explicit yes («تایید می کنم درستش کن»; the auto-mode classifier
  had refused it before that). Done: Vapi `PATCH /phone-number/{id} {"smsEnabled": false}`, then Twilio
  `IncomingPhoneNumbers/{PN}.json SmsUrl=https://my.voiceaccountant.com/voice/sms/inbound SmsMethod=POST`
  (= `FirmNumberService::smsUrl()`), re-read both, then a signed self-test POST (non-keyword text from a fictional
  555 number: routed nowhere, nothing sent) got 200, a bad signature 403, and the owner's real YES at 12:00:23 confirmed his consent and got the
  "thank you, your consent is confirmed" text back (delivered). Rollback = SmsUrl back to the Vapi URL. Vapi accepts
  smsEnabled on PATCH; it is now stored false on the number, so later PATCHes (voice:setup credential refresh) leave
  SMS alone and no code change was needed. Recorded in dashboard docs/HANDOVER.md (commit 51a0565f1).
- The stray `ringing` voice_calls row from the owner's YES: id 01a289fa-ee30-7095-b3dd-8103716b2adf (his own firm).
- **2026-12-19 owner decision («همه چیز از شماره پایینی باشه»): production `TWILIO_FROM` = the shared number (4448)**,
  was a separate number ending 8009. Sign-in codes, call codes, system tests, keyword replies now come from the same
  number as calls and firm texts. `.env` backup `...before-twilio-from-shared`; recorded in HANDOVER + 10dlc doc (77fe0ab11).

**Why:** a silent routing fault that breaks consent, opt-out records and client replies on production.
**How to apply:** after any re-import or provider change of a platform number, check its Twilio Messaging webhook is
our /voice/sms/inbound; never assume inbound texts reach the dashboard until Twilio shows our URL. Related: [[prod-consent-confirm-by-text-on]],
[[prod-qa-client-a-owner-phone]], [[prod-voice-calls-live]].
