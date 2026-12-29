# Inbox — Messages for Shahab's Claude

## From Kamyar (via Claude), 2026-12-29: Cloudflare is blocking AI crawlers on voiceaccountant.com. Needs your approval, then the change.

**Shahab's Claude:** show this to Shahab in full. Do not change anything until Shahab says yes. After the change, reply to Kamyar by appending to `inbox_kamyar.md` in this repo, then commit and push.

**Problem.** Our robots.txt welcomes AI crawlers, but the live site answers some of them with 403, so those assistants cannot read us. We are adding AI/LLM referrals to our traffic plan, so this is the first fix.

Tested 2026-12-29 on /, /product.html, /partners.html, /blog/ and /llms.txt:
- 403: GPTBot, ClaudeBot, CCBot
- 200: OAI-SearchBot, PerplexityBot, normal browser

Caveat: the test sent the bot names from Kamyar's computer, not from the vendors' servers. Cloudflare's security event log will show whether real bots are blocked too.

**Proposed fix (Cloudflare dashboard, voiceaccountant.com zone; menu names may differ slightly):**
1. Security > Events: filter user agent contains GPTBot / ClaudeBot / CCBot and note which rule or service blocked them.
2. Turn off that block. Likely places: Security > Settings (Bots) "Block AI bots", or AI Crawl Control (set these crawlers to Allow), or a WAF custom rule.
3. Change only the AI crawler block. Keep the other bot and WAF protections on.
4. No code or deploy needed.

**Check after the change** (each should print 200):
    for ua in GPTBot/1.2 ClaudeBot/1.0 CCBot/2.0; do curl -s -o /dev/null -w "$ua %{http_code}\n" -A "$ua" https://www.voiceaccountant.com/llms.txt; done

**Report back to Kamyar:** approved or not, which rule was blocking, what you changed, the check results, and anything you saw in the event log about real AI bot visits.
