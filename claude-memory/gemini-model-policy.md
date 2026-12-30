---
name: gemini-model-policy
description: "Dashboard Gemini model policy: one PINNED Flash-Lite model (gemini-3.1-flash-lite) for every call, read from config; shuts down 2027-05-07, replacement gemini-3.5-flash-lite"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 5d408cdf-e88c-4be4-92ad-d32cb71a0734
  modified: 2026-11-25T19:41:19.924Z
---

One Flash-Lite model for ALL dashboard (va-dashboard2) Gemini calls, both
`services.gemini.model_extract` and `model_file`. Amin's single-model decision
(2026-07-06); `gemini-2.5-flash` is retired.

The model is **pinned**: `gemini-3.1-flash-lite` (config default). The
`gemini-flash-lite-latest` alias was dropped after it silently moved to a more
expensive model; it stays in `services.ai.model_policy` only so old ledger rows
don't read as drift.

**Why:** cheap, fast, enough for schema-locked extraction; pinning means the
price and behaviour only change when we choose.

**How to apply:**
- New code reads `config('services.gemini.model_extract'|'model_file')`, never a hard-coded name.
- `gemini-3.1-flash-lite` shuts down **2027-05-07** (Google deprecations page, read 2026-11-25). Replacement `gemini-3.5-flash-lite` costs more (in 0.30 / out 2.50 / cached 0.03 / audio 0.30 per 1M vs 0.25 / 1.50 / 0.025 / 0.50), about +39% per typical call. Moving needs a document-reading test first; plan it well before May 2027.
- `ai:prices-watch` (daily, built 2026-11-25) warns platform admins 90/60/30/14/7/3/1 days before shutdown and follows Google's price into ai_prices. See [[ai-credits-pricing]], [[gemini-billing-account]].
- Since 2026-11-26 the model is chosen on /admin/ai-models (DB, per feature); `.env` GEMINI_MODEL_* is only the fallback; AI_MODEL_POLICY removed. See [[ai-model-management-plan]].
- Prod `.env` can override the default: check `GEMINI_MODEL_*` there + `config:clear` if drift shows.

Related: [[document-ai-pipeline]], [[global-ai-assistant-agent]],
[[record-keeping-ai-voice-edit]], [[batch-upload-ai-tester-fixes]]
