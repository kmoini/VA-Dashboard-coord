---
name: call-words-description-not-memo
description: "Owner 2026-12-23: on calls never say 'memo' to the caller; say 'description' (fa «توضیحات»); callers do not know what a memo is."
metadata:
  type: feedback
---

On phone calls (and any caller-facing voice sentence) the cheque's memo field is called **"description"** (Persian
«توضیحات», French "description", Hindi «विवरण»), never "memo". The data field stays `memo` in code.

**Why:** owner, 2026-12-23, after a call that asked "What should the memo on the cheque ... say?": "the user has no idea
what a memo is; it is not a proper word for the user; use description or note".

**How to apply:** any new voice/phone sentence about a cheque's memo uses the caller's word "description"; callers may
also say «دیسکریپشن», «یادداشت», «توضیح»: recognise those as the memo. Related: [[voice-call-stack-soniox-v4]].
