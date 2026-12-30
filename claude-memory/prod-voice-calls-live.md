---
name: prod-voice-calls-live
description: "Production voice calls: live test 23 PASSED on the 2026-12-06 re-run; what is still open, prod state to know, and how to run scripts on prod safely"
metadata:
  node_type: memory
  type: project
  originSessionId: 7719ab46-28d1-4900-be81-4fd30f0b8b06
  modified: 2026-12-21T21:55:05.902Z
---

Live test 23 (owner's own mobile) on production: first run 2026-12-06 FAIL (LOC-37), re-run the same night at `1a3f02f3` **PASS**. Records: va-dashboard2/december-tests (results.md row 23, local-run-2026-12-05.md sections 12 and 13).

**Now in code (no longer hand fixes):** `voice:setup` checks and re-sends the Twilio credentials of managed numbers (LOC-33); real ElevenLabs voice ids are the config defaults (LOC-34; prod `.env` still has `VOICE_ID_WARM_FEMALE` = the same Sarah id, harmless); provider failures before answer are free (LOC-35); readable transcript + "Summary (written by AI)" (LOC-36); outbound calls wait for the person's "Hello?" (LOC-37); `voice:reconcile` runs every 5 minutes.

**Still open:** LOC-38, the first turn is 13 s and asks "May I speak with ...?" then talks on; the owner did not understand it. Shahab's firm on prod (user 6, "Shahab Arvin's Firm") has no `voice_settings` row, so the defaults (Mon to Fri 09:00 to 17:00 Toronto) block evening/weekend test calls: add a temporary all-day row and delete it after. Its no-book credit balance is -784 (2026-12-06): one more test call starts before the -1,000 floor blocks calls.

**How to run a PHP script on prod without quoting trouble:** write it locally, `base64 -w0` it, then `connect.ps1 "echo <b64> | base64 -d > ~/x.php && php ~/x.php"`; delete the temp files after. PowerShell expands `$` and mangles `\"` inside the command string (use base64). Prod queue workers already run (cron every minute + supervisor `--once` workers): do not start another. Deploys need `optimize:clear` too ([[deploy-process]]).

**2026-12-19, every call refused since 2026-12-08 (FIXED 37e8f6ac6, deployed):** the provider rejected our inline assistant (`assistant-request-returned-invalid-assistant`; the caller hears "Couldn't get assistant") because goodbyes in `endCallPhrases` were over 140 characters. Production placed no call Dec 8-19, so only the owner's test calls met it. **The provider's exact refusal is in our own `voice_call_events`**: status-update payload, `inboundPhoneCallDebuggingArtifacts.assistantRequestError`. Read that FIRST. The published schema (`https://api.vapi.ai/api-json`) is not exact: it shows `keypadInputPlan.delimiters` as a string, but the provider wants an array (my string "fix" d0e13c1aa broke the second call; reverted). Simulated tests never check the provider's limits.

**2026-12-21, VoiceAccountant AI phone plan ALL ON in production** (owner: «دپلوی کن و همه رو فعال کن»; built by a cloud
session as checkpoints 722-730): VOICE_AI_IDENTITY, VOICE_LEAN_TURN, VOICE_FORMS (+ VOICE_FORMS_TOOLS = cheque + 70
web-only tools), VOICE_HEARING (new provider fields: keyterm, numerals, number wait; passed the published schema, first
live call still owed), VOICE_SPEECH_LANGUAGES, VOICE_MEMORY. `.env` backup `...before-voice-ai-switches`. Undo one: set
it false + `config:cache`. Read calls: `php artisan voice:calls --limit=3`. Progress: dashboard
`docs/ops/progress/voiceaccountant-ai-phone.md`.

**Browser:** ego profile "Shahab" (Profile 53) is signed in on prod as platform admin (no impersonation since 2026-12-06). See [[test-via-ego-shahab]].
