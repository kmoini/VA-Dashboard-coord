---
name: agents-run-on-opus
description: "Amin's model split (2026-12-22): main session on Fable 5.2, every spawned agent on Opus 5.5"
metadata:
  node_type: memory
  type: feedback
  originSessionId: b8393a83-dfbe-4f43-b6a8-1b2fb17a18fe
  modified: 2026-12-22T21:18:31.462Z
---

Amin wants the main conversation on Fable 5.2 and every subagent spawned with the Agent tool on Opus 5.5 (pass `model: "opus"` on each Agent call). Said 2026-12-22, after a Fable agent hit the 5-hour usage limit mid-task.

**Why:** my reading: Opus agents spare the Fable usage limit, which a long multi-agent task exhausted.

**How to apply:** always set `model: "opus"` when spawning agents (not on `subagent_type: "fork"`, which ignores it). The main session's model is set only by Amin with `/model`; if it is not Fable, tell him to run `/model fable`.
