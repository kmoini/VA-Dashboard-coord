---
name: who-hung-up-a-call
description: "How to tell whether a dropped VA phone call was ended by our side (Vapi) or by the caller's phone, from Vapi's endedReason plus Twilio's call events"
metadata:
  node_type: memory
  type: reference
  originSessionId: 9b1d1014-07ee-4deb-b71b-ef9e96d19d14
  modified: 2026-12-23T21:44:42.312Z
---

When the owner says "it hung up on me", check before blaming the code (done 2026-12-23 for all calls of that day):

- Vapi's end-of-call-report `endedReason` (voice_call_events, type end-of-call-report): `customer-ended-call` = the phone side closed the line; `silence-timed-out` / `assistant-said-end-call-phrase` = our side (Vapi) ended it.
- Confirm with Twilio's call Events (`/2010-04-01/Accounts/{sid}/Calls/{CallSid}/Events.json`, CallSid = payload `call.phoneCallProviderId`): Vapi's own request to api.twilio.com at the end answers **200** when Vapi ended a still-open line, and **400 code 21220 "Call is not in-progress. Cannot redirect."** when the phone side had already hung up. Twilio Notifications were empty (no stream errors).
- Twilio Voice Insights Summary (`disconnected_by`) answers 404 on this account (not enabled): don't rely on it.
- Run read-only on prod with the app's Twilio config through a base64 PHP script over `~/.ssh/claude/connect.ps1`; print no SID, number or key (this memory pool is public).

On 2026-12-23 every "it cut the call" was `customer-ended-call` + 400 (the owner's phone side); our only hang-ups were the 30 s silence timeouts, fixed to 180 s (a57901901). Related: [[prod-voice-calls-live]].
