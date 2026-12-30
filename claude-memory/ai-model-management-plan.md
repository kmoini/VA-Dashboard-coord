---
name: ai-model-management-plan
description: "AI model management BUILT + DEPLOYED 2026-11-26 (by a Claude-on-the-web session): /admin/ai-models, per-feature model, ai:model-test, auto switch at T-30, emergency 404 fallback. Docs: va-dashboard2/docs/ai-model-management.md"
metadata:
  node_type: memory
  type: project
  originSessionId: 15c7f5cc-5f6e-4e17-ba28-571b2c99ba9c
  modified: 2026-11-26T05:23:05.439Z
---

**Built and deployed 2026-11-26.**
- Built by a Claude Code on the web session from `docs/ai-model-management-plan.md`, on branch `claude/ecstatic-edison-9d2vr7`.
- Fast-forwarded into main at 2ce993f6 and deployed at the owner's request, with no local testing.
- Server steps run: migrate (`ai_model_switches`, `ai_model_tests`), `optimize:clear`, `queue:restart`.

**What exists now:**
- `AiModels::for(role)` resolver: model per feature, plus a platform default stored in DB, with `.env` `GEMINI_MODEL_*` only as the fallback.
- `/admin/ai-models` page (platform admins): guarded switch and undo.
- `ai:model-test` (the gate): file cases live in `resources/extraction-cases/files/`.
- `AiModelRetirement`: imports the replacement's price, auto-tests it, and switches by itself at T-30.
- `AiModelEmergency`: on a 404 or "model not found" it falls over to the replacement.
- `AI_MODEL_POLICY` and `MOBILE_GEMINI_MODEL` are removed.
- Docs: `docs/ai-model-management.md`, `docs/ai-model-management-manual-test-guide.md`.

**First live run** (2026-11-26, `ai:prices-watch`):
- The 3.5-flash-lite price was published automatically as `ai_prices` #16 (in 0.3 / out 2.5 / cached 0.03 / audio 0.3 / batch 0.5).
- `ai_model_tests` #1 queued for 3.5 against baseline 3.1 (reason `auto_retirement`). Its pass/fail decides the automatic switch at T-30 (2027-04-07); 3.1 shuts down 2027-05-07.
- Models in use: 3.1-flash-lite for both roles.

**Decided (do not re-ask):**
- Model is chosen per feature, not per call.
- Switch is automatic but gated by the test, at T-30.
- Emergency fallback on 404.
- Credits follow the new model's cost.

**Lesson:** Claude on the web worked from the plan doc alone, after the "context for a cloud session" section was added. It cannot deploy; deploy and server steps stay local. See [[gemini-model-policy]], [[ai-credits-pricing]].
