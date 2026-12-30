---
name: privacy-between-parties-standard
description: "⚠️ Owner standard (D24): parties never see each other's data; a business owner sees only their own company's data. A breach is fixed at once, ahead of any plan, with no one's approval (not Shahab's, not Amin's)."
metadata:
  node_type: memory
  type: feedback
  originSessionId: a39d08fe-a152-4edc-b2d4-ed55d455dc47
  modified: 2026-12-04T18:45:27.186Z
---

Owner (Shahab), 2026-12-04: «مورد یک نیازی به جواب امین نداره، استاندارد همینه که نبینن مال همدیگه رو».
A business owner (portal user) sees only their own company's data and what is addressed to them:
no other client of the firm, no firm or staff note, no staff message. The same holds between firms
and between clients.

**Why:** it is the baseline of an accounting product, not a product choice. Asking for approval to
fix a breach wasted his attention.

**How to apply:**
- A found breach of this kind is fixed straight away (tests, a browser test of our own, deploy),
  ahead of any plan, and reported after. Do not ask Shahab or Amin whether to fix it.
- In design work, treat it as a requirement, never as an open point (it settled O5 of the
  shared-knowledge plan; recorded there as D24).
- First instance: DF-05 (firm's client list), DF-09 (firm knowledge in a portal user's prompts),
  DF-42 (staff messages in a transaction thread); fix started 2026-12-04 as K0-5 and K0-7.
- 2026-12-04 full portal audit (read-only; scratchpad `portal-privacy-audit.md`, to be committed under
  `docs/` with the fix): P-01 to P-11. Live and serious: any client's file by id
  (`DocumentsController::serve` and friends), any client's whole ledger by `client_id` on the export,
  every client's QuickBooks connections on `/accounting`, the firm row and the client row (with the
  firm's notes) inside every page's `auth.user`, and the firm's review note in the update response.
  DONE and deployed 2026-12-04: checkpoint-662 (K0-5, K0-7, P-01 to P-05) and checkpoint-664 (P-06 to
  P-11, F1 = the row trail carried the client row with the firm's notes, staff named as the firm,
  `app/Support/OwnerTrail` allow-list, audit entries store own columns only). Guards:
  `tests/Feature/Privacy/PortalRouteAllowListTest` fails on any new portal-reachable route until it is
  read and added to `portal-reachable-routes.txt`; `PortalOwnerSweepTest` sends another client's ids.
- Root causes to keep in mind when writing any code a portal user can reach: `forFirm()` reaches every
  client of the firm, and a firm-given sign-in lives inside the firm's tenant, so every such query
  needs the client pin; `ResolveTenant` admits portal routes by name prefix (`transactions.*`,
  `documents.*`, `client.*`), so a new route there is portal-reachable unless it guards itself.

Related: [[no-review-gate]], [[ai-shared-knowledge-plan]].
- 2026-12-04, found while answering a billing question: `DocumentsController::upload` with no client chosen fell back to the firm's first active client (AI off path), so a file could land where another client's owner sees it. Fix handed to the K0 agent: no upload without a chosen or pinned client (422).
