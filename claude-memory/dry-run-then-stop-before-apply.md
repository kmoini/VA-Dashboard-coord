---
name: dry-run-then-stop-before-apply
description: "Never hand a dry run and its --apply (or any write) in the same command block; stop, read the dry run, then send the write"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 55278a29-6363-462b-b69c-8611e7693e4d
  modified: 2026-12-17T05:21:41.977Z
---

When giving Amin or Shahab server commands, a dry run and its `--apply` (or any data-writing step) never go in the same
pasted block. Send the dry run alone, read its output, then send the write step in a separate message.

**Why:** 2026-12-16, after deploying checkpoint-687, both `vendors:clean-reasoning-names` and `... --apply` were in one
block. They ran together, and the guard's false positives soft-deleted 85 real vendors and cleared 17 entries on
production (Home Leader Realty books included). It was undone with `vendors:restore-reasoning-clean` (checkpoint-688),
only because the command had written an activity line for every change.

**How to apply:** any command that writes production data: (1) dry run alone, (2) check every line of the list for
false positives, (3) only then the `--apply` line on its own. A clean-up command must log the old value of everything it
changes, so it can be undone. Related: [[no-placeholders-in-commands]], [[push-pull-first-then-server-commands]].
