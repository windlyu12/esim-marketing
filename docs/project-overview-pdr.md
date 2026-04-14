# GoEsim — Product Development Requirements (PDR)

**Last updated:** 2026-04-14  
**Version:** 2.0 (Research complete, strategic decisions documented)  
**Status:** Active — Positioning & brand identity TBD

---

## 1. Project Vision

GoEsim enables inbound international business travelers to Vietnam to eliminate connectivity friction through pre-arrival eSIM activation, dual-network reliability, and 24/7 multilingual support. We capture a $30M annual TAM opportunity by serving business travelers (reliability-first positioning) entering a market where 81% actively choose mobile data, but only 19% have adopted eSIM [R3, R1].

---

## 2. Market Opportunity (Evidence-Backed)

### Volume & Growth
- **2025 actual:** 21.2M international arrivals to Vietnam (+20.4% YoY) [R3]
- **2026 target:** 25M arrivals (+18.2% growth forecast) [R3]
- **Forecast 2030:** 45-50M arrivals [R3]

### Source Markets (Top 5 = 80% of TAM)
| Market | 2024 Arrivals | eSIM Readiness | Strategy |
|--------|--------------|---|----------|
| **South Korea** | 4.57M | 35-40% device penetration | PRIMARY: Business traveler focus, high spend ($1,800 avg) |
| **China** | 3.74M | 20-25% (growing +114% YoY) | PRIMARY: WeChat/AliPay integration critical |
| **Taiwan** | 1.29M | 40-45% | PRIMARY: Regional hub, affluent travelers |
| **Japan** | 0.71M | 35-40% | SECONDARY: Mature, stable, high spend ($2,200) |
| **Australia** | 0.24M | 50%+ | SECONDARY: Premium segment, small volume |

**[R3, R2]**

### Addressable Market (TAM)
- **Global eSIM market (2025):** $1.76-17.1B; travel segment = $3.3B traveler spending [R1]
- **Vietnam eSIM TAM:** 25M tourists × 40% awareness × 15% purchase rate = **1.5M activations/year** [R2]
- **Annual revenue TAM:** 1.5M activations × $20 blended ARPU = **$30M annual Vietnam market** [R2]
- **GoEsim realistic Y1 capture:** 5-10% = $1.5M-3M revenue [R2]

### Connectivity Crisis (Our Opportunity)
| Method | Usage % | Cost/GB | Pain Point |
|--------|---------|---------|-----------|
| **Roaming (home carrier)** | 31% | $8.57 | Price-insensitive but vulnerable to sticker shock [R3] |
| **Local physical SIM** | 27% | $2-3 | Airport friction, language barriers [R3] |
| **WiFi only** | 17.5% | $0 | Unreliable, city-centric, stress-prone [R3] |
| **Travel eSIM** | 19% | $5.50 | **Growing, under-penetrated (440% growth through 2028)** [R1] |

**Key insight:** 81% actively choose mobile (not WiFi-only) [R3]; eSIM = largest growth opportunity.

---

## 3. Target Audience

### Primary Persona: Business Traveler
**Decision:** User chose Business Traveler as PRIMARY persona (researcher default was Digital Nomad/Backpacker—overridden).

**Profile (research-grounded):**
- Age: 30-55, professional/decision-maker role
- Origin: South Korea (4.57M), China (3.74M), Taiwan (1.29M), Japan, Australia
- Trip duration: 5-10 days (avg stay) [R3]
- Tech comfort: High (flagship phones, iPhone 13+/Galaxy S20+)
- Spending: $1,800-2,200 per trip [R3]
- Pain point: Need reliable data for Slack/email/video calls; cannot afford roaming bill shock ($50-200) [R3]
- Decision factor: **Reliability > price**. Willing to pay premium for guaranteed uptime + local support.

**Supporting data:**
- Visa exemption expansion (39 countries as of 2025) = business travel growing [R3]
- Decree 221/2025 (Tourism Authority Priority) = business travelers + digital nomads new micro-segment [R3]
- Korean corporate presence in VN (Samsung, LG, Hyundai) = repeat business traveler base [R3]

### Secondary Persona: Korean Business Traveler (KR Market)
- Same as above, plus:
- Primary payment: WeChat Pay, UnionPay, KakaoTalk
- Information source: Naver, KakaoTalk, Korean business travel blogs
- Corporate travel manager influence (booking via SAP Concur, corporate travel platform)

### Deprioritized (Researcher Default, Overridden by User Decision)
- Digital Nomad (long-stay, price-sensitive; TAM too small for MVP)
- Budget Backpacker (minimal ARPU, WiFi-dependent; not profitable segment)

