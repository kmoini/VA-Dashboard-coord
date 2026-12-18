---
name: real-account-actions-left-to-accountant
description: Amin (owner) will not click merges or other fixes on the real Axle Corp (client 87) books; the accountant decides those in the app
metadata:
  node_type: memory
  type: feedback
  originSessionId: b8393a83-dfbe-4f43-b6a8-1b2fb17a18fe
  modified: 2026-12-18T01:02:07.376Z
---

On 2026-12-17 Amin chose not to merge 2592 into 2595 (Sammies) or 2619 into 2620 (Riocan), even after the previews (checkpoints 701/703) showed only one PDF would reach QuickBooks: "it is a real account, I don't want a mess; if needed the accountant does it."

**Why:** client 87 / Axle Corp is on real QuickBooks books (connection 17). The owner tests rules, not bookkeeping actions, there.

**How to apply:** on real books, fix by rule in code, preview read-only, and leave the action (merge, re-sync, answer) to the accountant in the app. Never ask Amin to click an action on Axle Corp; offer read-only checks only. Use sandbox client 73 for anything that must be clicked. Related: [[dry-run-then-stop-before-apply]], [[never-overrule-the-accountant]].
