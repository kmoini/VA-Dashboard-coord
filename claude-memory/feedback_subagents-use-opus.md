---
name: feedback_subagents-use-opus
description: "Amin's rule 2026-12-22, main session runs Fable 5.2 but every subagent must run on Opus 5.5"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 55278a29-6363-462b-b69c-8611e7693e4d
  modified: 2026-12-22T21:38:13.485Z
---

When the main session runs on Fable 5.2, every subagent it starts (Agent tool, workflows) must run on Opus 5.5: pass `model: "opus"` on each Agent call.

**Why:** Amin said so on 2026-12-22 («تو خودت از fable 5.2 استفاده میکنی ولی اگه از ایجنت دیگه استفاده میکنی اونها باید از opus 5.5 استفاده کنن»), cost control.

**How to apply:** never start an agent without the explicit model override; do not use `subagent_type: "fork"` (a fork inherits the main model). Related: [[answer-in-persian]].
