---
name: dashboard-ci-billing-blocked
description: "⚠️ Owner decision 2026-12-12: NO GitHub Actions CI and no paying for it; the VA-Dashboard `Tests` workflow is disabled; targeted local tests are the only check"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 8a30220f-488f-49ed-a047-a36f1deb41bc
  modified: 2026-12-12T18:35:08.817Z
---

Owner (Shahab), 2026-12-12: «از تست گیتهاب نمیخوام استفاده کنم. پول هم نمیدم.» (I don't want to use the GitHub tests, and I won't pay.)

Context: from about 2026-12-08 every VA-Dashboard Actions run failed in 2-4 s with "The job was not started because recent account payments have failed or your spending limit needs to be increased" (billing on shahabarvin). On 2026-12-12 the `Tests` workflow (id 322697466, `.github/workflows/tests.yml`) was disabled with `gh workflow disable`; `gh workflow enable 322697466 -R shahabarvin/VA-Dashboard` turns it back on.

**Why:** the owner does not want to pay for GitHub Actions.

**How to apply:** never re-enable Actions, propose paying, or wait for CI. Before each deploy, run the targeted local tests of the change ([[targeted-testing-only]]) and say which ones ran. Nothing runs the full suite any more.
