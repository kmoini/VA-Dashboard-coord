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
