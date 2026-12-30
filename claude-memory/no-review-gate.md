---
name: no-review-gate
description: "⚠️ Owner 2026-12-04: Amin is NOT a reviewer or a gate. We close work ourselves: Claude decides engineering and V2 questions from the rules, the plan's decisions and the platform goal, tests itself (automated + ego browser), ships, and informs Amin through commit messages."
metadata:
  node_type: memory
  type: feedback
  originSessionId: a39d08fe-a152-4edc-b2d4-ed55d455dc47
  modified: 2026-12-04T18:32:01.921Z
---

Owner (Shahab), 2026-12-04: «امین قرار نیست بررسی کنه، خودمون می‌بندیم کار رو. اگه تستی لازمه خودت
با مرورگر می‌گیری. قوانین هم از قبل مشخصه، هدف پلتفرم هم مشخصه.» He asked why phase 2 of the
shared-knowledge plan needed Amin's yes; it was only for the engine's dry-run flag.

**Why:** waiting on a reviewer blocked work that the rules (CLAUDE.md files, the plan's decisions
D1-D25) and the platform goal already settle. Shahab is close to decision burnout and does not want
to route engineering questions either.

**How to apply:**
- Do not ask Amin (or Shahab) to approve engineering or Accounting V2 decisions. Decide from the
  rules and the recorded decisions; when a plan lists a recommendation, that is the decision; change
  it only with evidence from the code or a test, and write down why.
- Test it yourself: automated tests, plus a browser test by a background agent through ego-browser
  ([[test-via-ego-shahab]]). Then ship under [[deploy-permission-shahab]] and report in one line.
- Amin keeps changing the engine daily: start from the latest `main`
  ([[validate-against-origin-main]]), keep engine changes small and behind flags, and say in each
  commit message what changed in the engine, so he is informed without being asked.
- Still Shahab's: money, pricing, contracts and legal answers, telling customers, security keys and
  secrets, public release. Privacy breaches are never a question: [[privacy-between-parties-standard]].
- Recorded in the shared-knowledge plan as D25.
