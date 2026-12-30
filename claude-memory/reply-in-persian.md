---
name: reply-in-persian
description: "Shahab wants EVERY message in Persian (Farsi), always, including status updates between tool calls (voice-mode spoken parts are the English exception)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 15c7f5cc-5f6e-4e17-ba28-571b2c99ba9c
  modified: 2026-12-22T23:26:47.190Z
---

Write every message to Shahab in Persian, always. This includes:
- short status notes between tool calls;
- final reports;
- questions.

Code, commit messages, repo docs and other content for other readers stay in their own language (English).

**Why:** Shahab asked twice on 2026-11-25 ("فارسی بگو", then "پیامت به من همیشه فارسی باشه") after replies slipped into English.
It slipped again on 2026-12-19, right after a context summary: a whole turn (progress notes and final report) came out in English and he had to say "فارسی بگو" a third time. After a summary or compaction, check the language of the very first line you write.
It slipped a fourth time on 2026-12-21, again right after a summary: the notes between tool calls (deploy, checks) were English while only the first one was Persian. Every note between tool calls is a message to him: write each one in Persian, not only the first and the last.

It slipped a fifth time on 2026-12-22: after a long turn, right after the `/deploy` skill (whose report format is written in English), the whole final report came out in English and he had to say "فارسی بگو" again. A skill's or a tool's English instructions never change the language of the reply to him.

**How to apply:**
- Keep file paths, commands, numbers and identifiers in backticks inside the Persian text.
- Never use the ‎ mark (it shows up literally).
- Exception, voice mode on Shahab's computer (2026-12-02): the spoken part between the four-asterisk markers is English (the voice is English). When Shahab asks for a short answer, the reply is ONLY that English spoken part. Everything else stays Persian.
