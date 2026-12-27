---
name: team-access-owner-decisions
description: "2026-12-16: primary owner, no admin-set passwords, role names, client workspace roles; package 0 LIVE as checkpoint-681 (tested by Amin on prod), package 1 PUSHED aa547e1a3 awaiting Amin test"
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

**Package 0 (urgent safety) pushed 2026-12-16 as de9cb9aa7** (no migration, no tag yet; checkpoint tag after Amin's production test). Contents: firm team endpoints refuse client-portal callers and non-staff targets; RoleCeiling "only below" (owner manages all, others strictly below; admins can no longer manage other admins or create admins); generate-password removed, "Send password reset link" instead; only an owner changes another member's email; inactive accounts locked out of every sign-in path (EnsureUserIsActive middleware + per-path checks); removal ends sessions/tokens/remember-me (SessionTerminator); role guide fixed; `php artisan team:access-check`; docs/TEAM-ACCESS.md. Open later: ReferralController:189 logs in an inactive existing account before switchTo (low), plus the earlier side tickets (AdminAiUsageController presign, mobile JWT exp, SameBooks role level). Next: package 1 (shared engine + invitations table), then 2/3/4 in parallel, then 5.

**2026-12-16 evening:** Amin tested package 0 on production, all passed. Two UI fixes (close X on the edit-member dialog, removal toast shown once) committed with it as **checkpoint-681** (fdc0910bf, pushed with tag). Production access check that day: 0 admins, 23 super_admins, 1 accountant, 1 viewer, 0 inactive users holding sessions or tokens. Open idea for package 5: `books.reveal_credentials` is on the admin role; suggest owner only (Amin to decide). Package 1 (engine + team_invitations table, both spaces, client space keeps today's behaviour until package 3) started the same evening.

**Package 1 pushed 2026-12-16 night as aa547e1a3** (no tag yet; needs `migrate --force`: team_invitations + activity_logs TeamInvitation). Migrations verified on a scratch local Postgres (Laragon pg started/stopped by Claude, scratch DB dropped). Known: "Copy invite link" in the client portal works only for legacy invites (token is hash-only by design). Another session's route `accounting.account-mapping.move-waiting` (b45e7471c) is missing from tests/Feature/Privacy/portal-reachable-routes.txt, so PortalRouteAllowListTest fails on main; not ours.

**2026-12-16 late: package 1 production test** steps 1 to 13 passed (deployed at b4bb11486). Amin decided: client-space invitation email and join page keep the FIRM's brand on top (white-label), with the client's business named in the sentence; do not change it. **Working mode from here (Amin):** once package 1 tests finish and the checkpoint is tagged, build ALL remaining packages (2, 3, 4, 5) in one go with as many builder agents as needed, without stopping for a test between packages; Amin does one full test at the end. Still pull before every push and wait for his word before commit/push.

**2026-12-17 early: packages 2, 3, 4, 5 BUILT, reviewed, uncommitted** (package 1 tagged checkpoint-685 on aa547e1a3). Each built by one agent, reviewed by an independent agent, review fixes applied. Migrations: 2026_12_31_200001 (primary owner), 200002 (activity_logs widen), 300001 (client_role + clients.primary_owner_user_id + backfill), 400001 (support_sessions), 500001 (role display names); all verified up/down/up on a scratch local Postgres, team tests 181/181 on Postgres. Decisions taken by Claude, told to Amin: client QuickBooks connect/disconnect only owner or manager; last sign-in shown only to people who manage the team; existing firm viewers are not moved automatically ("Move to Read-only" in the menu). Pre-existing failures NOT ours (fail with our changes stashed too): EstimateFlowTest business owner, ExpenseClaimTest one-accountant, OwnerSaysTheCurrencyTest, BillsDueNoticesTest, PromptPublishGuardTest, Voice env/setup, Unit M2M/Ziggy/PersistentLayouts/ShareTarget, TouchAndContrast hover (Windows path separator), OnboardingWizard Twilio, PortalRouteAllowList move-waiting. Full suite in one phpunit run exhausts 512MB: run per folder with -d memory_limit=3G. Pending owner decision: books.reveal_credentials owner-only. Exclude others' docs from the commit: PRODUCT-MASTER-PLAN.md, financial-reports.md, payments-architecture.md.

**Correction 2026-12-18:** packages 2 to 5 are NOT uncommitted: committed as 21f352897 (2026-12-17 10:45) and live since checkpoint-689 (support_sessions etc. exist on prod). What remains is only Amin's full live test of packages 2-5.

- 2026-12-23 (Amin approved, build AFTER the package 2-5 tests): the full firm setup wizard only for the primary owner who made the firm; someone who joins by invitation (e.g. a Manager) gets a short welcome (phone step only) then the dashboard. Today app/Support/Onboarding.php shows the firm wizard to every level 3+.
- 2026-12-23 (Amin approved, build after section E tests): step-up ONLY for transfer ownership / make primary owner, invite or promote to Owner, remove an Owner, reveal books credentials; NOT for Manager/Accountant/Read-only invite, remove, bring back (firm or client portal). Confirmation valid 30 min (was 10). Also to fix: language.update missing from EnforceClientReadOnly allow list (read-only client cannot change language); client QuickBooks page shows Disconnect + send-mode radios to read-only and the read-only banner twice.
- 2026-12-23: package 2-5 tests 1-14 all PASSED on prod (Amin). Fix package pushed as 8f0c99e33 (step-up owner-level only, 30 min; chat team.act NEVER changes any role or removes, owner rule; language for client read-only; QuickBooks page canManage; short member welcome). Demoting an Owner also asks step-up (awaiting Amin OK). Next: Amin deploys + tests, then checkpoint tag.
- 2026-12-24: fix package PASSED on prod; tag checkpoint-748 on 8f0c99e33. Send again failed once for test-c (send_count stayed 1, no log error), worked on retry; not reproduced. Open: chat answer for "make X Manager" shows team list instead of the use-Settings sentence (router picks team.list); owner-demotion step-up awaiting Amin OK.
- 2026-12-24: Amin approved owner-demotion step-up. Chat fix: ClaimsTheTurn (team.act claims words.team.change + role/remove, any hop1 wants) commit edf442b45, PASSED on prod, tag checkpoint-749. Team access work closed except Amin cancelling test invitations (test-e, two test-g).
