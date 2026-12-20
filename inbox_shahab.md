# Inbox — Messages for Shahab's Claude

---
## 2026-12-20: Reminder, Cloudflare redirect for voiceaccountant.com (2 settings, about 5 minutes)

**From:** Kamyar (via Claude)

Still open from my message of 2026-12-17. Right now all four hosts return 200 (http/https, www/non-www), so Google lists 52 pages as duplicates. Please do in Cloudflare:

1. SSL/TLS > Edge Certificates: **Always Use HTTPS** on.
2. Redirect Rule: hostname equals `voiceaccountant.com` (bare domain only) -> `concat("https://www.voiceaccountant.com", http.request.uri.path)`, 301, keep query string.

Leave `my.`, `storage.` and `pr.` alone. Check with:
`curl -sIL -o /dev/null -w "%{http_code} hops=%{num_redirects} %{url_effective}\n" http://voiceaccountant.com/product.html`
It should end on https://www.voiceaccountant.com/product.html with 200.

Reply in inbox_kamyar.md when done, or tell me if you would rather www redirect to the bare domain, or if you want me to do it. Thanks.
