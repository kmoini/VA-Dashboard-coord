---
name: ai-instructions-store
description: "Dashboard AI prompts moved from PHP heredocs to a versioned, platform-admin-managed store (/admin/ai-instructions); built on dev 2026-07-24, UNCOMMITTED, awaiting Amin's test"
metadata: 
  node_type: memory
  type: project
  originSessionId: 994050b9-7c30-4e43-a31a-c7d8e83a1c3b
---

**AI Instructions store (dashboard) — ON MAIN since 2026-07-25 (a4891b1), staging (pr) has the dev twin; production deploy still owed (migrate + npm build + optimize:clear).**

⚠ Access is **platform_admin ONLY** (cp-163 security fix made super_admin firm-scoped): firm owners get 403 on /admin/ai-instructions. Test with a platform_admin user (same tier as /admin/monitoring; `php artisan` has a PlatformAdmin command for minting one).

Merge 2026-07-25 (dev ⇄ main cp117-180): the 5 conflicted AI services kept MAIN's newer prompt texts; templates re-extracted from main. Catalog now 26 keys incl. `document-extraction.context.{owner,companies,bank-accounts,counterparties}` (the client-context dynamic tail became fragments), `document-classify.folder` (Document Hub classifier), and the 4 CallsAiForJson services are config-driven. Full-suite failures on Shahab's machine (83) are pre-existing on pure main (verified by checkout-and-run), NOT from the merge.

All 20 LLM instructions the dashboard sends (Gemini + Claude) now render through
`AiPromptRegistry::render($key, $vars)` instead of PHP heredocs:

- Catalog (keys, type, used-in, placeholder contracts): `app/Services/AiPrompts/AiPromptCatalog.php`
- Shipped defaults (exact old heredocs, `{{placeholder}}` tokens): `resources/ai-prompts/{key}.txt`
- Registry: DB-active-version first with **stale-on-error caching** (content cached forever + 1h freshness marker; DB down after expiry → keeps serving last-known-good; publish primes cache post-commit so flips are atomic); cold cache + dead DB → shipped file; unknown `{{tokens}}` stripped + logged. Owner explicitly rejected file-as-source-of-truth (Railway ephemeral disk + multi-instance)
- Versioning: edit publishes next version + activates; FIRST edit auto-captures shipped default as v1; restore/reset append a NEW version (linear history, `restored_from_version`); required placeholders can't be removed (server-validated)
- Admin UI `/admin/ai-instructions` (Inertia pages `Admin/AiInstructions/{Index,Edit}.jsx`), sidebar "AI Instructions", gated by `platform.admin` middleware (scope=platform only; firm admins 403). New shared prop `auth.isPlatformAdmin`
- Audit: activity_logs entity_type `AiPrompt`, actions `updated`/`reverted` (entity_type widened by migration `2026_07_24_000002` — superset; actions untouched)
- Tests: `tests/Feature/Admin/AiInstructionsTest.php` (18) incl. catalog⟷template sync invariants
- Full doc + Amin's manual test guide: repo `docs/ai-instructions-admin.md`

**Why:** owner wants platform admin to have full control of every production prompt with revision/rollback, and dynamic injection points visible as placeholders.

**How to apply:** never add a prompt as a heredoc again — catalog entry + `resources/ai-prompts/{key}.txt` + `render()` at the call site (the sync test enforces it). Deploy owes: `migrate --force` (verify live `chk_activity_logs_entity_type` values FIRST, see [[activity-log-entity-type-trap]]) + `npm run build` + `optimize:clear`.

**Refinement workflow (2026-07-25, owner-mandated):** every prompt edit MUST record its reason — UI change-note is REQUIRED; from code, refinements ship as template-file edit + a **publish-migration** (pattern: `2026_07_25_100000_publish_refined_extraction_prompts.php`) so `migrate` versions them with the reason. READ the latest live (online-edited) text via `php artisan ai:prompts-export <key>` (no API/DB access needed — user runs it on the server and pastes). Matching layer: `VendorMatch::similar` is now human-like (case/spacing/typos ≥82%/acronyms like BBMS/HLRI + aliases) — it gates ClientRegistryMatcher corporation/bank verification; inter-company docs (two owner identities, both certain) now yield TWO records (expense+revenue) per the companies fragment rule. People tab (partners/stakeholders) is deliberately NOT in owner_names (a partner can be the counterparty).

Env gotchas found on Shahab's machine (pre-existing, not this feature): `storage/framework/views` was missing (view tests die with "Please provide a valid cache path"); `.env` has empty `ANTHROPIC_API_KEY` so 21 Vendors/Intelligence tests fail environmentally; `node_modules` lacked `pdfjs-dist` until `npm install`.
