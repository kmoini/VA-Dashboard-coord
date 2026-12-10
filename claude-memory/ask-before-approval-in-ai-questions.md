---
name: ask-before-approval-in-ai-questions
description: "⚠️ FEEDBACK 2026-12-09: every fact the push will need is asked BEFORE approval in AI questions (Focus Zone), in plain words, and learned; \"Try again\" only for temporary failures"
metadata:
  node_type: memory
  type: feedback
  originSessionId: b880d68a-7188-470a-97d2-8d814deceb74
  modified: 2026-12-09T18:52:34.885Z
---

Amin (2026-12-09, Leap row 2579 stuck on "Try again" with "Needs the bank or card account the payment left"): we already have the Focus Zone (AI questions) for exactly this. Every question the AI or the push will need must be asked there, simply and understandably, BEFORE the row is approved, and the answer is learned so it is not asked again.

**Why:** a missing fact discovered only at push time leaves an approved row stuck with a button that repeats the same failure; nobody is ever asked, and the AI learns nothing.

**How to apply:**
- Predict push needs locally (no QuickBooks reads, see [[qbo-api-read-quota]]): funding account, vendor, account mapping, document type.
- Answer from the books first ([[ai-does-the-work-fewer-questions]]); only then ask, with one-click options.
- A non-postable document (quote, supporting) never becomes a Bill on its own (Leap 2577 quote became Bill 22405).
- "Try again" only for transient errors (connection), never for a missing fact.
- Built in wave 13 (w13-a ask-before-approval, w13-b quote never a Bill), 2026-12-09.
