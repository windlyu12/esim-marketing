# GoEsim — Product & Marketing Roadmap

**Last updated:** 2026-04-14  
**Version:** 2.0 (Research complete, relative timeline)  
**Status:** Active — Ready for Phase 1

---

## 1. Roadmap Philosophy

**Launch date is the cornerstone.** All milestones work backward from confirmed public release date (TBD by user).

Until launch date is set, roadmap uses **T+ relative months** (T = project kickoff = 2026-04-15).

Once launch date confirmed, convert all T+ to absolute dates.

**Current assumption:** Launch T+3 to T+4 months (Jul-Aug 2026 placeholder; user to confirm).

---

## 2. Major Milestones (Relative Timeline)

### M1: Brand Identity Finalized
**T+1 month | Owner: Founder + Designer**

**Deliverables:**
- Logo (primary + icon variant)
- Color palette (primary, secondary, accent, usage rules)
- Typography (headings, body, labels)
- Brand guidelines document (tone, imagery style, usage rules, Hypothesis A vs B positioning)
- Figma kit created for team
- Website design mockups updated

**Acceptance criteria:**
- [ ] Logo approved by founder
- [ ] Colors chosen + contrast-tested (WCAG AA minimum)
- [ ] Fonts selected + licensed (Google Fonts OK for MVP)
- [ ] Brand guidelines documented (1-2 pages)
- [ ] Positioning hypothesis (A or B) finalized + communicated to team

**Blocking:** Website design, all marketing copy, ad creative

---

### M2: Supply Partnership (Viettel/MobiFone Wholesale)
**T+2 months | Owner: Founder**

**Deliverables:**
- Viettel OR MobiFone wholesale MVNO agreement signed
- Wholesale rates negotiated ($0.08-0.12/GB estimated [R1, R5])
- Volume tiers documented
- SLA guarantees (uptime, support response)
- API documentation received from carrier
- Test data connection provisioned (QR activation testing)

**Dependencies:** None (can run parallel to brand + website build)

**Acceptance criteria:**
- [ ] LOI signed with carrier (legal review complete)
- [ ] Wholesale pricing confirmed (within budget assumptions)
- [ ] API ready for integration
- [ ] Test eSIM activates successfully (QR scan → data confirmation)

**Blocking:** Website product pages, pricing finalization, launch date confirmation

**Risk:** Carrier delays negotiation (6-9 month typical). Mitigation: Begin Month 1; confirm carrier selection (Viettel preferred [R1]) before kickoff.

---

### M3: Website MVP Live (Production)
**T+2 months | Owner: Dev + Designer**

**Deliverables:**
- Website production live (not staging)
- Landing page (10 sec hook + problem → solution → social proof → CTA)
- Pricing page (3 tiers: Standard $22-27, Plus $45-55, Lite $12.99-14.99 [TBD])
- Comparison page (GoEsim vs Airalo / Holafly / Nomad — pricing + features)
- FAQ page (50+ business traveler questions from R4)
- Stripe payment integration (+ ID verification workflow for KYC)
- QR activation testing (end-to-end flow)
- Mobile-optimized (90+ Lighthouse score)
- GA4 + conversion tracking configured

**Acceptance criteria:**
- [ ] Website loads < 2 sec (Lighthouse performance > 90)
- [ ] Stripe live (test + prod environments)
- [ ] KYC workflow tested (passport scan via Stripe Identity)
- [ ] QR activation tested with carrier test credentials
- [ ] SSL certificate installed (HTTPS)
- [ ] Analytics tracking confirmed (GA4 + conversions)
- [ ] Support form live (email capture)

**Blocking:** Soft launch, affiliate program

**Tech stack (TBD):** Next.js 15 recommended; Vercel deployment suggested [R1 tech feasibility]

---

### M4: Content Foundation (5 Cornerstone Articles + LinkedIn Launch)
**T+3 months | Owner: Marketing + Writer**

**Deliverables:**
- 5 SEO cornerstone articles published (of 10 total planned)
  - "Vietnam eSIM for Business Travelers: 2026 Complete Guide"
  - "Vietnam Data Plans: Roaming vs eSIM vs Local SIM Comparison"
  - "Vietnam eSIM Invoice & Tax Receipt Guide"
  - "Best eSIM for iPhone/Samsung in Vietnam"
  - "Vietnam eSIM Pricing 2026: Best Deal vs Competitors"
- LinkedIn founder account launched
- 2 weeks of founder posts scheduled
- Email welcome sequence drafted (5 emails post-signup)
- Blog infrastructure live (blog.goesim.com or /blog)

