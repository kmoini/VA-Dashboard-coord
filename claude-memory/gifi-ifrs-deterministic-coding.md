---
name: gifi-ifrs-deterministic-coding
description: How gifi_code AND ifrs_tag are assigned deterministically off account_type; the total-line trap + table-not-file gotcha
metadata: 
  node_type: memory
  type: project
  originSessionId: 994050b9-7c30-4e43-a31a-c7d8e83a1c3b
  modified: 2026-07-29T18:29:49.314Z
---

Dashboard codes `gifi_code` AND `ifrs_tag` DETERMINISTICALLY off the same `account_type` anchor so the three never conflict. Two parallel stacks:
- GIFI: `GifiMap` (class→default) + `GifiReference` (curated CRA codes+keywords, seeded into `gifi_codes` table) + `GifiResolver` (reads the TABLE). Manual/portal via `GifiAssigner` (+`GifiLearningService` learning).
- IFRS (Path A, 2026-07-30 @327a2e7): `ifrs_tag` is **DERIVED from the resolved GIFI code**, not keyword-matched. `IfrsResolver::resolve($accountType, $gifiCode)` → `GifiIfrsMap::forCode()` (670 codes → 115 real IFRS/IAS elements, in-memory) → `IfrsMap::defaultFor()` fallback. Guarantees ifrs_tag never contradicts gifi_code (one source of truth). `IfrsReference` (old keyword approach) was DELETED. Regenerate GifiIfrsMap with scratchpad/assemble-gifi-ifrs-map.php. Wired in `TransactionDraftValidator` + `ClientPortalController` (pass gifiCode); `TransactionsController::store` owes the same one-line change (was DuoSync-locked by Amin). Mobile intentionally NOT wired. **Path B (standalone international IFRS resolver, for non-Canada where GIFI doesn't apply) is a documented MUST-DO in va-dashboard2 CLAUDE.md.**

Matching (`VendorMatch::normalize`) is whole-token, NO stemming: keyword "subscription" ≠ category "Subscriptions". `category` is the STRONG signal; description is WEAK (a lone incidental word can't win). The AI first pass drives everything, so the extraction prompt (`document-extraction.extract`/`.batch`, in the AiPrompt DB store) uses a CONTROLLED category vocabulary aligned to the resolver keywords + an exact IFRS caption set (exact caption = kept verbatim).

**Two durable traps (both bit us on real invoices 2026-07-30):**
1. **Total-line trap:** the resolver scores a row's LABEL too, so making total/subtotal lines (8518 "Cost of sales", 8299, 8089, 1599, 2599, ...) keyword-LESS did NOT stop them — ifrs_tag "Cost of sales" matched 8518's label and beat the real 8360. Fix: `GifiResolver::candidates()` now EXCLUDES keyword-less rows entirely.
2. **Table-not-file:** `GifiResolver` reads the `gifi_codes` TABLE, not `GifiReference.php`. Editing keywords does NOTHING until a re-seed migration re-runs `updateOrInsert` from `GifiReference::all()`. IFRS has no table (edits are live). Also: existing transaction rows keep their extraction-time code — you must RE-UPLOAD/re-extract to see new coding; display never re-resolves.

Verified vs CRA: 9284 = "General and administrative expenses" (NOT waste); 9014 = "Garbage removal" is the real waste line. Don't hand-type GIFI codes from memory (caused the earlier 8520 bug). See [[gifi-code-learning]], docs/IFRS-AUTO-ASSIGNMENT.md, docs/TAX-CODE-AUTO-ASSIGNMENT.md. Committed to main @ 4eb9c30 (2026-07-30); prod owes `migrate --force` (re-seed + publish) + `optimize:clear`.
