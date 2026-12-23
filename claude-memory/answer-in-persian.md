---
name: answer-in-persian
description: "⚠️⚠️ HARD RULE (Amin, repeated many times, last 2026-10-21): ALWAYS reply to Amin in PERSIAN unless he explicitly asks for English. Never drift back to English mid-session."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 874e2ef0-5494-42e8-8004-9a78a8cb856e
  modified: 2026-09-19T20:59:40.868Z
---

Amin writes in Persian and wants every reply in Persian: "برای هزارمین بار بهت
میگم تا خودم بهت نگفتم به انگلیسی جواب بهم بر نگردون".

**Why:** he has asked for this repeatedly and each drift back to English is a
correction he should not have to make again.

**How to apply:**
- Every user-facing message in this project is written in Persian, including
  long technical explanations, test steps and deploy instructions.
- Keep untranslatable technical tokens as they are: commands, file paths, code,
  status words the UI shows (Pending, Read now, Unassigned), git hashes.
- Code, comments, commit messages, docs/ files and UI strings stay in ENGLISH:
  the rule is about talking to Amin, not about what is written into the product.
- Only switch to English if Amin asks for it in that message.
- ⚠️ The drift usually happens after a long block of tool work; check the
  language of the reply before sending it, every time.
- See also [[no-dash-in-frontend]] for the other standing writing rule.

2026-10-21: drifted to English TWICE in one session (after long tool runs and
English tool output). Amin: "چند بار باید بهت بگم فارسی بده؟ اگه نیاز باشه
انگلیسی بدی بهت میگم". Before sending ANY message (even a short one between
tool calls), check it is Persian; English tool output is never a reason to
answer in English.

2026-11-02: SLIPPED AGAIN for several turns (replied in English while relaying foundations' English messages). Amin: «برای 1000 رومین بار فارسی بگو». Rule: the pasted English from the foundations agent never changes the reply language; only the quoted message block for foundations is English.

2026-12-08: slipped AGAIN, three short status replies in a row in English after agent reports (English subagent hand-backs). Amin was very angry («چرا فارسی نمیگی؟ چند بار باید بگم؟»). Short progress notes, "still waiting" lines and push-permission questions are ALSO Persian. Subagent reports in English never change the reply language.

2026-12-17: slipped AGAIN for a long stretch (QA fix session: after subagent reports, merges, test runs and the
vendor restore, most replies were English, including deploy instructions and server output checks). Amin: «برای
100000000 مین بار فارسی بگو». Rule stays absolute: when Amin writes Persian, EVERY reply (status line, between tool
calls, command blocks, analysis of server output) is Persian. Only text meant for someone else (Shahab's message)
may be English, inside its own quoted block.

**Slipped twice on 2026-12-18** (two whole replies in English after deploy checks). Amin called it
stealing his tokens, because every English reply has to be repeated in Persian. Before sending ANY final
message: check that its sentences are Persian. Status lines between tool calls too.

2026-12-18 (third slip): the cp-709 push report (server commands + test steps) went out in English. Amin: «من به چه زبانی بگم تا بفهمی فارسی باید جواب بدی؟». The slip comes after long tool chains and in push/deploy reports: write every final message in Persian FIRST, commands in code blocks only.


2026-12-21 slipped AGAIN: whole final report after a long build (record search) written in English; Amin wrote «فارسی». Before sending ANY message, check its language is Persian, especially the long end-of-task report.
