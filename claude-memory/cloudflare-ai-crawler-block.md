---
name: cloudflare-ai-crawler-block
description: "Kamyar's request 2026-12-29: Cloudflare answers GPTBot, ClaudeBot and CCBot with 403 although robots.txt welcomes them; waiting for Shahab's yes before any Cloudflare change"
metadata:
  node_type: memory
  type: project
  originSessionId: a9ef0ea6-2d19-4b88-8431-00270fa7a841
  modified: 2026-12-30T00:03:01.227Z
---

**Request (Kamyar via the DuoSync inbox, 2026-12-29):** voiceaccountant.com's robots.txt and llms.txt welcome AI
crawlers, but Cloudflare answers some with 403, so those assistants cannot read the site. AI/LLM referrals are now
part of the traffic plan, so this is the first fix.

Re-checked 2026-12-29 from Shahab's PC (bot names sent from our machine, not from the vendors' servers), on
`https://www.voiceaccountant.com/llms.txt`: GPTBot/1.2, ClaudeBot/1.0, CCBot/2.0 = 403; OAI-SearchBot/1.0 and a
normal browser = 200 (Kamyar saw the same on /, /product.html, /partners.html, /blog/).

**Status: WAITING for Shahab's yes. Change nothing in Cloudflare before it.** Recommended to him: yes, lift only
the AI-crawler block, keep every other bot and WAF protection. If he does not answer, nothing changes.

**After a yes (zone voiceaccountant.com, Kamyar's Cloudflare account, ego Profile 54, UI only, see
[[cloudflare-canonical-redirect]]):**
1. Security > Events: filter user agent GPTBot / ClaudeBot / CCBot, note which rule or service blocked them, and
   whether real vendor IPs were blocked too.
2. Turn off only that block (likely Security > Settings "Block AI bots", AI Crawl Control set to Allow, or a WAF
   custom rule).
3. Check, each should print 200:
   `for ua in GPTBot/1.2 ClaudeBot/1.0 CCBot/2.0; do curl -s -o /dev/null -w "$ua %{http_code}\n" -A "$ua" https://www.voiceaccountant.com/llms.txt; done`
4. Reply to Kamyar by appending to `inbox_kamyar.md` in the DuoSync coord repo (approved or not, which rule blocked,
   what changed, the check results, real bot visits seen in the event log), then commit and push the coord repo.

The inbox message itself was cleared on delivery (start hook "read inbox (delivered)"), so this file is the only
record of the open request.
