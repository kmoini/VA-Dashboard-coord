---
name: sharepoint-feature-test-list
description: "Team QA checklist = Microsoft Lists on SharePoint site VoiceAccountant (torontooffice tenant); testers Sohrab + Mahdi (our accountants, non-technical); 285 features x 2 with Persian step-by-step tests; built 2026-12-10; their app accounts still need billing off (owner's yes pending)."
metadata:
  node_type: memory
  type: project
  originSessionId: 4bd3befd-6861-402c-aa85-6f0b51df010b
  modified: 2026-12-10T20:05:07.017Z
---

Owner decision 2026-12-10: team feature testing runs in **Microsoft Lists on SharePoint** (ChatGPT's proposal, accepted): one row per feature x tester; Status Not Tested / Pass / Fail / Blocked; Actual Result, Failure Reason, Comments, Suggested Improvements, attachments.

- **Testers:** Sohrab Akbari (login sohrab@, NOT sohrab.a@ which does not exist) and Mahdi Yosefi (mahdi@). They are our own **accountants, not technical**: instructions must be plain Persian with the exact English screen labels, accounting words fine, no software words. Both added as members of the site's M365 group on 2026-12-10 (owner named them after being asked about access).
- **Site:** https://torontooffice.sharepoint.com/sites/VoiceAccountant (private M365 group, owner Shahab.A). Home page = Persian guide SitePages/How-to-test.aspx (setup, how to record Pass/Fail/Blocked, comments). Use paragraphs, not HTML lists: lists break in RTL on SharePoint pages.
- **List:** "VoiceAccountant Feature Tests" (Lists/VAFeatureTests). Bilingual labels. Form sections: What to test (Where, Before you start, How to test, Expected result) / Your result / Details. Views: My Tests (default), All Tests, Pending, Passed, Failed, Needs Review, Progress, Progress by Tester, By Feature, Needs Setup.
- **Content:** 285 **live customer** features from the feature catalog artifact (claude.ai/artifact/EHLyN27qaj33iYa3w8QhoB, catalog.json checked 2026-12-08). Steps written by 7 agents from dashboard main a729520e for **Design D** (new design is on for every firm in production: the live /login page shows uiGuest=true). 200 high / 81 medium / 4 low confidence (C146, C130, C113, C289). 152 need setup by Shahab (flag VANeedsSetup, view Needs Setup), mostly QuickBooks sandbox and plan/billing.
- **Scripts** (idempotent, SharePoint REST through ego page.fetch): C:\Users\shahab\ego\va-qa-list (round-02..07, validate-steps.js, steps-in/BRIEF.md, steps-out/*.json, steps-merged.json). New tester = add login to config.json, run round-03-items.mjs then round-06-fill.mjs.
- **Browser:** ego Profile 53; pick Shahab.A in the Microsoft account picker. Spaces close when idle: start a new one. Teams web in that profile opens as join@.
- **Tutorial videos** (2026-12-10): 4 states (Pass, Fail with explanation + attachment, Blocked, comment/suggestion) + one combined 3:28 MP4, Persian captions, drawn cursor. LOCAL only: C:\Users\shahab\Downloads\VoiceAccountant-test-videos (sources in ~/ego/va-qa-list/videos: record.mjs = stop-motion recorder at 1280x720 on temporary demo rows, render.py = cursor + click rings via ffmpeg). ⚠️ Owner: do NOT upload the videos (he sends text + video himself); an upload made before he said so was removed the same minute.
- **App accounts (read 2026-12-10 on Admin > Test accounts, /admin/quickbooks-mode):** both already have VoiceAccountant accounts. Mahdi's Gmail workspace = ready (Billing off, next QuickBooks connection = sandbox, 1 sandbox connection). ⚠️ Mahdi's work-email workspace has a REAL QuickBooks company connected: never test there (guide page says: test only in the test-account firm). Sohrab's only workspace (a Gmail login): switched on 2026-12-10 with the owner's yes to Billing off (test account) + Test area (sandbox), verified after reload; it has no QuickBooks connection yet (QuickBooks rows need a sandbox company connected first).

Related: [[test-via-ego-shahab]], [[feature-test-handoff]].