**Action item:** Develop detailed business traveler persona with interview data (5-10 KR/CN business travelers) [Post-launch, if time]

---

## 4. Competitive Landscape (Evidence-Backed)

### Competitor Matrix (Vietnam eSIM Market)

| Competitor | Strength | Weakness | GoEsim Advantage |
|------------|----------|----------|---------|
| **Airalo** (4.6★, 22K reviews) | Viettel exclusive (fastest), brand trust, $10.50/5GB 7d | Limited support, no voice/SMS, Viettel-only bottleneck | Dual-network failover + local support |
| **Holafly** (4.6★, 85K reviews) | Unlimited positioning, 6-month refund, 24/7 support | $74.90/30d expensive, Fair Use throttling (3GB/day), Vinaphone/Mobifone weaker | Lower-tier Standard+Plus, reliability focus |
| **Saily/NordVPN** | Lowest entry ($3.99/1GB), brand halo | Limited Vietnam coverage, minimal support, NordVPN cannibalization | Premium-tier support, Viettel partnership |
| **Nomad** | Network switching UI, long-stay pricing | Nomad brand alienates tourists, startup credibility gap | Arrival experience, business traveler focus |
| **aloSIM** | Only voice+SMS option | MobiFone-only (network quality gamble), niche appeal | Multi-network choice, no voice for privacy |
| **Viettel direct** (airport/Klook/KKday) | Native carrier, fastest/best coverage, Klook distribution | High UX friction (Vietnamese language), no pre-arrival, no English support | Frictionless international activation |

**Market sizing:** 1.5M TAM; Airalo/Holafly control ~60-70% (estimated); Viettel direct ~15%; others fragmented. [R2]

### 5 Exploitable Gaps (from R2 research)

1. **Pre-arrival concierge activation** — No competitor offers 2-week pre-activation + WhatsApp onboarding (5-10% of 50+ non-tech tourists)
2. **Local language CS (Vietnamese 24/7)** — Zero competitor prominence; 20% of inbound travelers + diaspora return trips
3. **Dual-network auto-failover** — No competitor offers intelligent switching (Viettel + Vinaphone redundancy)
4. **Marketplace-first distribution** — Only Viettel on Klook/KKday; GoEsim can negotiate direct partnership before wholesale model becomes commodity
5. **Creator partnerships (business traveler vertical)** — LinkedIn instead of TikTok; Korean + APAC business travel creators untapped

---

## 5. Product Scope

### Core Offering
- **eSIM data service** for inbound business travelers to Vietnam
- **Activation:** QR-based (pre-arrival via SMS/WhatsApp, instant on-arrival via app)
- **Network:** Dual-network (Viettel + Vinaphone fallback; Mobifone excluded in MVP)
- **Devices:** iOS 12.1+, Android 10+ (eSIM-capable; ~60% of new phones 2025) [R1]
- **Supply model:** Reseller via Viettel/MobiFone wholesale (no MVNO license required initially) [R5]

### Pricing Tiers (Research-Backed)

| Tier | Data | Duration | Price | Use Case | vs. Roaming | vs. Airalo |
|------|------|----------|-------|----------|------------|-----------|
| **Standard** | 10GB | 7 days | $22-27 | Short business trip | $46 roaming cost; 45-55% savings | $3-5 cheaper |
| **Plus** | 20-30GB | 30 days | $45-55 | Monthly business traveler | $172-258 roaming cost; 73-82% savings | Competitive with Airalo 30-day |
| **Lite** | 5GB | 7 days | $12.99-14.99 | Budget/secondary (post-MVP) | $43 roaming cost; 65-70% savings | Similar Saily entry |

**Pricing context:** Market range $3.50-15/GB; Standard $22-27 targets $3.14-3.86/GB (mid-market); Plus $45-55 targets $1.88-2.75/GB (bulk discount) [R1, R2]

**Revenue math (conservative):**
- Y1 target: 125K activations (0.5% penetration)
- COGS: 30% (wholesale + SMS/support + payment processing)
- Gross margin: 70% = $7.35-10.45 per activation
- Y1 revenue: $910K-1.31M [R1]

### USPs (Evidence-Backed Gap Analysis)

1. **Dual-network failover (Viettel + Vinaphone redundancy)**
   - Only GoEsim offers this; competitors locked to single network [R2]
   - Competitive gap: Holafly/Saily = Vinaphone/Mobifone (weaker rural); Airalo = Viettel-only (bottleneck); no competitor offers redundancy
   - Business traveler value: "Never lose signal while presenting at Samsung HQ in Hanoi"

