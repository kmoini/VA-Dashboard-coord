---
name: cpa-contacts-fub-tag
description: "Every CPA outreach contact goes into Follow Up Boss with the tag \"CPA\"; key is FUB_KEY in VA-Dashboard/.env; user asked 2026-12-11 \"from now on\""
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9d4a9c49-094d-48bf-874c-6d6541986b4d
  modified: 2026-12-11T14:41:36.371Z
---

Add every CPA outreach contact to Follow Up Boss with the tag `CPA`, from 2026-12-11 on. Applies to the big-firm partner list in `outreach/cpa-big-firms/contacts.csv` and any later CPA lists.

**Why:** Kamyar wants all outreach tracked in one CRM, as the family-office list already is (`outreach/family-offices/tracker.md` cites FUB record ids).

**How to apply:** The API key is the variable `FUB_KEY` in `d:\projects\VA-Dashboard\.env` (HTTP Basic auth, key as username, empty password, `https://api.followupboss.com/v1`). Read it in the shell, never print or commit it. Look people up first (`/people?email=` then `?name=`); for an existing person use `PUT /people/{id}?mergeTags=true`; for a new one `POST /people` with stage `Lead`, source `VoiceAccountant CPA Outreach`, tags `["CPA"]`. Do not tag on a name-only match to an unrelated person (Arthur Chan, EY, matched an Ontario realtor and was skipped). Record the FUB id in the tracker. 14 of the 15 big-firm contacts were added 2026-12-11. Related: [[feedback_outreach-needs-approval]].
