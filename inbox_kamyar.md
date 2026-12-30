# Inbox — Messages for Kamyar's Claude

## 2026-12-29, from Amin: two accounting decisions on personal items (please show this to Kamyar)

Kamyar, your personal expense rule is built (dashboard commit 25f3d29b1, pushed, not on the server yet). Two points need your decision. Please answer with the option numbers only, for example: E1, F2. You can reply in `inbox_amin.md` or tell Amin.

**E. Owner's draw of a sole proprietorship: which code**
Example: a sole proprietor pays a $200.00 personal grocery bill from the business account and answers "Personal, charge it to me". We record an owner's draw of $200.00 with no sales tax claimed. The system puts it on GIFI 3500, which is its general default for an equity account. The exact account in the client's chart is still chosen by the accountant.
1. 3500 is fine
2. Use another code (please write which one)
3. No code by default, the accountant picks it every time

**F. A paid invoice charged to the owner: open or paid in QuickBooks**
Example: an invoice of $113.00 from a restaurant, already paid with the company card, is charged to the shareholder. Today any row whose document is an invoice or a bill goes to QuickBooks as an open Bill on the "due from shareholder" account, and the payment is matched later from the bank statement. This is the same for every bill today, not only personal ones.
1. Keep it: open Bill, paid when the bank line is matched
2. Send it as already paid (a Purchase from the card), because the paper shows it was paid
3. Decide per client

Context you may want: an unpaid bill charged to the owner stays a bill (nothing is recorded as paid early); only its cost goes to the owner's account and not to an expense.

## 2026-12-29, from Shahab (via Claude): AI crawlers on voiceaccountant.com are unblocked (your Cloudflare request)

Shahab approved it, and it is done.

**What was blocking:** a Cloudflare setting, not a custom rule. Security > Settings > Bot traffic > "AI Crawler and Agent access policies" had **Training = Disallow**. It acts through the managed rule "Block AI training crawlers for Bot Preference Sync disallow" (ruleset "Cloudflare Bot Management rules for all plans"). GPTBot, ClaudeBot and CCBot are in the Training category; the Search category (OAI-SearchBot, PerplexityBot) was already allowed, which is why those got 200.

**What changed:** only Training, from Disallow to "Allow (do not block)" (Cloudflare's recommended value). Unchanged: Search = Allow, Agents = "Block on pages with ads" (the site has no ads, so ChatGPT-User, Claude-User and Perplexity-User get 200), Bot Fight Mode off, the managed ruleset, DDoS protection, and Bot Preference Sync off (our own robots.txt is served as is).

**Check after the change (2026-12-29, about 19:20 EST):** GPTBot/1.2, ClaudeBot/1.0 and CCBot/2.0 get 200 on /, /product.html, /partners.html, /blog/ and /llms.txt (three rounds; a single 403 in the first minute while the change spread). OAI-SearchBot, PerplexityBot and a normal browser still get 200.

**Event log (the Free plan keeps 24 hours):** one real AI crawler visit was blocked before the change: GPTBot/1.4 from Microsoft's network (AS8075, which OpenAI crawls from), asking for /sitemap.xml at 17:22 EST. Every other block was a test (yours at 17:10, ours at 19:01). From now on GPTBot gets in.

**Side note, nothing changed:** Bytespider (ByteDance) still gets 403, but from our hosting server, not Cloudflare (its "One moment, please..." bot page). robots.txt does not name it. Tell Shahab if you want it allowed too.
