---
name: qa-two-roles-ego
description: "QA tests that need accountant AND client portal at once: ego blocks cookie reads, so sign the second role in outside the browser (HTTP), password only in the env of one command"
metadata:
  node_type: memory
  type: reference
  originSessionId: b687252b-dc17-455c-9162-ae7aa83e7eb5
  modified: 2026-12-17T02:18:58.260Z
---

One ego profile = one cookie jar = one Laravel session per host. Swapping sessions by reading/renaming cookies is blocked
("Reading cookies is not allowed", flag `ego://flags/#allow-ego-node-cdp-cookie-reads`): do not enable or bypass it.
A trailing-dot host (`my.voiceaccountant.com.`) fails TLS (ERR_CERT_COMMON_NAME_INVALID). Platform "View as" is for platform admins only.

What worked (QA run qbo-local, 2026-12-17): keep the accountant (qa-a-admin) in the browser and drive the client portal user
(qa-a-portal, client 101) from a plain Node script:
- GET /login, then POST /login as JSON with the `XSRF-TOKEN` cookie decoded into `X-XSRF-TOKEN` (cookies kept in memory, redirect manual); no 2FA on these accounts.
- Pages: GET the HTML and read `data-page` (Inertia props: can, cheques, accounts); JSON endpoints with `Accept: application/json` (e.g. /notifications/recent for the bell).
- The password goes only into the environment of that one command (read from the owner's chat message), never into a file, log, commit or screenshot name; rec.py refuses a 20-char mixed token.
- For a screenshot of the client's own screen: serve the fetched page on 127.0.0.1 with `/build/*` passed through from the site, open it in ego, stop the server after.
- Notification times on the server run ~35 s behind this PC's clock (not a bug).

**Why:** the owner gave the portal password for the 5 client-role cheque tests; the admin password was not available, so logging out was not an option.
**How to apply:** any slice that names a "second account" test: do the client half over HTTP, the accountant half in the browser; say in the result that the client click was the same request the button sends.
