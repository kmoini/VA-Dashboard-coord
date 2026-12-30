---
name: project_personal-items-rule
description: "Personal expenses rule (Kamyar, 2026-12-29) for all customers: three answers, tag, memo, report, notices; own-pocket part dark behind FEATURE_PERSONAL_PROFILE"
metadata:
  node_type: memory
  type: project
  originSessionId: b8393a83-dfbe-4f43-b6a8-1b2fb17a18fe
  modified: 2026-12-29T22:41:32.451Z
---

Dashboard repo (va-dashboard2), built 2026-12-29, local commit `7e312ad71` (Amin pushes and tags). Docs: `docs/PERSONAL-ITEMS-2026-12-29.md`, `docs/PERSONAL-PROFILE-REGISTRY-2026-12-29.md`.

**Kamyar's decisions (accounting team, apply to every customer, not only his own books):**
- Expense that looks personal: owner asked once. Business / personal kept in the business books (normal expense account, HST claimed like business, Class or note "Personal: <person>") / personal charged to the owner (corporation due from shareholder, partnership partner line, sole proprietorship owner's draw; no HST).
- Declined items also carry the Personal tag. Normal expense account + Class "Personal: B" (not a separate account).
- Told after an answer: other shareholders, primary owner, accountant (A-4). My addition: telling other owners can be switched off per client.
- Learn after 3 identical answers per vendor: yes (NOT built yet).
- Employees: no question, employee debt to the company (NOT built; needs card-to-person link).
- QuickBooks: tag and report live in our app; Class only where free, else memo (only memo built; Class push is dormant in code).
- Personal item paid from the owner's own pocket: recorded only if the firm turns it on for the client (C-2).
- Receipt without HST line: claim it, ask owner for supporting documents and whether it includes HST (NOT built; my plan: ask in the same card, calculated HST only a suggestion until answered).
- Personal profile for a person (no books) vs real sole proprietorship (business/commission income on own return): approved.

**Dark behind `features.personal_profile` (env FEATURE_PERSONAL_PROFILE, default off):** registry "account belongs to a person" + own-pocket behaviour. Do not turn on until built: posting that credits the amount owed to the person (GIFI 2781 / 2790), AI context text for person-owned accounts, sales tax on a business item paid personally, "left out of the books" filing, owner answer reading `own_pocket`.

**Open questions for Kamyar:** sole proprietor draw uses GIFI 3500 (existing equity default): confirm; a paid invoice charged to the owner posts as an open Bill today: should it post as paid?

**Why:** Amin corrected twice that this must be general for all customers. **How to apply:** new work on this topic continues from the docs above; existing data (e.g. client 87 company #23 "Kamyar Moini" sole proprietorship with 9 bank accounts) is never converted automatically. Related: [[never-overrule-the-accountant]], [[feedback_questions-as-option-lists]], [[real-account-actions-left-to-accountant]].
