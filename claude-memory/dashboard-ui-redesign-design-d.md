---
name: dashboard-ui-redesign-design-d
description: "Dashboard UI redesign \"Design D\" for the 2026-12-07 investor presentation: decisions, scope levels, where the work lives, and what is owed after the presentation"
metadata:
  node_type: memory
  type: project
  originSessionId: b880d68a-7188-470a-97d2-8d814deceb74
  modified: 2026-12-04T23:03:45.113Z
---

Amin chose "Design D, Recommended Blend" (prototypes in `C:\Users\Amin\Downloads\VA-Dashboard-Designs`) on 2026-12-04 and wants it live on the real dashboard for a presentation on 2026-12-07. The presentation is on the ONE real firm's own account (the investor's firm and its client; every other account is a test account). Amin said actions done on that account during the presentation are fine: the accountants clean them up afterwards in QuickBooks and in our system. What matters to him is that the system works correctly.

**Where the work lives:** worktree `E:\Projects\va-dashboard2-ui`, branch `ui-redesign` (the main checkout `E:\Projects\va-dashboard2` is used by another session). The contract every agent follows is `docs/ui-redesign/SPEC.md`; the four "must not lose" inventories are beside it (about 1,455 items for Record Keeping, 999 for clients and QuickBooks setup).

**Decisions (Amin, 2026-12-04):**
- Nothing that exists today may be lost; every small control must survive. So the new UI ships behind a switch (`ui.new`, per firm, plus a platform-operator preview) with the current UI kept as fallback.
- Scope: accountant dashboard and the client workspace (what the client user sees). The platform admin panel (`/admin/...`) is out for now.
- Focus Zone = only rows the AI could not decide (`review_state = needs_review`), not rows waiting for a document.
- Approve is never locked: with open questions it opens them and offers "Approve anyway" (Amin accepted this over his own prompt's locked button; see [[never-overrule-the-accountant]]).
- "Chart of accounts confirmed" in the setup checklist = no unmapped account left for that client, ticked automatically (see [[automate-dont-add-manual-steps]]).
- Release routine unchanged: build, checkpoint, Amin tests on production (see [[checkpoint-rule]], [[local-test-before-push]]).
- Amin runs the work "orchestrated": Claude as project manager, agents each owning their own files.

**State 2026-12-04 evening:** checkpoint-663 (4c67a6f1) pushed to main: everything behind `ui.new`; prod `.env` has FEATURES_NEW_UI=true and NEW_UI_FIRMS empty, so only a platform operator sees it, via the user-menu item "Preview: the new design" (own session, works while viewing as a firm). To open it for the real firm later: put its accountant_accounts.id in NEW_UI_FIRMS and run config:cache. Not yet built: Record Keeping header declutter (Level 2). Verification records in docs/ui-redesign/ (verification-1/2, review-findings). The local verify harness and logins live in the scratchpad, not durable.

**Amin 2026-12-04 (feedback):** the deployed UI "looks no different from before"; fine for testing, but for the presentation it must look fully like Design D. Root cause: SPEC rule 8 told agents to reuse current tokens, so structure changed and look did not. Also wants a COMPLETE Design D prototype of every page (not placeholders) plus onboarding, guided tours, walkthroughs and a feature tour, being built in Downloads/VA-Dashboard-Designs/design-d-complete/ as the spec for the visual pass.

**Owed after the presentation:** Focus Zone and AI questions for CLIENT users (Amin: "not now, but remember we must build this after the presentation day"). Also Level 3: cross-client "Send to QuickBooks" queue, full guided setup, merging Accounting and Integration.

**How to apply:** continue from SPEC.md; do not edit the admin panel; new UI strings need the 8-language extract and merge ([[languages-eight-language-plan]]).
