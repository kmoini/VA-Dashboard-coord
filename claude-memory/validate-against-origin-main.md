---
name: validate-against-origin-main
description: "⚠️ Before investigating or validating dashboard code, git fetch and fast-forward: the local va-dashboard2 checkout can be dozens of commits behind origin/main (a plan was once validated on a tree 99 commits old)."
metadata:
  node_type: memory
  type: feedback
  originSessionId: a39d08fe-a152-4edc-b2d4-ed55d455dc47
  modified: 2026-12-04T16:09:44.392Z
---

Before any investigation, audit, plan validation or code review in va-dashboard2, run
`git fetch` and `git status -sb`. If the branch is behind and the tree has no tracked changes,
`git pull --ff-only` first; if it cannot fast-forward, investigate against `origin/main` with
`git show origin/main:<path>` and say so.

**Why:** 2026-12-04 the shared-knowledge plan was validated (five investigators, about 175 code
anchors, an independent review) against local `main` at checkpoint-616 while `origin/main` was
99 commits ahead at checkpoint-660 (Amin and Claude sessions pushing in parallel). 75 of the
files it cited had changed, including AiAssistantService, GeminiClient and the V2 resolvers. It
cost a second round: mechanical re-anchoring plus three re-check agents.

**How to apply:**
- Record the commit a document was validated against in its header, so drift can be measured
  (`git diff <that>..origin/main --stat`).
- Several people push to `main` daily; a checkout older than a day is presumed stale.
- A line-number re-anchoring script for plan docs is described in [[ai-shared-knowledge-plan]].

Related: [[push-finished-docs]], [[checkpoint-rule]].
