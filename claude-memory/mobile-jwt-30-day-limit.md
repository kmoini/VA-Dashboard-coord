---
name: mobile-jwt-30-day-limit
description: "Mobile app user token 30-day limit, LIVE but switched off (MOBILE_JWT_ENFORCE_AGE); waiting on a log check before turning it on"
metadata:
  node_type: memory
  type: project
  originSessionId: c09e9811-9dad-44bf-9592-701772351c18
  modified: 2026-12-24T23:15:20.076Z
---

Owner decision 2026-12-24: the mobile app user's HS256 token (`mobile.jwt` middleware) gets a 30-day limit.
Commit f6e0cc471, tag checkpoint-750. Amin tested the app on production: it works.

- Tokens the dashboard mints (verify-email) carry iat + exp (30 days).
- `ValidateMobileJwt::tooOld` reads the age from iat or n8n's millisecond `timestamp`. A token older than 30 days is refused only when `MOBILE_JWT_ENFORCE_AGE=true`. Default is off: it is only logged. A token with no time is never refused.
- Most app tokens are minted by n8n, not by the dashboard.

**Why:** a security review found that app tokens never expired. Enforcing the limit blindly could lock out every app user if n8n tokens carry no time.

**How to apply:**
- Next step: Amin runs `grep "mobile.jwt" storage/logs/laravel.log | tail -20` on the server.
- "a token has no iat or timestamp" in the output: Shahab adds iat/exp to the n8n sign-in token first.
- Otherwise: set `MOBILE_JWT_ENFORCE_AGE=true` in `.env`, then run `php artisan config:clear`.
- The "AdminAiUsageController attachment presign" ticket was already fixed (platform admin session plus audit line, 2026-12-23).
- Still open from the security list: ReferralController signs in an inactive account; SameBooks does not check the role level; business invite uses unique:users,email.

Doc: va-dashboard2/docs/security/mobile-jwt-age.md. Related: [[team-access-owner-decisions]].
