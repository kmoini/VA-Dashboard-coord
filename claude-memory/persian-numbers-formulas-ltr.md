---
name: persian-numbers-formulas-ltr
description: "In Persian replies, never mix Persian words with formulas or prefix numbers with direction marks; formulas go in an all-English code block"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 80ff4f6a-8291-41ee-8ba2-87917555ef1b
  modified: 2026-11-29T06:14:58.117Z
---

In Persian messages to Shahab, formulas and money amounts must render cleanly in his right-to-left chat view.

- Never type direction-control characters or their escapes (U+200E, U+200F, `‎`) anywhere. They showed up as literal `‎$0.001` on his screen.
- A formula or calculation goes in a fenced code block written entirely in English/ASCII (`credits = cost x markup / 0.001`), never as a line that mixes Persian words with operators and numbers.
- Outside code blocks, write an amount as plain `$0.001` or `79.99 دلار` with no invisible prefix; if a sentence would put a number, an English word and Persian words in a jumbled order, restructure it (table cell, code span, or its own line).

**Why:** on 2026-11-29 a quoted formula mixing Persian and Latin rendered scrambled, with a visible `‎` escape, and he asked for a rule so numbers never arrive like that.

**How to apply:** every Persian reply ([[reply-in-persian]]); check any line holding both Persian text and a formula or a `$` amount before sending.
