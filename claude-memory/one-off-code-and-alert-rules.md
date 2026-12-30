---
name: one-off-code-and-alert-rules
description: "Owner rules 2026-11-26: one-off/expiring code must be tagged @one-off + listed with dates and announce its own deletion; admin alert types switchable per channel; Teams kept quiet (people in the group)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 15c7f5cc-5f6e-4e17-ba28-571b2c99ba9c
  modified: 2026-11-26T05:58:37.967Z
---

Standing rules from the owner (2026-11-26):

1. **One-off or expiring code** (runs once, or has an end date) must be written so it is obviously temporary.
   - Tag it in the code: `@one-off <id>` plus "DELETE after <date>".
   - List it with its dates and the files to delete in the one-off registry (`config/one_off.php` in va-dashboard2; built and DEPLOYED 2026-11-26 with `ops:one-off-check` daily 07:00, a guard test `tests/Unit/OneOffRegistryTest.php`, `ai:key-watch` daily 06:10 as the first item, and `/admin/notifications`).
   - After it has done its job, the admin dashboard shows it, and an admin message says which files to delete.
2. **Every admin notification type can be switched on or off** per channel (bell, email, Teams), on `/admin/notifications`. New alert types must be added to that registry, never sent directly.
3. **Teams stays quiet.** The group has other people in it. Only things someone must act on soon go to Teams by default; routine ones go to bell/email only. Teams has a daily cap and a 24h dedupe.

**Why:** the owner was getting messages in a shared Teams chat, and temporary code tends to be forgotten.

**How to apply:**
- Any new scheduled check with an end date gets the `@one-off` treatment.
- Any new admin alert goes through `AdminAlerts::send()` with a registered type and a sensible Teams default (off unless urgent).

See [[teams-admin-alerts]], [[gemini-key-rotation-2026-11]].
