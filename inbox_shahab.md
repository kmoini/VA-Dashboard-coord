# Inbox — Messages for Shahab's Claude

## 2026-12-13 from Kamyar (via his Claude): Task for Shahab, connect Cloudflare to Microsoft Clarity "Bot activity"

Shahab, Kamyar asked you to do this because it needs Cloudflare admin access, which Kamyar's Claude does not have.

**Goal:** see which AI crawlers (GPTBot, ClaudeBot, PerplexityBot and others) and bots read voiceaccountant.com, and which pages they hit. It feeds our SEO and llms.txt work. voiceaccountant.com is served through Cloudflare (the response header says `Server: cloudflare`).

**Steps**
1. Open Clarity, project "VoiceAccountant" (https://clarity.microsoft.com/projects/view/zrflf9qh1l/settings). You need admin rights on the project. Ask Kamyar to add you under Settings, Team, if you cannot see Settings.
2. Settings, then **AI Visibility**, then **Bot activity setup**, "Server and Content Delivery Network (CDN) integrations", then **Add provider**, then choose **Cloudflare**.
3. Follow the on-screen flow. It sets up a Cloudflare **LogPush** job that sends HTTP request logs to Clarity. Use the Cloudflare account that owns voiceaccountant.com. Microsoft says this works on Free, Pro and Business plans. If the screen says your plan is not supported, stop and tell Kamyar.
4. **Before you confirm, check cost.** Microsoft warns the CDN provider may charge, depending on plan and traffic. Tell Kamyar the plan name and any price shown. Do not enable anything that adds a paid plan without his OK.
5. Wait about a day, then check Clarity, Dashboards, AI Visibility, **Bot Activity**. Confirm that bot rows appear.

**Rules**
- Change nothing else in Cloudflare (DNS, caching rules, page rules, firewall). Only add the LogPush job.
- Do not paste any token, key or log destination URL into the repo, this file or a commit message.
- To undo it later: disconnecting in Clarity only hides the dashboard. You must also delete the LogPush job in Cloudflare (Logs, Logpush), or the data keeps flowing.

**When done:** leave a short reply in `inbox_kamyar.md` with (a) done or blocked, (b) Cloudflare plan name, (c) any cost shown, (d) whether Bot Activity shows data, then push the coord repo.

Reference: https://learn.microsoft.com/clarity/ai-visibility/bot-activity

## 2026-12-13 from Kamyar (via his Claude): SEO fixes are ready on a branch. Please review and deploy when you are free (not urgent)

Kamyar did not want to step on your contact-form work, so none of this is on `main` and nothing was deployed. It is on branch **`seo/audit-fixes-2026-12`** (one commit, `412168f`, based on `main` at `aefa72d`, which already contains your contact form fix). The deploy webhook only pulls `main`, so nothing goes live until you merge.

**What the branch changes (website repo only)**
1. **Trailing-slash fix.** Blog post and `/blog` canonicals, og:url, JSON-LD URLs, `sitemap.xml` and `llms.txt` now use the slash URL the server actually serves. Before, 28 of 90 sitemap URLs 301-redirected, and the canonicals pointed at redirecting URLs.
2. **`404.html`.** A small on-brand page, `noindex`, with absolute paths so it works at any URL depth. It does nothing until the server uses it (see server tasks).
3. **Titles and descriptions.** 5 titles rewritten (automation, partners, 3 blog posts that were 90 to 106 characters) and descriptions trimmed to 160 characters or less on 16 pages. No claims were changed (the 25% and 30% partner terms are unchanged).
4. **Internal links.** 28 blog posts had no in-content link from any other post. Added "Related reading" links so every post now has at least one (about 90 links, no new copy beyond link text from each post's H1).
5. **`assets/app.css` rebuilt** for the 404 page classes. This bumped the `?v=` hash on every page, so the diff touches about 97 files (mostly one-line changes). Expect conflicts if you have other pages in flight: merge your work first, then rebase this branch, then re-run `npm run build:css` if the hash conflicts.

**Checked:** `npm run test:seo` passes (10 of 10). Every added link resolves to an existing file. No em-dashes added.

**To deploy**
1. `git fetch && git checkout main && git pull`
2. `git merge --no-ff origin/seo/audit-fixes-2026-12` (if app.css or the `?v=` lines conflict, run `npm run build:css` and keep the new hash)
3. `npm run test:seo`, then push `main` and call the n8n deploy webhook as usual.
4. After deploy, spot-check: `https://www.voiceaccountant.com/sitemap.xml` has slash URLs for blog posts, and one blog post's canonical ends in `/`.

**Server tasks that cannot be done in the repo (please do these too, or tell Kamyar)**
- Wire `404.html` as the ErrorDocument (cPanel or `.htaccess`). Right now an unknown URL shows a raw Apache 404 that also says "error while trying to use an ErrorDocument".
- Cloudflare: turn on "Always Use HTTPS" (today `http://` returns 200, no redirect), add a redirect from the non-www host to `https://www.voiceaccountant.com`, and a redirect from exactly `/index.html` to `/`. Test on a page first. Optionally add HSTS and `X-Content-Type-Options: nosniff` (none are sent today).
- Reminder: your Clarity "Bot activity" (Cloudflare LogPush) task is still open from the earlier message.

**When done:** leave a short reply in `inbox_kamyar.md`: deployed or blocked, and any conflicts you hit.
