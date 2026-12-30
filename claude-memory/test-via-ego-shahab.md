---
name: test-via-ego-shahab
description: "Owner: Claude tests its own dashboard changes itself, through a background agent driving ego-browser with the Ego Lite profile «shahab»; local run before deploy, short live smoke test after."
metadata:
  node_type: memory
  type: feedback
  originSessionId: a39d08fe-a152-4edc-b2d4-ed55d455dc47
  modified: 2026-12-29T22:18:27.318Z
---

Owner (Shahab), 2026-12-04: «برای تست خودت روی حساب shahab به ego دسترسی داری. با همون بده ایجنت
بکگراند تست رو بگیره». It replaces waiting for a person's test before deploy (D25 in the shared-knowledge plan,
[[no-review-gate]]); the portal privacy fix (K0-5, K0-7) was the first case.

**Why:** waiting for a person to test blocks fixes; the owner has an Ego Lite profile signed in as
himself for exactly this.

**How to apply:**
- A change that needs a browser test is tested by a background agent with ego-browser
  (`ego-browser skill` first; the owner explicitly asked for profile «shahab», so selecting it is
  allowed: `help("profiles")`).
- Profile «shahab» is the Ego Lite profile named "Shahab Arvin" (id "Profile 65" on 2026-12-10). It is signed
  in to Outlook (Shahab's Home Leader mailbox, address shahab.a@ with a dot) and, since 2026-12-10, to
  n8n.homeleaderrealty.com (Shahab signed in for the CPA outreach click alert).
- Before deploy: run the dashboard locally ([[local-dev-run-windows]]), after checking that `.env`
  points at the local database (Laragon Postgres `va_dashboard`), with mail sent to the log, a cap of
  a few model calls, seeded test users only, and every process stopped afterwards (no `public/hot`
  left behind).
- After deploy: a short read-only smoke test on my.voiceaccountant.com as Shahab. Never sign in as a
  real customer; never change customer data.
- A manual test guide is still written into `docs/`, for the record.
- Owner 2026-12-04: Amin changes the UI often (a new design behind a switch). If a browser check hits a
  dead end in the UI, do not debug the UI: test that behaviour through the API (fetch from a signed-in
  page, or the JSON endpoints), mark the UI part "postponed: UI in change", and move on.
- Known state (2026-12-04): the profile is Ego «Profile 53». On the live site it sits inside an
  operator impersonation of Shahab's demo accountant firm (1 client, no files, no QuickBooks
  connection), so a live smoke test there only covers single-client paths. Cover multi-client,
  files, threads and connections in the local run (seed a firm with two clients). The local `.env`
  is production-shaped: override APP_ENV, DB_PORT=5432, DB_USERNAME=postgres,
  SESSION_SECURE_COOKIE=false, FILESYSTEM_DISK=local per process, never edit the file. Laragon is on
  D: (`D:/laragon/...`). The profile autofills a real work email on /login: clear the field first.
- Known state (2026-12-15, ran team test C001-10 live): the profile opens on Shahab's own operator firm,
  which has NO clients (Billing off). The test firm for live team tests = "Shahab Arvin's Firm" of the
  +1004 test login (user id 24, Billing off, client "Acme Coffee Shop (Demo)" id 39), entered with the
  top-bar chip "Select firm / client" > Firms > "View as" (the chip shows from 640 px wide only). Press
  "Exit impersonation" afterwards so the profile is back on its own session. Phone-size runs:
  [[ego-phone-emulation-gotchas]].

- Known state (2026-12-29): Profile 65 was signed in to my.voiceaccountant.com as a PERSONAL CLIENT account (user 61
  "Shahab Arvin", client 93, not platform admin, no "Select firm / client" chip), so firm entries answer 403 and a
  live UI smoke test of a firm's records is impossible there. Do not log the owner out to switch accounts. Fallback
  used: verify the data over SSH (the preview JSON built server-side) and let the owner see the screen himself.

Related: [[wait-for-user-test-before-deploy]], [[privacy-between-parties-standard]],
[[deploy-permission-shahab]].
