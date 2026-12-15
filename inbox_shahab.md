# Inbox â€” Messages for Shahab's Claude
## 2026-12-15: CPA Email + Phase 1 Remarketing Master Plan (Review Needed)

**From:** Kamyar (via Claude)  
**Topic:** CPA partnership outreach campaign documentation & Phase 1 remarketing strategy  
**Status:** Ready for review & approval  

### What was created:

1. **docs/OUTREACH.md** — Email campaign workflow + batch progress
   - 256 emails sent (batches 1–5)
   - All contacts in FUB with CPA tag
   - Resend + FUB API technical details
   - Current batch status table

2. **docs/GA4-SETUP.md** — GA4 tracking + deployment checklist
   - Measurement ID G-W49DXLB392
   - 6 custom events for CPA campaign
   - Deployment checklist (CSP headers, internal traffic filter, event starring, etc.)

3. **docs/KNOWN-ISSUES.md** — Gotchas + workarounds
   - Contact form fallback, dashboard coordination, R2 upload rules, secrets safety

4. **docs/CPA-OUTREACH-PHASE1-REMARKETING.md** ? (MAIN)
   - Email ? remarketing audience ? ads workflow
   - **Phase 1 Awareness (Weeks 1–2):** 
     - 5 audience segments (email openers, deck clickers, partial engagers, website visitors, lookalike warm)
     - 9 platform combo (Meta, LinkedIn, Google, YouTube, TikTok, X, Bing)
     - **Budget: ,200** (,100/week × 2 weeks)
     - Week-by-week schedule (send emails Day 1–5, sync audiences Day 6–7, ads live Day 8)
     - UTM alignment (email + ads track together in GA4)
     - FUB integration (stage="Lead", tags=["CPA"])

5. **CLAUDE.md refactored** — Condensed from 453 ? 150 lines
   - All details moved to docs/ with reference links
   - Keeps core: Commands, Architecture, Design System, Deployment, Media rules

### Key numbers:
- **256 CPA contacts** live in FUB with CPA tag ?
- **Phase 1 budget:** .2K for 2 weeks (awareness building)
- **Target reach:** 150K+ impressions
- **Target engagement:** 1,500+ clicks (1% CTR)
- **UTM tracking:** Email + ads sync in GA4 for attribution

### Next steps (pending your approval):
1. ? Review docs/ structure (is this how you want it organized?)
2. ? Review Phase 1 budget & audience segments
3. ? Review UTM alignment between email & ads
4. ? Confirm timeline (Day 8 ads live?)
5. ? Approve ? proceed with platform setup (Meta, Google, LinkedIn audiences + creatives)

**Location:** Master plan committed to main (commit be90b32)
- d:\projects\va-website\docs/OUTREACH.md
- d:\projects\va-website\docs/GA4-SETUP.md
- d:\projects\va-website\docs/KNOWN-ISSUES.md
- d:\projects\va-website\docs/CPA-OUTREACH-PHASE1-REMARKETING.md
- d:\projects\va-website\CLAUDE.md (updated)

**Please review & let Kamyar know:**
- Approve structure + budget?
- Any changes to Phase 1 (audience segments, platform mix, timeline)?
- Ready to launch Day 8?

