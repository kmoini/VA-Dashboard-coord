---
name: platform-admin-may-do-everything
description: "Owner rule 2026-12-22: a platform admin in View as (support session) may do everything the user may, team, sign-in and security included; only the sign-in entry points stay blocked"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 78f71aa3-9ea9-43de-8de1-85c8705be557
  modified: 2026-12-22T23:43:29.397Z
---

Owner (2026-12-22): «platform admin باید هرکاری میخواد بتونه بکنه» (a platform admin must be able to do whatever they want).

**Why:** in View as he could not change the sign-in number of a portal account; the support-session block (Team and access package 4, `BlockedActions`) refused it and the dialog said only "Check the number".

**How to apply:**
- In a support session a platform admin may change the team, sign-in (the sign-in number included) and security, as the user could. Built in dashboard 26dc3611a (`BlockedActions::operatorMayDoAll`), deployed 2026-12-22. Never add a support-session refusal for platform admins again.
- Still blocked, for session safety only: social sign-in and the login page's phone code (they would sign another account into the operator's browser).
- What the admin changes is stamped with their id (`impersonator_id` in activity logs).
- Customer texts must not promise "support cannot change the team, passwords or sign-in" (removed in 8 languages). See [[security-claims-to-customers]].
- This rule is about the product. Claude Code's own safety check may still refuse a server-side bypass by Claude; then the admin does it in the UI.