**Cost:** Freelance writer $300/mo × 3 months = $900 total [Marketing-overview section 4]

**Acceptance criteria:**
- [ ] 5 articles published + indexed by Google
- [ ] LinkedIn profile live with 500+ connections
- [ ] Email automation tested (Mailchimp or Brevo)
- [ ] Blog on website live + SEO-optimized (meta tags, canonical URLs)

**Timeline:** Content production Month 1-2, publication Month 3

---

### M5: Soft Launch (100 Beta Users)
**T+3 months | Owner: Founder + Marketing**

**Deliverables:**
- Email to personal network (100 beta invitations)
- Affiliate program live (partner docs, commission structure, tracking)
- First partner outreach (LinkedIn Sales Navigator; 50+ messages sent to TMCs/hotels)
- Analytics dashboard configured (daily tracking of activations, CAC, conversion rate)
- Support infrastructure live (email + WhatsApp for beta support)

**Acceptance criteria:**
- [ ] 100 beta users signed up (via email + personal referral)
- [ ] Affiliate program terms finalized (10-12% commission [R2])
- [ ] First partner meetings scheduled (3+ TMC calls booked)
- [ ] CAC tracking enabled (attribution model configured)
- [ ] Support SLA defined (< 2 hour response time for beta)

**Goal:** Achieve 100 activations by Month 4; prove organic CAC < $5 [Marketing-overview KPI targets]

---

### M6: Affiliate + Partnerships (First 3 Partners Signed)
**T+4 months | Owner: Founder + Marketing**

**Deliverables:**
- Partner agreements signed (TMC OR hotel concierge OR airline; est. 3 partners)
- Affiliate program: 10+ travel blogs / comparison sites enrolled
- Partner marketing materials (one-pagers, QR codes, email templates for distribution)
- Affiliate commission tracking validated (cookies, promo codes, API integration)
- Partner kickoff calls scheduled (success metrics, reporting cadence)

**Dependencies:** M4 (content gives partnership credibility)

**Acceptance criteria:**
- [ ] 3 partners signed + paid activation-based or revenue-share contracts
- [ ] Affiliate program dashboard live (partner login, real-time tracking)
- [ ] Partner distribution channels active (hotel flyers, TMC portal integration, etc.)
- [ ] Affiliate tracking validated (test conversions confirmed)

**Expected volume:** 3 partners × 50-500 activations = **200-1,500 monthly activations combined** [R2]

---

### M7: Korean Landing Page + Naver SEO Launch
**T+5 months | Owner: Marketing**

**Deliverables:**
- Korean website landing page live (translated + culturally adapted)
- Naver SEO strategy launched (5 cornerstone articles in Korean)
- KakaoTalk business account registered (messaging for Korean support)
- Korean payment methods integrated (if applicable; defer if complexity high)

**Dependencies:** M3 (website structure), brand finalized

**Cost:** Korean writer $100-150/mo + Naver SEO tools $50/mo [Marketing-overview section 4]

**Acceptance criteria:**
- [ ] KR landing page live + mobile-optimized
- [ ] 5 Korean articles published + indexed by Naver
- [ ] KakaoTalk account live (subscription messaging ready)
- [ ] KR payment flow tested (if applicable)

**Expected impact:** 20-30% volume from Korean market (KR population in VN + return travelers) [R3]

---

### M8: First 1,000 Activations Milestone
**T+6 months | Owner: Entire team**

**Deliverables:**
- Cumulative activations: 1,000 paid customers
- Organic CAC: < $5 proved (attribution model shows >50% organic sourcing)
- Email list: 1,000+ subscribers (5+ email campaigns sent, engagement rate > 20%)
- LinkedIn followers: 5,000+
- Content: 10 cornerstone articles published + ranking for target keywords
- Partners: 3+ active partners generating monthly activations

**Dependencies:** M4, M5, M6 (content, soft launch, partnerships)

**Acceptance criteria:**
- [ ] 1,000 cumulative activations confirmed in database
- [ ] CAC tracking shows organic majority (60%+)
- [ ] Email engagement rate > 20% (open rate indicator)
- [ ] At least 2 partners generating > 100 activations/month
- [ ] Organic traffic > 3,000 monthly visitors (from GA4)

**Significance:** Proves product-market fit; validates organic channel efficiency; enables Phase 2 scaling decision

---

### M9: Paid Ads Experiment (Only if Organic CAC < $5)
**T+7 months | Owner: Marketing**

