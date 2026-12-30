---
name: mobile-system-to-be-replaced
description: "Owner 2026-11-26: the current mobile system (n8n flows, Google project BookKeeper) will be replaced later; don't invest in its AI cost tracking now"
metadata:
  node_type: memory
  type: project
  originSessionId: 15c7f5cc-5f6e-4e17-ba28-571b2c99ba9c
  modified: 2026-11-26T05:46:00.243Z
---

Owner said on 2026-11-26 that the existing mobile system will be changed later. That system is the va-mobile app with n8n flows and its own Gemini keys in Google project `BookKeeper` (project-f0663bba-b794-4750-8b9).

**Why it matters:** its AI calls are NOT in the dashboard's `ai_usage_events` ledger, so "every AI call recorded" excludes mobile.

**How to apply:**
- When reporting cost coverage, name mobile as out of scope, not as a gap to fix now.
- Do not build ledger or recording work for the n8n mobile flows unless asked.
- Mobile chat that goes through the dashboard (`MobileAiChatService`) IS recorded.

Related: [[ai-credits-pricing]], [[gemini-key-rotation-2026-11]].
