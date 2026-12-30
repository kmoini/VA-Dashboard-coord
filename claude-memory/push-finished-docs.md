---
name: push-finished-docs
description: "A finished doc (plan, spec, review, evidence) is committed and pushed right away, docs-only, so cloud Claude sessions and teammates can read it; code keeps the wait-for-test rule."
metadata:
  node_type: memory
  type: feedback
  originSessionId: a39d08fe-a152-4edc-b2d4-ed55d455dc47
  modified: 2026-12-04T16:09:26.414Z
---

When a document meant for the owner, a reviewer or another AI is finished (a plan, a spec, a
review, its evidence), commit only those doc files and push them at once, then say so in one line.

**Why:** 2026-12-04 the owner opened a cloud Claude session to ask about the shared-knowledge plan
and it could not see the file: the plan was finished but never committed. He was surprised that
nothing had been pushed ("پوش نشده هیچی!؟"). Cloud sessions clone from GitHub, so an unpushed
doc does not exist for them.

**How to apply:**
- Stage only the doc paths (never `git add -A`), check them for secrets and customer data first,
  `git fetch` + fast-forward, commit with a plain `docs: ...` message (not a checkpoint), push.
- Dashboard repo: push to `main` (the single shared branch; `dev` is abandoned). A docs-only push
  deploys nothing (deploy is the webhook).
- Code changes are NOT covered: they still wait for the owner's or Amin's test before
  checkpoint/push ([[wait-for-user-test-before-deploy]]).
- Tell the owner that an already open cloud session needs `git pull` (or a new session) to see it.

Related: [[validate-against-origin-main]], [[checkpoint-rule]], [[ai-shared-knowledge-plan]].
