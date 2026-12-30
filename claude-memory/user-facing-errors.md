---
name: user-facing-errors
description: "Owner rule: users never see a stack trace, raw error, exception text, provider name (Gemini) or setup text; they see a plain sentence + a predefined error code + a timestamp they can give support."
metadata:
  node_type: memory
  type: feedback
  originSessionId: b2ccd249-2ede-461d-a07c-dffa1e65accc
  modified: 2026-12-05T23:26:04.349Z
---

Owner (Shahab), 2026-12-05, during the December re-run:
- «Gemini is not configured این رو کاربر نباید ببینه.»
- «هیچ جا کاربر نباید stacktrace یا ارور خام ببینه. کاربر ارور ساده ببینه با یه کد خطا. خطاها قبلاً تعریف شده باشه که اگه درخواست پشتیبانی دادن با کد بتونیم بفهمیمش. تایم استامپ هم ببینن بتونن بدن به ما.»

**Why:** raw errors confuse users and leak internals (vendor, file paths, keys); a predefined code plus a timestamp lets support find the exact case in the logs without asking the user to describe it.

**How to apply (every screen a firm user or portal user can see, web and JSON):**
- Show: one plain sentence (in the user's language) + an error code from a predefined catalog + the timestamp (and the request id the logs already carry: `bootstrap/app.php` adds `request_id` to exception context).
- The catalog defines each code: meaning, likely cause, what support does. Support looks the code + timestamp up in the logs.
- Never show: stack traces, exception class or message, file paths, SQL, `$e->getMessage()`, env names, the AI provider's name (say "AI"), or a wrong reason (e.g. "No speech was detected" when transcription failed, LOC-29).
- Raw details go to the log only, keyed by the same code and request id.
- Operator-only platform-admin pages may show technical detail and the provider name.
- No such catalog existed on 2026-12-05 (only Stripe/SameBooks-specific codes; Inertia error pages 403/404/500 exist). Treat a raw error on a user screen as a defect in every test.

Related: [[gemini-model-policy]], [[global-ai-assistant-agent]].
