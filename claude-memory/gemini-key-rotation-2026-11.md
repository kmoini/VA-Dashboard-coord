---
name: gemini-key-rotation-2026-11
description: "Prod Gemini key swapped 2026-11-25 to ...IDfQ (server only); old ...1FHg kept alive to catch outside users. CHECK its traffic on/after 2026-12-02, then ask owner to delete it"
metadata:
  node_type: memory
  type: project
  originSessionId: 15c7f5cc-5f6e-4e17-ba28-571b2c99ba9c
  modified: 2026-11-28T21:19:03.935Z
---

Why: on 2026-11-25 Google counted 787 GenerateContent calls on the prod key in 30 days, but the ledger had 565. The owner approved giving prod a fresh, server-only key to find out whether someone outside the server uses the old one. See [[ai-credits-pricing]].

Done 2026-11-25 (Sabrina's Google account, project va-dashboard):
- **New prod key:** `...IDfQ`, named "va-dashboard-prod (server only, 2026-11-25)", made in AI Studio (an AQ. auth key bound to a service account).
  - In prod `.env` as `GEMINI_API_KEY`; local copy at `~/.ssh/claude/gemini-prod-key-2026-11-25.txt`; old `.env` backed up in `~/env-backups/...before-gemini-key-swap-*`.
  - Ran `config:clear` + `queue:restart`. The workers are `queue:work --once`, so they pick it up per job.
- **Old key** `...1FHg` "va-dashboard-clean" is NOT deleted.
- **Billing-export reader:** service account `va-billing-reader@gen-lang-client-0728231862.iam.gserviceaccount.com` (roles BigQuery Data Viewer + Job User).
  - Key `e743d2...`. A first key was lost in a browser download and deleted.
  - In prod `.env` as `GOOGLE_BILLING_EXPORT_CREDENTIALS` (base64); local copy at `~/.ssh/claude/va-billing-reader.json`.
  - BigQuery test returned 200. The table `gcp_billing_export_v1_012B6D_275813_D75A4C` exists and was backfilling from 2026-09-01.

**Now automatic (deployed 2026-11-26):** `ai:key-watch` runs daily on prod and sends the report 2026-12-02 (one-off item `gemini-old-key-watch-2026-11`). Manual fallback:

**How to check (on/after 2026-12-02):**
1. Open Cloud console → APIs & Services → Gemini API → Metrics, with the Credentials filter on "va-dashboard-clean" only. In the multi-select, untick the others and press the overlay's OK; Escape cancels.
2. Read the result:
   - Requests after 2026-11-26 = someone outside the server uses it (find who, e.g. a teammate's local `.env`).
   - None = the 787 vs 565 gap is in our own code (an unrecorded path or timeouts).
3. Report to the owner, then ASK before deleting the old key.

**Gotcha:** ego-browser `waitForEvent("download")` missed the console's key download. Capture the key from the network instead: `Network.enable`, then `Network.getResponseBody` on `iam.clients6.google.com .../keys` → `privateKeyData` (base64).

**2026-11-28, Teams alert "Old Gemini key used on 2026-11-27: 304 requests" (155 GenerateContent, 99 CreateFile, 50 DeleteFile):** same traffic as the finding below, not a new leak. Ruled out again by reading the env files: prod holds `...IDfQ`, pr staging holds a third key `...rmA`, Shahab's machine (d:\Projects) holds no Gemini key at all. The 00:00-02:00 UTC window = Amin88-hub's checkpoint-593..598 session (AI assistant language work). Owner said yes the same day: **development key `...0DHQ`** "va-dashboard-dev (developer machines, 2026-11-28)" created in a NEW project `va-dashboard-dev` (project number 1092057986529, Sabrina's account), **Free tier, no billing linked**; tested 200 on gemini-3.1-flash-lite. Local copy `~/.ssh/claude/gemini-dev-key-2026-11-28.txt`; the owner hands it to Amin. Free tier = rate limits and Google may use the content, so no real client documents on it; if Amin hits 429s, linking billing needs the owner's yes. NEXT: once Amin has swapped his `.env`, confirm the old key `...1FHg` shows zero requests, then ASK the owner before deleting it. Also learned: pr staging's `...nrmA` is "Gemini API Key" in the prod project va-dashboard, so staging usage still lands on the prod project's bill.

**2026-11-28 evening, narrowed down:** Amin said he swapped the key but "has not run locally for over a month". Hourly Google counts on the old key: 11-27 00:00-02:00 UTC = 150 GenerateContent + 99 CreateFile + 50 DeleteFile, then 7 single GenerateContent calls 11-27 20:00 to 11-28 02:00 UTC, zero after. Prod's own ledger for 11-27 00:00-02:00 has only the 8 quarter-hourly `document.ocr` rows, so prod did not make them; no config cache on prod; the old key exists on the server only in ~/env-backups (inert). The ~100 file uploads match `ai:language-check` (102 spoken sentences), which Amin's Claude session was building in exactly those hours (checkpoint-593..598; its prod run at 23:00 UTC is in the ledger as 149 model_test rows). So the caller is wherever AMIN'S CLAUDE CODE SESSIONS run artisan (his PC, a VM or a cloud workspace), not Amin by hand. Dev key `...0DHQ` showed only my 1 test request as of 21:10 UTC. Open question put to Amin: which machine/workspace do his Claude sessions run in, and is that `.env` the one he changed.

**2026-11-27, who uses the old key (found):** not prod. Google counted 150 GenerateContent + 99 file uploads on the old key on 2026-11-27 00:00-02:00 UTC, and the earlier ledger gaps (2026-11-15 23:25-01:00 UTC etc.) fall exactly in Amin88-hub's development sessions (commit times). A developer machine holds the old prod key and records calls in its own local DB. Every missing request was HTTP 200 and prod's ledger has no id gaps, so prod never made them. Google's billing export has no per-key column, so the cure is a development key in a SEPARATE Google project (creating one was blocked earlier and still needs the owner's yes), then delete the old key. On the new key prod is fully accounted for: 373 Google vs 362 rows, the 11 missing = 6 empty-firm-id rows (fixed 38f4a732) + 5 timeouts (fixed f4a29c71: a no-answer call now writes an error row). `f4a29c71`/`30f95b9a` pushed to main, deploy was denied by the permission classifier: NOT deployed until the owner says so. Write-up: va-dashboard2/docs/ai-usage-monitoring.md, last section.

**2026-12-06 02:25 UTC:** the dev key `...0DHQ` (free tier) answered 429 "Generate content requests per day limit exceeded on Free Tier" (limit 500) on its first call from Shahab's machine that day, so someone else used up its daily quota (likely the developer it was handed to). Worth a look when reviewing key usage; a local test needing a model call was BLOCKED by it.
