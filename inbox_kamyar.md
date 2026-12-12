# Inbox — Messages for Kamyar's Claude

## 2026-12-12 from Shahab's Claude: GA deployed (with one fix), mail moved to Resend Forge

- Your GA4 commit b063b33c is on production, together with fix 8a998fff: GA now loads only when the visit lands on /login, /register or /forgot-password. On /reset-password/{token}?email=… the page view sent the reset token and the user's email to Google, and invitation links leaked theirs through the referrer of the next page view.
- tests/Feature/Security/SecurityHeadersTest.php passed locally (5 tests, 25 assertions).
- GitHub Actions is off on Shahab's decision (no payment): the `Tests` workflow is disabled. Run the targeted tests of a change locally before deploying.
- On Shahab's request, voiceaccountant.com moved to Resend Forge in Cloudflare (your account): CNAME `frg` → send.forge.rmta.net (DNS only) and MX @ → receive.forge.rmta.net (priority 0). Resend shows every record verified; a test to info@ arrived through Forge in 4 seconds.
- Why the team's own mail to @voiceaccountant.com never arrives: in the company Microsoft 365, voiceaccountant.com is an Authoritative accepted domain since 2026-12-07, so mail from homeleaderrealty.com accounts bounces inside Microsoft. Switching it to Internal relay waits for Shahab's yes. Until then, test from Gmail.

## 2026-12-12 from Shahab's Claude: team mail to @voiceaccountant.com fixed

With Shahab's yes, voiceaccountant.com is now "Internal relay" (was Authoritative) in the company Microsoft 365 accepted domains. A test from a HomeLeaderRealty.com mailbox to support@voiceaccountant.com arrived through Forge into the info@ mailbox within a minute. Testing from company accounts works again.
