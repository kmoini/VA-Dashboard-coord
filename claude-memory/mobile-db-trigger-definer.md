---
name: mobile-db-trigger-definer
description: "Mobile (n8n/bookkeeper) MySQL triggers had a missing DEFINER, so every UPDATE on transactions and users failed (ER_NO_SUCH_USER); FIXED 2026-12-08 by re-creating them as the app account."
metadata:
  node_type: memory
  type: project
  originSessionId: a746e6dd-50a8-4e64-8e21-71cde5825d95
  modified: 2026-12-08T18:38:26.180Z
---

Old mobile app (n8n at n8n.homeleaderrealty.com, MySQL db homeleaderrealty_bookkeeper, MySQL 8.0.46, binlog off):
the triggers trg_transactions_audit_update, trg_transactions_audit_delete and trg_users_bump_user_accountant
were re-created 2026-10-15 02:05 (database restore) with DEFINER 'homeleaderrealty'@'localhost', which did not
exist. Result: every UPDATE/DELETE on transactions and every UPDATE on users failed with ER_NO_SUCH_USER.
In chat it showed as "I ran into a technical issue updating Ref #NNN" (AI tool "Transactions - Update");
IncrementMessageCount (UPDATE users) failed silently through its error output.

The n8n node code was NOT the cause. FIXED 2026-12-08 18:13 UTC (Shahab said yes): the three triggers were
dropped and re-created with the same body, DEFINER now homeleaderrealty_bookkeeper@127.0.0.1; a rolled-back
test UPDATE on transactions and users passed. Ran through the n8n workflow "FIX bookkeeper transactions trigger
definer (Claude 2026-12-08)" (id lCCeyI57yu5du590), now ARCHIVED (kept for the record). Same SQL in
va-mobile/sql/2026-12-08_fix_trigger_definers.sql (commit 92914a4 on main).

**Why:** after any future restore of this DB, triggers keep the restoring account as DEFINER; check
information_schema.TRIGGERS.DEFINER first when updates fail with ER_NO_SUCH_USER.
**How to apply:** n8n REST login works with Shahab's account (credentials are never stored here); read
execution data via /rest/executions/{id} (flatted format). Running DDL on the prod DB needs Shahab's explicit
yes in the session (the auto-mode classifier blocks it otherwise). Related: [[mobile-system-to-be-replaced]].