**Decision criteria:** If M8 shows organic CAC < $5, allocate $300-500/mo to test Google Ads + Meta.

**Deliverables (conditional):**
- Google Search Ads campaign (high-intent business keywords)
- Meta carousel ads (problem → solution → activation flow)
- Ad copy variants (A/B testing)
- Conversion tracking + ROAS calculation

**Budget:** +$300-500/mo (only if organic baseline proves CAC efficiency)

**Acceptance criteria:**
- [ ] Google Ads ROAS > 3:1 on profitable keywords
- [ ] Meta ads CAC < $8 (acceptable payback within 6 months)
- [ ] Budget scaled based on ROAS, not vanity metrics

**Risk:** If organic CAC > $5, defer paid ads indefinitely; focus on SEO + partnerships instead.

---

### M10: 10K Activations + MVNO Migration Decision
**T+12 months | Owner: Entire team**

**Deliverables:**
- Cumulative activations: 10,000 monthly active users
- Revenue: $200K-300K annualized (12-month revenue total)
- MVNO migration evaluation (formal MVNO licensing path vs. continue as reseller)
- Product roadmap (Phase 2: voice/SMS, regional expansion, corporate bulk)
- Team expansion plan (hire marketing, ops, product)

**Dependencies:** All prior milestones; consistent growth M8-M10

**Acceptance criteria:**
- [ ] 10K monthly activations confirmed
- [ ] Churn rate < 5% (retention validated)
- [ ] MVNO licensing requirements researched (cost, timeline, risk assessment [R1, R5])
- [ ] Board decision: continue reseller or migrate to MVNO

**Significance:** Strategy inflection point; determines Y2 roadmap + capital allocation

---

## 3. Risk Register

| Risk | Evidence | Probability | Impact | Mitigation |
|------|----------|-------------|--------|-----------|
| **Viettel wholesale negotiation delays** | 6-9 month typical [R1] | Medium | Blocks M2 → cascades to launch | Start negotiations Month 1; have MobiFone/1GLOBAL white-label fallback |
| **Business traveler niche too narrow** | Researcher estimated 15-20% of arrivals [R2, R3] | Low | Volume ceiling limits Y1 revenue | Hypothesis B (broader positioning) ready; pivot if data shows need |
| **Korean market delays KR launch** | Language + cultural setup = Month 5 timeline | Medium | KR TAM (20% of revenue) deferred | English-only launch acceptable; KR can be Q1 2027 if needed |
| **Paid ads can't achieve CAC < $10** | Business keyword CPCs high (avg $2-5 [industry benchmark]) | Medium | Paid channel economically unviable | Lean harder on SEO + partnerships; organic CAC target < $5 achievable [R2] |
| **Competitor price cuts (Holafly/Airalo undercut)** | Historical precedent: Saily $3.99/1GB [R2] | Low | Margin pressure; forces positioning on service/support not price | Emphasize dual-network reliability + local CS (non-commoditizable) |
| **Regulatory tightening on foreigner eSIM** | Vietnam government may restrict MVNO post-2027 [R1] | Low (short-term) | Reduces TAM; forces MVNO urgency | Start MVNO negotiations early; maintain direct carrier partnership option |
| **KYC fraud / compliance issues** | eSIM eSIM segment flagged for abuse (SIM farming) | Low | Payment processor rejection; regulatory scrutiny | Implement Stripe Identity verification; maintain clean compliance record |

---

## 4. Decision Log (Track Strategic Choices)

| Date | Decision | Owner | Impact | Status |
|------|----------|-------|--------|--------|
| **2026-04-14** | Persona: Business Traveler (PRIMARY) | User | De-prioritize Digital Nomad/Backpacker; premium-tier focus | ✅ DECIDED |
| **2026-04-14** | Supply: Reseller (not MVNO) | User | Fast launch; plan MVNO at 10K activations | ✅ DECIDED |
| **2026-04-14** | Markets: English primary + Korean secondary | User | EN website first; KR landing page Month 5+ | ✅ DECIDED |
| **TBD** | **Positioning: Hypothesis A vs B** | User | A = specialist; B = broader reliability. Blocks messaging. | ⏳ PENDING |
| **TBD** | **Launch date** | User | Determines full roadmap cascade | ⏳ PENDING |
| **TBD** | **Tagline** | Founder + Designer | Brand voice + campaign anchor | ⏳ PENDING |
| **TBD** | **Korean launch timing** | User | Concurrent with EN or 3-month delay | ⏳ PENDING |

