---
name: targeted-testing-only
description: "⚠️ Owner 2026-12-04 + 2026-12-21: on this computer NO broad or full test runs at all; only a targeted test of the exact change, and only when truly needed (emergency). No CI exists."
metadata:
  node_type: memory
  type: feedback
  originSessionId: a39d08fe-a152-4edc-b2d4-ed55d455dc47
  modified: 2026-12-12T18:34:17.899Z
---

Owner (Shahab), 2026-12-04: «اگر چیز جدیدی تغییر دادیم حتماً به تست نیاز داره، فقط همون رو تست می‌کنیم.
در غیر این صورت زمان رو برای اجرای همه‌ی تست‌ها هدر نده».

**Why:** a full local run of the 5,600-test suite took about an hour per round on this Windows machine
(12 chunks, memory and time limits), and it was the main reason the privacy fix felt slow.

Owner, 2026-12-21, after a run of a whole test group (1,644 tests, about 3 minutes and a lot of memory):
«دیگه تست کامل نگیر روی این کامپیوتر فقط موردی اجازه داری اونم تنها در صورت اضطرار».

**How to apply:**
- 2026-12-21 rule, stricter than the ones below: never run a broad group (a --filter that spans folders such as
  'Voice|Cheque|...', a whole folder, or the suite) on this machine. Run only the one or two test files of the exact
  behaviour changed, and only when the change could break something that matters (an emergency check), not by habit.
  Checking whether an old failure predates a change is done by reading git history, not by running tests.
- For each change: write or update the tests of exactly that behaviour, run them and the existing
  test files of the code touched (e.g. one folder), and, if it shows in the UI, one targeted browser
  check through ego ([[test-via-ego-shahab]]). Nothing more.
- Never run the whole suite locally, and never tell an agent to.
- No CI any more: owner 2026-12-12 «از تست گیتهاب نمیخوام استفاده کنم. پول هم نمیدم».
  GitHub Actions jobs had stopped starting (billing) since about 2026-12-08, and the `Tests`
  workflow (`.github/workflows/tests.yml`) is now disabled on GitHub. Nothing runs the full suite,
  so the targeted local tests above are the only check: run them before every deploy. Do not
  re-enable Actions or propose paying for it ([[dashboard-ci-billing-blocked]]).

Related: [[no-review-gate]], [[deploy-permission-shahab]].
