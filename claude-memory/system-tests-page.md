---
name: system-tests-page
description: "Platform-admin System Tests page (/admin/system-tests, SMS delivery test) pushed a917119 on main, NOT deployed; Amin continuing; deploy needs optimize:clear (new routes)."
metadata: 
  node_type: memory
  type: project
  originSessionId: 229bb7e3-c242-44d3-bea4-eafae67b3c78
  modified: 2026-08-10T18:49:59.018Z
---

**System Tests page** (2026-08-10): platform-admin online diagnostics at `/admin/system-tests` (`platform.admin` middleware), reached via a "System Tests" button next to Monitoring/Telescope in the operator header (`OperatorShortcuts` in PlatformSwitcher.jsx). First test: SMS delivery — sends a real Twilio SMS to a typed E.164 number, then polls the Twilio message resource (2.5s interval, ~60s cap) to a final delivery status, showing Twilio's error code/message verbatim. Controller: `app/Http/Controllers/Admin/SystemTestsController.php`; page: `resources/js/Pages/Admin/SystemTests/Index.jsx`.

State: pushed to `main` as **a917119**, **NOT deployed** — Amin is continuing the work from here (plan: add more single + batch tests to this page). The commit also REMOVED the temporary `/temp/sms-test` route (verified working 2026-08-10, Twilio SMS from Laravel env creds confirmed end-to-end).

**How to apply:** when this deploys, prod needs `php artisan optimize:clear` (new routes → cached route table, see [[deploy-process]]); the webhook's own `npm run build` covers the JSX. Don't rebuild the SMS test as a temp route again — extend this page instead.