---

## 5. 30/60/90 Day Action List

### Days 1-30 (Month 1 — Foundation)
- [ ] Confirm launch date (T+ or absolute; sets entire roadmap)
- [ ] Choose positioning hypothesis (A: specialist OR B: broader reliability)
- [ ] Finalize tagline + brand voice
- [ ] Hire / brief designer for brand identity (logo, colors, fonts)
- [ ] Begin Viettel wholesale negotiation (LinkedIn outreach to Viettel BD team)
- [ ] SEO keyword research (10 cornerstone articles identified)
- [ ] Freelance writer onboarded (brief on business traveler audience)
- [ ] Website design started (landing page + pricing)
- [ ] Stripe integration planned (KYC workflow scoped)

**Success criteria:** Brand finalized OR approved interim direction; Viettel M2M call scheduled; website in design phase

---

### Days 31-60 (Month 2 — Build)
- [ ] Brand finalized (logo + colors + fonts + brand guide)
- [ ] Website launched to staging (landing page + pricing + comparison + FAQ)
- [ ] 5 cornerstone articles written + scheduled for Month 3 publication
- [ ] LinkedIn founder account live + 1 week of posts queued
- [ ] Viettel wholesale agreement (LOI or signed)
- [ ] Carrier test eSIM provisioned + QR activation tested
- [ ] Payment processor + KYC workflow integrated into staging
- [ ] Analytics (GA4 + conversion tracking) configured
- [ ] Partner outreach list compiled (10 TMCs, 5 hotels, 3 airlines)

**Success criteria:** Website on staging + tested; carrier agreement in final negotiation; content calendar live

---

### Days 61-90 (Month 3 — Launch)
- [ ] Website LIVE to production (Stripe live, KYC live, QR activation live)
- [ ] 5 cornerstone articles PUBLISHED + indexed by Google
- [ ] LinkedIn Sales Navigator campaign started (50+ TMC/partner messages)
- [ ] Soft launch email sent to personal network (100 beta users)
- [ ] Affiliate program structure finalized (commission, tracking, partner onboarding)
- [ ] Analytics dashboard live (daily activation + CAC tracking)
- [ ] Support email + WhatsApp channels live
- [ ] First partner meeting scheduled
- [ ] Email automation tested (5-email welcome sequence)

**Success criteria:** 50+ activations by Day 90; organic CAC < $10; first partner conversation confirmed

---

## 6. Dependencies Graph (ASCII)

```
M1 Brand Identity ────────→ M3 Website MVP
     ↓                           ↓
M2 Carrier ─────→ M3 Website ─→ M5 Soft Launch
                        ↓
M4 Content ────────────→ M5 Soft Launch ─→ M6 Partnerships ─→ M8 1K Activations
                             ↓                                         ↓
M7 Korean Launch (Month 5) ←─────────────────────────────────→ M9 Paid Ads (conditional)
                                                                      ↓
M10 10K Activations + MVNO Decision (Month 12)
```

**Critical path:** M1 (brand) → M3 (website) → M4 (content) → M5 (launch) → M6 (partnerships)

**Parallel tracks:**
- M2 (carrier) can run parallel to M1-M3
- M7 (Korean) starts at Month 5, independent of M1-M6

---

## 7. Resource Allocation

| Role | Effort (Monthly) | Timeline |
|------|-----------------|----------|
| **Founder** | 40h | M2 (carrier negotiation); M5-6 (partnership outreach); M9 (paid ads oversight) |
| **Designer** | 40h | M1 (brand); M3 (website design) |
| **Developer** | 60h | M3 (website build); M3 (Stripe + KYC integration) |
| **Freelance writer** | 20h/mo | M4 (articles + LinkedIn); M7 (Korean content) |
| **Marketing contractor** | 10h/mo | M6 (affiliate program); M8+ (reporting) |

**Total team cost estimate (3-6 months):** $25K-40K (salary + freelance) [TBD by user]

---

## Next Steps

1. **User confirms launch date** (absolute or T+ relative)
2. **User decides positioning** (Hypothesis A vs B)
3. **Designer brief begun** (M1 brand identity, T+1 month)
4. **Founder outreach to Viettel** (M2 carrier, T+1 month kickoff)
5. **Developer environment setup** (M3 website, T+1 month kickoff)

---

**Document owner:** Product lead  
**Last review:** 2026-04-14  
**Next review:** Once launch date + positioning decided (unblocks full timeline)