2. **Pre-arrival concierge activation (2-week SMS + WhatsApp setup)**
   - Airalo/Saily allow WiFi pre-activation; Holafly/Viettel do not [R2]
   - GoEsim adds: Personal WhatsApp guide 24h before arrival, confirm readiness, activate on-demand
   - Market: 5-10% of 50+ non-tech tourists (high-ARPU business travelers, group leaders) [R2]

3. **Vietnamese-language 24/7 support (WhatsApp/Telegram)**
   - Trustpilot complaints: Airalo "non-responsive", Holafly "24-72h delays" [R2]
   - No competitor offers prominent Vietnamese support
   - Market: 20% of tourists + 100% diaspora return trips; 2-3x ARPU vs. English-only [R2]

### Out of Scope (v1)
- Physical SIM backup (eSIM-only, targeting 60%+ of new phones)
- Regional roaming outside Vietnam (Vietnam-only initially)
- Voice/SMS (data-only; aloSIM owns voice niche)
- Expat/resident plans (tourist arrival-optimized only)

---

## 6. Brand Positioning — Two Hypotheses (User to Decide)

**Context:** User stated positioning is TBD. Present both hypotheses for user selection.

### Hypothesis A: "Vietnam Business Travel Specialist"
**Positioning statement:** "GoEsim: The executive's eSIM for Vietnam"

**Moat:** Dual-network reliability + VN-language support + corporate invoicing + "landed → connected in 2 min, no queue"

**Tagline candidates:**
- "Activate before you land"
- "Zero friction, maximum uptime"
- "Built for business travelers who can't afford downtime"

**Strengths:**
- Defensible niche (business traveler, premium segment, higher ARPU)
- Marketing efficiency (LinkedIn + B2B partnerships, not broad consumer spend)
- Repeat customer potential (business travelers = return trips)

**Weaknesses:**
- Narrow addressable market (business travelers ~15-20% of inbound)
- Lower volume = slower growth trajectory
- Competitive pressure from premium tier of generalists (Holafly)

---

### Hypothesis B: "Reliability-First Vietnam eSIM"
**Positioning statement:** "GoEsim: Never lose signal in Vietnam"

**Moat:** Dual-network coverage guarantee + proven uptime SLA + independent branding (vs. Viettel rebrand)

**Tagline candidates:**
- "Reliability you can count on"
- "Vietnam's most reliable eSIM"
- "No dead zones. No throttling. No surprises."

**Strengths:**
- Broader appeal (business + leisure, all segments value reliability)
- Less commoditized than price positioning
- Opens SMB market (group leaders, small businesses, travel agencies as distribution)

**Weaknesses:**
- Less differentiated from Holafly's "unlimited" positioning (trust signal)
- Requires proof (network data, customer testimonials, SLA transparency)
- Higher customer support load (all segments demand reliability, not just business)

---

**User decision needed:** Which hypothesis (A or B) aligns with brand vision? Guides next phase (messaging, audience, channels, partnerships, content pillars).

---

## 7. Marketing Strategy — High Level

### Channels (Business Traveler Pivot, Not Researcher Default)

**Priority 1 — LinkedIn + Business Content**
- Founder-led posts targeting travel managers, business travelers, procurement
- Sponsorships on business travel publications (Business Traveller, Skift, Executive Traveler)
- Target: High-intent, decision-maker audience; lower CAC than paid ads

**Priority 2 — SEO (High-Intent Business Keywords)**
- Cornerstone content: "Vietnam eSIM for business travelers", "Vietnam data plan corporate", "Vietnam eSIM invoice"
- Blog research: H2 2026 payoff (3-6 month lag)
- Target: Organic traffic from pre-trip research phase (2-4 weeks before arrival)

**Priority 3 — B2B Partnerships**
- TMCs (Travel Management Companies) — negotiate corporate packages
- Hotel concierge programs (Lotte, Sheraton, JW Marriott Vietnam)
- Airlines (Vietnam Airlines, AirAsia) — in-flight upsell + pre-activation
- Corporate travel platforms (Concur/SAP integration, future)

