---
name: cloudflare-ai-crawler-block
description: "Since 2026-12-29 (Shahab's yes, Kamyar's request) Cloudflare lets AI training crawlers in: Training policy = Allow; it was Disallow, which 403'd GPTBot, ClaudeBot and CCBot although robots.txt welcomes them; never put it back without Shahab"
metadata:
  node_type: memory
  type: project
  originSessionId: a9ef0ea6-2d19-4b88-8431-00270fa7a841
  modified: 2026-12-30T00:24:30.379Z
---

**Done 2026-12-29** (Kamyar asked through the DuoSync inbox, Shahab said «اره درستش کن»). voiceaccountant.com's
robots.txt and llms.txt welcome AI crawlers, and AI/LLM referrals are part of the traffic plan, but Cloudflare
answered GPTBot, ClaudeBot and CCBot with 403.

**The cause:** zone voiceaccountant.com (Kamyar's Cloudflare account, Free plan, ego Profile 54) > Security >
Settings > Bot traffic > "AI Crawler and Agent access policies" had **Training = Disallow** (API field
`bot_management.ai_training = "disallow"`). It blocks through the managed rule "Block AI training crawlers for Bot
Preference Sync disallow" (ruleset "Cloudflare Bot Management rules for all plans", service "Managed rules" in
Security > Analytics > Events). Not a custom rule; the per-crawler switches in AI Crawl Control > Security showed
GPTBot, ClaudeBot and CCBot as not blocked, so they do not reveal this category policy.

**The change:** Training set to "Allow (do not block)" (Cloudflare's recommended value; API now `"disabled"`).
Left as they were: Search = Allow, Agents = "Block on pages with ads" (no ads on the site, so ChatGPT-User,
Claude-User and Perplexity-User get 200), Bot Fight Mode off, managed ruleset, DDoS, Bot Preference Sync off.

**Checked after the change:** GPTBot/1.2, ClaudeBot/1.0, CCBot/2.0 = 200 on /, /product.html, /partners.html,
/blog/, /llms.txt (one 403 in the first minute while the change spread). The event log (24 h on Free) held one
real visit blocked before: GPTBot/1.4 from AS8075 (Microsoft, OpenAI's crawler network) on /sitemap.xml.

**Not Cloudflare:** Bytespider still gets 403 from the hosting server (cPanel bot page "One moment, please...").
Not named in robots.txt; left alone, Kamyar told.

**How to apply:**
- Never set Training (or Search) back to Disallow/Block without Shahab: it would silently undo robots.txt and llms.txt.
- Reads work with page.fetch GET `/api/v4/zones/<zone>/bot_management` plus header `x-cross-site-security: dash`;
  POSTs (GraphQL security events, any write) are WAF-blocked, so read events in the UI (expand a row: ruleset,
  rule, user agent, ASN) and change settings in the UI. Dashboard routes: AI Crawl Control = `/<account>/<zone>/ai/...`
  (overview, metrics, security, signals = Preferences); the policies = `/security/settings?tabs=bot-traffic`.
- Kamyar was answered in `inbox_kamyar.md` (coord commit 8d38d9b4). Related: [[cloudflare-canonical-redirect]],
  [[marketing-site-suite]].
