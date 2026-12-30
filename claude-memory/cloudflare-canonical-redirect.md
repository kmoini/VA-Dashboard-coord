---
name: cloudflare-canonical-redirect
description: "Since 2026-12-21 a Cloudflare Redirect Rule 301s voiceaccountant.com and http:// to https://www.voiceaccountant.com (path + query kept); dashboard API writes are WAF-blocked, use the UI; Search Console validations started that day"
metadata:
  node_type: memory
  type: project
  originSessionId: 284712b2-76e5-4fd3-a85d-08e8fcf962e7
  modified: 2026-12-21T16:05:29.511Z
---

The marketing site's canonical host is `https://www.voiceaccountant.com` (every canonical tag, sitemap.xml, robots.txt). Since 2026-12-21 one Cloudflare Single Redirect on the zone voiceaccountant.com (Kamyar's Cloudflare account, ego Profile 54) enforces it:
- name "Canonical host: apex and http to https://www.voiceaccountant.com"
- match `(http.host eq "voiceaccountant.com") or (http.host eq "www.voiceaccountant.com" and not ssl)`
- dynamic target `concat("https://www.voiceaccountant.com", http.request.uri.path)`, 301, preserve query string on.
Tested that day: one hop, UTM and deck `?ref=` kept, storage. and my. untouched (for the site only apex and www are proxied; my., pr., cpanel. and the mail hosts are DNS-only).

**Why:** Search Console listed 55 "Alternate page with proper canonical tag" and 52 "Page with redirect", largely apex/http duplicates that returned 200. Kamyar asked for the rule, and the repo has no server config (no .htaccess, no PHP).

**How to apply:**
- Never add an origin redirect from www to the apex, nor links to the apex: it would loop or add hops. Change the rule in Cloudflare > Rules > Redirect Rules.
- Writes to the Cloudflare dashboard API with the cookie session (page.fetch PUT to the zone rulesets) are blocked by Cloudflare's WAF ("Attention Required"); reads work with header `x-cross-site-security: dash`. Make changes through the dashboard UI. An expired session needs "Continue as moinikamyar@gmail.com using Google" first.
- Search Console (Domain property sc-domain:voiceaccountant.com, owner moinikamyar, ego Profile 54): sitemap resubmitted and Validate Fix started 2026-12-21 for Alternate canonical, Page with redirect, Discovered, Crawled and (after the dashboard fix below) Duplicate. Left on purpose: noindex (intentional: old privacy/terms/delete-account folders and the franchisee placeholder) and the 404 on my./growth/admin (route sits behind the `growth_center` feature flag, off on prod, so 404 by design). Read the results around 2027-01-04. A "failed" on Page with redirect is expected: blog URLs without the trailing slash redirect by design.
- Dashboard (same day, Shahab's go so he could tell Kamyar "done"): `resources/views/app.blade.php` now prints `<link rel="canonical">` = APP_URL + request()->path(), so my./public/X names my./X (docroot = project folder makes every page answer under /public). Commit 28d274fcf on main, test tests/Feature/Seo/CanonicalLinkTest.php. Prod was 24 commits behind main (another session's voice work, NOT deployed, owner steps pending), so only this commit was cherry-picked on the server (705553293 on top of 7da33ff67; server git says "ahead 1, behind 25"). That is expected: the next webhook `git pull --rebase` drops the duplicate patch and lands exactly on origin/main. Verified live: /login and /public/login both name https://my.voiceaccountant.com/login.
- The rest of the "Alternate page" entries come from about 1,600 internal links ending in `index.html` (`../../blog/index.html` and similar, also in navlib.py and the blog generator). Harmless, since Google picks the canonical. Not changed.

Related: [[media-storage-r2]], [[marketing-site-suite]].