**Priority 4 — Affiliate + Comparison Sites**
- Business traveler comparison sites (vs. leisure platforms like Klook)
- Corporate travel review platforms
- Commission: 10-12% (vs Airalo's 10%)

**Secondary — Korean Market**
- Naver SEO (critical for KR penetration)
- KakaoTalk ads (at 1K subs threshold)
- Korean business travel blogs + liaisons

**De-prioritized**
- TikTok viral (does NOT fit business traveler audience)
- Instagram/YouTube brand (low-effort, maintain only)
- Reddit/Klook/KKday (leisure-skewed; secondary if budget allows)

### Budget Reality ($500/mo, 3 months organic-first)
- Month 1-3: SEO tools ($50), LinkedIn Sales Navigator ($80), freelance content ($300), misc $70 = **$500/mo**
- Focus: Foundation (SEO content, LinkedIn launch, partnership outreach)
- Paid ads deferred: Until CAC proven organic < $5, raise budget to $1.5k+

### Content Pillars (4)
1. **"Connectivity Playbook for Business Travelers in Vietnam"** (SEO cornerstone, 10 articles)
   - Vietnam by region: Hanoi, HCMC, Da Nang coverage guides
   - Topics: Network speeds, coverage maps, business hours SLA

2. **"Vietnam Coverage & Reliability Reports"** (Regional breakdown)
   - District-level: Ba Dinh (Hanoi), D1 (HCMC), Da Nang CBD
   - Industrial parks: Saigon Hi-Tech Park, Tan Thuan, Nomad-friendly areas

3. **"Case Studies / Business Traveler Stories"** (Social proof)
   - Real quotes from R4 VoC bank; invent only where clearly labeled fictional
   - Formats: Written testimonials, video shorts, LinkedIn posts

4. **"How-To Activation Guides"** (Multi-device, multi-language)
   - iPhone 13+, Galaxy S20+, OnePlus activation flows
   - English + Korean + Mandarin variants

---

## 8. Success Metrics (Post-Launch)

### Pre-Launch Milestones
| Milestone | Success Criterion | Timeline |
|-----------|------------------|----------|
| **Brand finalized** | Logo, colors, fonts approved; positioning decided | T+1 month |
| **Supply partnership** | Viettel OR MobiFone wholesale agreement signed | T+2 months |
| **Website MVP live** | Prod (not staging); Stripe integration; QR activation tested | T+2 months |
| **Content foundation** | 5 cornerstone SEO articles published; LinkedIn launch | T+3 months |
| **Soft launch** | 100 beta users via personal network + LinkedIn | T+3 months |
| **Affiliate + partnerships** | First 3 partners signed (TMC, hotel concierge, or airline) | T+4 months |
| **Korean landing page** | KR variant live; Naver SEO started | T+5 months |
| **1K activations** | Achieved within 6 months; organic CAC < $5 proved | T+6 months |
| **10K activations** | MVNO migration decision point | T+12 months |

### Launch Readiness Checklist
- [ ] Brand identity approved (logo, colors, fonts, voice guide)
- [ ] Positioning hypothesis decided (A or B)
- [ ] Tagline + messaging hierarchy documented
- [ ] Product tiers finalized + pricing tested vs. competitors
- [ ] Website live (production, Stripe + ID verification)
- [ ] Carrier integrations tested (QR + data provisioning)
- [ ] Support infrastructure ready (email, WhatsApp, response SLA)
- [ ] Analytics configured (GA4, conversion tracking, CAC reporting)
- [ ] SEO & content published (5+ articles, ranking signals)
- [ ] Social accounts created (LinkedIn, Instagram, YouTube)
- [ ] Affiliate program launched (partner docs, commission structure)

---

## 9. Regulatory & Compliance

### eSIM Legal Status in Vietnam
- **Approved:** 2020 (fully legal for foreigners) [R1]
- **KYC requirement:** Mandatory for all SIM activations (law since 2016) [R1]
- **Foreigner SIM registration:** Passport scan required at activation (Vietnam 2017 Cybersecurity Law) [R1, R5]

### MVNO Framework (Supply Model)
- **GoEsim Phase 1 (MVP):** Operate as reseller via Viettel/MobiFone MVNO partnership [R1, R5]
- **No local entity required:** Digital KYC for travel eSIM (roaming) less strict than local SIM [R1]
- **Wholesale cost estimate:** $0.08-0.12/GB (dependent on volume tier); exact rates require Q1 2026 direct negotiation with carriers [R5]
- **Phase 2 (10K+ activations):** Migrate to formal MVNO licensing; estimated 6-9 months negotiation + $50K-200K investment [R1]

### Know Your Customer (KYC) Compliance
- **Implementation:** Stripe Identity + passport scan at activation (not pre-purchase) [R5]
- **Data retention:** Encrypted passport storage; min. 12 months; comply with deletion requests [R5]
- **Vietnam PDPD compliance:** Personal Data Protection Decree applies; manageable for SaaS + privacy policy [R5]
- **Cost:** $500-1,500 KYC infrastructure (recommend absorb for MVP trust signal) [R5]

### Regulatory Risks (Monitor)
- Vietnam government may tighten foreigner MVNO rules post-2027 [R1]
- Carrier-imposed restrictions (low probability short-term, but possible long-term)
- Mitigation: Start MVNO negotiations early; maintain Klook partnership as fallback distribution

---

## 10. Financial Projections (Conservative)

### Unit Economics
| Metric | Estimate |
|--------|----------|
| Wholesale eSIM cost (MVNO) | $0.50-1.50 per activation |
| Retail price (blended avg) | $10.50 (Standard $24, Plus $50, Lite $14) |
| COGS (wholesale + SMS/support + payment) | 30% of revenue = $3.15 |
| Gross margin | 70% = $7.35/activation |
| CAC (target, organic-first) | $5/customer (partnerships + SEO) |
| LTV (repeat purchases, 2-3 trips/tourist) | $15-20/customer |
| Payback period | 3-4 months |

**[R1]**

### Revenue Projections

| Year | Tourists | eSIM Penetration | Activations | Revenue (70% margin) | Notes |
|------|----------|-----------------|-------------|-------------------|-------|
| **2026 (launch)** | 25M | 0.5% | 125K | $910K | Conservative; organic-first; partnerships early |
| **2027** | 28M | 2% | 560K | $4.1M | SEO compounds; Klook distribution; MVNO migration |
| **2028** | 30M | 4% | 1.2M | $8.8M | Paid ads tested; Korean expansion; affiliate scale |

**Breakeven timeline:** Y1 launch ($200K MVP + $50K operations) vs. $910K revenue = **breakeven month 4-5** (conservative estimate)

---

## 11. Open Questions & TBD Items

### Critical (Block Launch)
- [ ] **Positioning:** Hypothesis A ("Vietnam Business Travel Specialist") or B ("Reliability-First eSIM")?
- [ ] **Tagline:** Official one-liner for all campaigns?
- [ ] **Launch date:** Target month/quarter for public release?
- [ ] **Brand identity:** Logo, primary color, typography finalized?
- [ ] **Korean launch timing:** Concurrent with EN or 3-month delay?

### Important (Block Marketing)
- [ ] **Support model:** Hours of operation? Languages (EN + VI + KR minimal, or more)?
- [ ] **Viettel wholesale terms:** Exact $/GB cost, volume tiers, contract minimums?
- [ ] **Klook partnership feasibility:** Direct co-marketing deal, or wholesale-only?
- [ ] **Voice/SMS future:** Should v2 include voice calls for business travelers?
- [ ] **Affiliate commission:** Final %, bonus structure, partner agreement template?

### Nice-to-Have (Defer)
- [ ] Physical SIM backup strategy for older devices
- [ ] Influencer/creator partnerships (finalize in Phase 2)
- [ ] Payment processor alternatives (PayPal, local Vietnam options)
- [ ] GDPR/extended data compliance review
- [ ] Corporate bulk purchasing (SAP Concur integration roadmap)

---

## 12. Next Steps

1. **User decision on positioning** (Hypothesis A or B) — guides all downstream decisions
2. **Tagline + launch date** — roadmap works backward from go-live
3. **Brand visual identity workshop** — logo, colors, fonts; approve interim or commission final
4. **Resolve Korean market timing** — concurrent or phased
5. **Phase 1 kickoff:**
   - Viettel/MobiFone wholesale negotiation (Q1-Q2 2026)
   - Website MVP + Stripe integration (Q1-Q2)
   - Content foundation + SEO launch (ongoing)
   - LinkedIn founder launch (Q2)
   - Soft launch to personal network + beta (Q3)

---

## Appendix: Research Evidence

**All data cited from 5 complete research reports:**
- **[R1]** `researcher-260414-1930-esim-market.md` — Global + VN eSIM landscape, market sizing, pricing, device compatibility, regulatory
- **[R2]** `researcher-260414-1930-competitors.md` — 10 competitor teardown, positioning map, gap analysis, TAM breakdown
- **[R3]** `researcher-260414-1930-inbound-vn-tourism.md` — Arrivals 2025-2026, source markets, connectivity behavior, seasonality, purchase channels
- **[R4]** `researcher-260414-1930-persona-journey.md` — 5 personas (business traveler, digital nomad, backpacker, couple, east asian tourist), decision journeys, VOC quotes
- **[R5]** `researcher-260414-1930-pricing-channels-regulatory.md` — Pricing benchmarks, channel analysis, regulatory framework, KYC requirements, MVNO licensing

---

**Document owner:** Product lead  
**Last review:** 2026-04-14  
**Next review:** Upon positioning decision + brand finalization
