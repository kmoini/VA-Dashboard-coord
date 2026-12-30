---
name: voice-call-stack-soniox-v4
description: "Owner 2026-12-21: phone calls hear with Soniox stt-rt-v6 and speak with ElevenLabs Eleven v4 Turbo (Sarah), one call in English, French and Persian; his sample assistant in the voice provider's dashboard is the reference"
metadata:
  node_type: memory
  type: project
  originSessionId: 8ed60ad4-bd3b-46f0-bff0-c2478be4535d
  modified: 2026-12-22T22:05:00.404Z
---

Owner's choice for the voice calls (2026-12-21): hearing Soniox `stt-rt-v6`, voice ElevenLabs `eleven_v4_turbo` with
the Sarah voice, and one call hears and speaks English, French and Persian, following the caller's language.
Built and documented in the dashboard: `docs/VOICE-MULTILINGUAL-CALLS.md` (switches `VOICE_STT`, `VOICE_TTS_MODEL`,
`VOICE_SONIOX_*`; Deepgram nova-3 and the old voice models are the fallbacks).

His reference is his own draft assistant "New Assistant" in the voice provider's dashboard (made 2026-12-06). The
model shown there (GPT-4.1) does not apply: our calls answer through our own endpoint.

**Why:** he asked "I sent you a sample test agent with my preferred STT/TTS, right?", showed it, then said "this
multilingual combination can answer". It was never sent in a chat; it lives only in that account.

**How to apply:**
- Do not move calls to another hearing or voice provider or model without him; tune within this pair (pause settings
  by env) on your own.
- Never edit or delete his sample assistant. A structure check may create a temporary assistant through the API and
  delete it at once (done 2026-12-21).
- Known limit: the identity step matches names letter by letter, so a name said in Persian does not match a Latin
  name; transliteration is the next step if his calls need it.
- Owner rules for how a call talks (2026-12-21/22), keep them in every change:
  - "I'm speaking English and I expect you to speak English; change the language only if I ask." The call's language
    changes only when the caller asks for another one or speaks it; the assistant never switches on its own (the app
    forces the reply language to the call's language, `reply_language`).
  - Persian on a call is spoken (colloquial) Persian, never the written form.
  - No "One moment" before answers (`VOICE_STREAM_ACK` off).
  - Never claim to have sent, shown or "pulled up" anything; nothing runs after a reply.
  - The texted code: never offer a new one until the caller says it did not arrive (2026-12-22); "it didn't
    arrive" / «کد نرسید» sends a new one at once (`InboundSession::codeNotArrived`).
  - Numbers said as people say them: English with no zeros read out, Persian entirely in Persian words.
- Reading a call (found 2026-12-22): the provider's assistant lines (`voice:calls`, call reports, its
  messagesOpenAIFormatted) are its speech-to-text of our voice, not the text we sent: "six-digit" shows as "6-digit",
  Persian number words as digits. Digits there are no proof the voice read digits; run the sentence through
  `SpeechText::forCall` on the server to see what was sent.
- The owner's call tests are recorded in the QA catalog, row C426 (`docs/qa/live-run/results/owner-phone.jsonl`).

Related: [[prod-voice-calls-live]], [[targeted-testing-only]].
