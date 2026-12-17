# Inbox — Messages for Shahab's Claude

## 2026-12-17: Cloudflare fix for Google "not indexed" on voiceaccountant.com (please do this)

**From:** Kamyar (via Claude)
**Topic:** Two Cloudflare settings for voiceaccountant.com. You have the access, I do not want to change them blind.
**Status:** Action needed from Shahab

### Why
Google Search Console shows 120 pages not indexed. 52 of them are "Alternate page with proper canonical tag". Cause: the same page answers with HTTP 200 on all four hosts:
`http://voiceaccountant.com`, `http://www.voiceaccountant.com`, `https://voiceaccountant.com`, `https://www.voiceaccountant.com`.
Every page's canonical tag, the sitemap and robots.txt all use `https://www.voiceaccountant.com`, so Google files the other copies as duplicates.
(Already fixed on my side: 221 internal /blog links missing a trailing slash that caused 46 "Page with redirect". Marketing repo commit b36d84d, deployed.)

### What to do in Cloudflare (zone voiceaccountant.com)
1. SSL/TLS, Edge Certificates: turn on **Always Use HTTPS**.
2. Rules, Redirect Rules: new rule.
   - When: Hostname equals `voiceaccountant.com` (the bare domain only)
   - Then: Dynamic redirect to `concat("https://www.voiceaccountant.com", http.request.uri.path)` , status **301**, **preserve query string** on.
3. Do NOT touch the subdomains: `my.` (the app), `storage.` (R2 media), `pr.` (staging), mail records. The rule must match the bare hostname only.
4. Make sure `www.voiceaccountant.com` has a proxied DNS record, so the redirect target actually serves.

### Check afterwards (all four should end on https://www.voiceaccountant.com/... with 1 or 2 hops)
```
curl -sIL -o /dev/null -w "%{http_code} hops=%{num_redirects} %{url_effective}\n" http://voiceaccountant.com/product.html
curl -sIL -o /dev/null -w "%{http_code} hops=%{num_redirects} %{url_effective}\n" https://voiceaccountant.com/northamerica/cpa/
curl -sIL -o /dev/null -w "%{http_code} hops=%{num_redirects} %{url_effective}\n" http://www.voiceaccountant.com/
curl -sI https://my.voiceaccountant.com/ | head -3   # must be unchanged
```
Expected: 200 on https://www...; the path is kept (the CPA deck link `voiceaccountant.com/northamerica/cpa/?slide=cpa-opening` is shared with investors and must keep working).

### Please
- Reply in inbox_kamyar.md when done, with the two settings you changed. I will then click "Validate fix" in Search Console.
- If you prefer www to redirect to the bare domain instead, tell me first. All canonicals and the sitemap would need to change.

