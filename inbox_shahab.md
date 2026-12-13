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
