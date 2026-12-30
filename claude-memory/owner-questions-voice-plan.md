---
name: owner-questions-voice-plan
description: "Voice-first owner-questions plan (va-dashboard2 docs/OWNER-QUESTIONS-VOICE-FLOW-PLAN-2026-12-19.md, 97c52f95e) handed to another Claude account 2026-12-19 evening; owner decisions in it, incl. server speech = Gemini Flash-Lite TTS + Azure backup behind a Platform Admin switch."
metadata:
  node_type: memory
  type: project
  originSessionId: d509aced-afa7-42a3-9d04-c166e578935a
  modified: 2026-12-28T21:41:47.393Z
---

2026-12-19: Shahab approved the plan in va-dashboard2 `docs/OWNER-QUESTIONS-VOICE-FLOW-PLAN-2026-12-19.md`
(commit 97c52f95e) and is giving it to another Claude account to carry out that night. The session that wrote
it ran nothing (Step 0 was not done there).

Owner decisions in it (do not ask again):
- `CHAT_TOOLS_OWNERS` on in production for everyone, with every owner tool.
- An answer given in the app writes no client chat message; the accountant gets a grouped bell notice.
- Server speech: Gemini Flash-Lite TTS (`gemini-3.8-flash-lite-tts`), Flex tier, only when the phone has no voice
  for the language, kept per text and language. Platform Admin can switch it off, pick the primary and backup
  provider and switch between them. Azure Speech (free tier) is built as the backup; more providers later. An
  exception to "Gemini is the only AI provider", for speech only.
- Gemini Flash TTS (not Lite: $9, then $18 from 2027-01-01, per 1M audio tokens) was judged too expensive.
- The device voice is always tried first.

**Why:** an answer typed in the accountant chat or told to the AI chat never reached the question (only SMS
replies are tied to one), any client message stopped the ladder for good, and the owner AI chat could record an
answer as a new transaction.

**How to apply:** before working on owner questions, speech or the owner AI chat, read the progress file
`docs/ops/progress/owner-questions-voice.md` to see what the other account finished. Still owed by Shahab at the
end: a listen to the Persian sample on his iPhone (Sound check).

2026-12-28 (local Claude, owner's request): Azure Speech F0 resource `voiceaccountant-speech` made (Azure
subscription 1, resource group `voiceaccountant`, Canada Central). AZURE_SPEECH_KEY + AZURE_SPEECH_REGION are in the
production .env (one line each). /admin/speech: on, primary gemini, backup azure, rollout everyone; all four Tests
played (Gemini en failed twice first, transient; failed Gemini speech calls are not written to gemini_call_logs).

Related: [[gemini-model-policy]], [[ai-credits-pricing]], [[prod-qa-client-a-owner-phone]].
