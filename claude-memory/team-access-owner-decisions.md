---
name: team-access-owner-decisions
description: "Amin's decisions (2026-12-15/16) for the dashboard Team / roles / access rebuild, firm side and client workspace; build not started"
metadata:
  node_type: memory
  type: project
  originSessionId: c09e9811-9dad-44bf-9592-701772351c18
  modified: 2026-12-16T01:13:58.056Z
---

Decisions Amin gave on 2026-12-15/16 for the Team and access work in va-dashboard2 (report: https://claude.ai/artifact/3a3VFPGmMUifzr3tCx9y1i). Build had NOT been approved to start when this was written.

- An Admin manages only people ranked below them (not same rank). Owner manages everyone.
- Several owners allowed, with one "primary owner" no other owner can remove or demote; the primary hands it over.
- Admin-generated passwords are removed completely; replaced by a "send reset link" button.
- Display names: Owner, Manager, Accountant, Read-only (internal role names stay). Client workspace: Owner, Manager, Member, Read-only.
- A removed member's clients stay with the firm (removal dialog offers who takes them, default unassigned).
- Client workspace gets the same system; for existing clients the first user created becomes the owner.
- Support sign-in as a user: time limit, a list the firm can see, and an email to the owner.
- Staff seeing every client of the firm but changing only their own is the INTENDED behaviour (same firm). Do not build "see only own clients"; only correct the role text.
- Confirm sensitive actions with the password, or a texted code when the account has no password.

**Why:** owner product decisions, not derivable from code.
**How to apply:** follow these when building; ask again only for points not listed. Production currently has one real firm with one client, the rest are test accounts, but rules apply to all accounts. Related: [[client-workspace-architecture]], [[platform-operator-tier]].
