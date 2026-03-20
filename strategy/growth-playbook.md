# SignatureCraft — Growth Playbook

## Growth Philosophy

SignatureCraft's growth engine is built on a simple flywheel:

**Free users create signatures → signatures include "Made with SignatureCraft" badge → badge generates impressions → impressions drive new users → some users upgrade to Pro → revenue funds paid acquisition → more users enter the flywheel.**

Every growth tactic should feed this loop. Paid acquisition jumpstarts it; organic and viral loops sustain it.

---

## Phase 1: Launch (Month 1–2)

### 1.1 Deploy and Go Live

**Infrastructure:**
- Deploy frontend on Netlify (static site + serverless functions)
- Backend API on Railway or Render (Node.js/Express)
- Database: PostgreSQL on Supabase or PlanetScale (MySQL)
- Stripe for payments
- Resend or Postmark for transactional email
- Cloudflare for CDN and DNS

**Launch checklist:**
- [ ] Core signature editor functional (create, preview, copy)
- [ ] 10+ templates live (3 free, 7+ Pro)
- [ ] Gmail, Outlook, Apple Mail install instructions
- [ ] Stripe checkout working (Pro monthly + annual)
- [ ] "Made with SignatureCraft" badge on free signatures
- [ ] Mobile-responsive signature output tested across clients
- [ ] Privacy policy, terms of service, cookie consent
- [ ] Google Analytics 4 + Plausible (privacy-friendly backup)
- [ ] Meta pixel and Google Ads conversion tracking installed

### 1.2 The "Powered By" Viral Badge

This is the single most important growth mechanism. Every free signature includes a small, tasteful badge:

```
Made with SignatureCraft ✦
```

Styled in the amber/gold accent (#E8A838) with a link to signaturecraft.com/?ref=badge.

**Math:** If a free user sends 30 emails/day, 20 business days/month = 600 impressions/month per user. At 500 free users in Month 1, that's 300,000 branded impressions/month. Even at a 0.1% CTR, that's 300 new visitors/month from badges alone — for free.

**Badge design principles:**
- Small enough to not be obnoxious (users will remove it if it's ugly)
- Attractive enough to look intentional (some users might even keep it on purpose)
- Clearly linked so curious recipients can click through
- UTM tagged for tracking: `?utm_source=badge&utm_medium=email&utm_campaign=signature`

### 1.3 Google Ads — Core Keywords

**Budget:** $500–1,000/month in Month 1–2. Scale based on CPA data.

**Core Keywords (high intent):**

| Keyword | Est. CPC | Est. Monthly Volume | Notes |
|---------|----------|---------------------|-------|
| email signature generator | $2–4 | 22,000 | Primary keyword. Bid aggressively. |
| free email signature generator | $1.50–3 | 12,000 | Lower intent but high volume. |
| email signature maker | $2–3.50 | 8,000 | Alternative phrasing. |
| gmail signature generator | $2–4 | 6,500 | Platform-specific. High conversion intent. |
| outlook signature generator | $2–3.50 | 4,500 | Platform-specific. |
| professional email signature | $1.50–3 | 14,000 | Informational + transactional mix. |
| create email signature | $2–4 | 9,000 | Action-oriented. |
| email signature template | $1.50–3 | 18,000 | Template seekers. |

**Industry Long-Tail Keywords (lower CPC, higher conversion):**

| Keyword | Est. CPC | Est. Volume | Notes |
|---------|----------|-------------|-------|
| real estate email signature | $1.50–3 | 2,400 | Highest-value industry segment |
| lawyer email signature | $2–4 | 1,300 | High willingness to pay |
| medical email signature | $1.50–3 | 800 | Professional requirement |
| email signature for small business | $1.50–3 | 1,600 | Strong buyer intent |
| email signature with logo | $1–2.50 | 3,600 | Feature-specific, Pro upsell |
| email signature with headshot | $1–2 | 1,200 | Feature-specific, Pro upsell |

**Ad copy framework:**
- Headline 1: "Professional Email Signature in 60s"
- Headline 2: "Free — No Signup Required"
- Headline 3: "30+ Templates for Every Industry"
- Description: "Create a polished, mobile-responsive email signature. Pick a template, add your info, copy to Gmail or Outlook. Free forever or upgrade to Pro for $4/mo."

**Landing page strategy:**
- Generic keyword → homepage
- Industry keywords → industry-specific landing page
- Platform keywords (Gmail, Outlook) → platform-specific landing page with install instructions

**Target CPA:** $5–10 for a free user, $15–25 for a Pro conversion.

### 1.4 SEO Foundation

**Technical SEO:**
- Server-side rendering or static generation (Next.js SSG/ISR) for fast load times
- Proper meta tags, Open Graph, Twitter Cards on every page
- Sitemap.xml and robots.txt
- Schema markup (SoftwareApplication, FAQ, HowTo)
- Core Web Vitals: LCP < 2.5s, FID < 100ms, CLS < 0.1

**Content pages to launch with:**
- Homepage (targets "email signature generator")
- 10 industry landing pages (see industry-pages-plan.md)
- "How to add a signature in Gmail" (how-to guide)
- "How to add a signature in Outlook" (how-to guide)
- "How to add a signature in Apple Mail" (how-to guide)
- "Email signature best practices" (pillar content)
- "Email signature examples" (gallery + templates)

**Link building (Month 1–2):**
- Submit to directories: Capterra, G2, GetApp, SaaSHub, AlternativeTo, Product Hunt
- Founder's personal network: LinkedIn posts, Twitter/X threads
- Guest posts on small business and productivity blogs
- HARO (Help a Reporter Out) responses for email/branding topics

### 1.5 Product Hunt Launch

**Timing:** Launch on a Tuesday or Wednesday (highest traffic days). Avoid major holidays or Apple/Google event days.

**Preparation:**
- Build a "Coming Soon" page 2 weeks before launch to collect emails
- Recruit 50+ upvotes from personal network (friends, colleagues, existing users) for launch day
- Prepare: tagline, description, 4 product screenshots, maker video (60-second Loom showing the product in action)
- Have the founder respond to every comment within 1 hour

**Product Hunt copy:**
- Tagline: "Professional email signatures in 60 seconds — no signup needed"
- First comment (by maker): Explain the origin story, why you built it, and what makes it different. Be genuine, not salesy.

**Goal:** Top 5 of the day. This alone can drive 1,000–5,000 visits and 200–500 free signups.

### 1.6 Directory and Marketplace Submissions

| Platform | Type | Cost | Expected Impact |
|----------|------|------|-----------------|
| Product Hunt | Launch platform | Free | 1,000–5,000 visits |
| Capterra | Software directory | Free listing | Ongoing organic leads |
| G2 | Software directory | Free listing | Trust signal + SEO |
| GetApp | Software directory | Free listing | Organic leads |
| AlternativeTo | Alternative finder | Free | Traffic from competitor searches |
| SaaSHub | SaaS directory | Free | SEO backlink + traffic |
| AppSumo | Deal marketplace | Revenue share | Burst of users (consider a lifetime deal) |
| BetaList | Beta/launch platform | $129 | Early adopter traffic |
| Hacker News (Show HN) | Community | Free | Developer audience |

**AppSumo consideration:** A lifetime deal ($49–79 for lifetime Pro access) can generate a burst of 500–2,000 users and $25,000–75,000 in revenue. The trade-off: these users never pay again. It's worth doing IF you need the cash and user base to hit critical mass. Structure it as a limited-time offer (500 codes maximum) to prevent over-dilution of recurring revenue.

---

## Phase 2: Scale (Month 3–4)

### 2.1 International Expansion

**Languages to add (in priority order):**

| Language | Market Size | Effort | Notes |
|----------|------------|--------|-------|
| Spanish | 500M+ speakers | Medium | Latin America + Spain. Huge underserved market for email signature tools. |
| French | 300M+ speakers | Medium | France, Canada, West Africa. Strong professional culture. |
| German | 100M+ speakers | Medium | Germany, Austria, Switzerland. High willingness to pay for B2B tools. |

**Implementation:**
- UI strings in i18n files (react-intl or next-intl)
- Translated templates with culturally appropriate layouts (e.g., German business signatures tend to include legal registration numbers)
- Localized landing pages for SEO (`/es/`, `/fr/`, `/de/`)
- Localized Google Ads campaigns
- Currency display: show EUR for European users, USD for others

**Effort estimate:** 1–2 weeks per language for UI translation. Template adaptation requires a native speaker review.

### 2.2 Team Plan Features

The Team plan ($12/month) is where ARPU really improves. Build the features that justify the price:

**Month 3:**
- Centralized dashboard: admin creates and manages all team signatures
- Brand controls: lock logo, colors, and template across the team
- Bulk generation: upload a CSV (name, title, email, phone) → generate all signatures at once

**Month 4:**
- Deploy to team: generate install links or email instructions to each team member
- Banner campaigns: add a promotional banner to all team signatures, schedule rotation
- Basic analytics: total views and clicks across all team signatures

### 2.3 Scale Google Ads

By Month 3, you'll have CPA data from Month 1–2. Use it to optimize:

**Scaling framework:**
1. Identify keywords with CPA < $10 for free signups. Double the budget on those.
2. Pause keywords with CPA > $25 for free signups (unless Pro conversion rate is high).
3. Add industry-specific campaigns as landing pages go live.
4. Test Performance Max campaigns for broader reach.
5. Start remarketing: show ads to users who visited but didn't create a signature, and to free users who haven't upgraded.

**Budget:** Scale to $2,000–5,000/month if CAC remains profitable (LTV:CAC > 3:1).

### 2.4 Content Marketing

**Blog strategy: "Best email signature examples for [industry]"**

These posts serve dual purposes: they rank for long-tail SEO keywords AND they drive users to the industry-specific templates.

**Content calendar:**

| Month | Post | Target Keyword | Est. Volume |
|-------|------|---------------|-------------|
| 3 | Best email signature examples for real estate agents | real estate email signature examples | 1,900 |
| 3 | How to create a professional email signature (2026 guide) | how to create email signature | 8,100 |
| 3 | Email signature design: dos and don'ts | email signature design | 5,400 |
| 4 | Best email signature examples for lawyers | lawyer email signature examples | 720 |
| 4 | Gmail signature setup guide (with screenshots) | how to add signature in gmail | 33,000 |
| 4 | Outlook signature setup guide | how to set email signature in outlook | 18,000 |
| 4 | Email signature size guide (dimensions, file sizes) | email signature size | 4,400 |

**Content format:** Each post should include real screenshot examples, a step-by-step guide, and a clear CTA to the SignatureCraft editor with a relevant template pre-selected.

### 2.5 Partner with Email Marketing Tools

**Cross-promotion targets:**

| Partner | Type | Pitch |
|---------|------|-------|
| Mailchimp / Brevo | Email marketing | "Your users already send emails — they need signatures. Feature us in your integrations directory." |
| Calendly / Cal.com | Scheduling | "Signatures include booking links. Let's co-promote." |
| Freshworks / Zoho | CRM + email | "Help your users set up professional signatures for their business email." |
| Google Workspace Marketplace | Distribution | List as a Google Workspace add-on for Gmail signatures. |
| Microsoft AppSource | Distribution | List as an Outlook add-in. |

**Integration approach:** Build simple integrations (e.g., "Import contacts from Google Workspace" for the Team plan) that justify listing in partner directories.

---

## Phase 3: Expand (Month 5–6)

### 3.1 Launch First Upsell Product

**Meeting Scheduler** (see upsell-roadmap.md for details).

The scheduler is the first upsell because it integrates directly into the signature's CTA button. Every signature with "Book a Meeting" becomes a distribution channel for the scheduler.

**Launch plan:**
- Announce to existing Pro users via email: "Your signature's meeting link now has a built-in scheduler."
- Offer first month free to existing Pro users
- Create a "Pro Plus" bundle: $14/month for Pro signature + Scheduler
- Update the pricing page with the new tier

### 3.2 API for Developers

**Use case:** Companies that want to programmatically generate signatures for their employees via their own HR or onboarding tools.

**API features:**
- Create signature from JSON payload (name, title, company, etc.)
- Select template by ID
- Return HTML signature
- Batch generation endpoint

**Pricing:** $0.10 per signature generated, or $49/month for unlimited API access.

**Distribution:** Developer blogs, API directories (RapidAPI, Postman API Network), integrations marketplace.

### 3.3 Shopify App

**Concept:** "Professional email signatures for Shopify store owners." One-click import of store name, logo, and contact info from Shopify. Templates designed for e-commerce (include store link, shipping policy link, social media).

**Distribution:** Shopify App Store (free to list, Shopify takes 20% of revenue from app store sales).

**Pricing:** $4/month (same as Pro) billed through Shopify.

### 3.4 WordPress Plugin

**Concept:** WordPress plugin that adds a "Create Your Email Signature" widget or page to any WordPress site. Useful for membership sites, business directories, or companies that want their team to self-serve signatures.

**Distribution:** WordPress Plugin Directory (free to list).

**Pricing:** Free plugin that connects to SignatureCraft accounts. Drives signups and Pro conversions.

### 3.5 Affiliate Program

**Structure:**
- 30% recurring commission on all referrals (standard for SaaS)
- 90-day cookie window
- Minimum payout: $50
- Monthly payouts via PayPal or Stripe Connect

**Affiliate targets:**
- Productivity bloggers and YouTubers
- Small business coaches and consultants
- Email marketing bloggers
- Real estate coaches (real estate agents are our top target industry)
- Web designers who set up email for clients

**Tools:** Use Rewardful, PartnerStack, or FirstPromoter to manage the affiliate program.

---

## Revenue Projections

### Month-by-Month Model

**Assumptions:**
- Free → Pro conversion: 2% Month 1–2, ramping to 4% by Month 6
- Monthly churn (Pro): 6% Month 1–3, improving to 4% by Month 6
- Organic growth accelerates as SEO content ranks (Month 4+)
- Badge viral loop kicks in at Month 3+ (lagging indicator)
- Paid acquisition CPA: $8 per free user, $20 per Pro conversion

| Month | New Free Users | Cumulative Free | New Pro | Churned Pro | Active Pro | Pro MRR | Team Subs | Team MRR | Total MRR |
|-------|---------------|-----------------|---------|-------------|------------|---------|-----------|----------|-----------|
| 1 | 500 | 500 | 10 | 0 | 10 | $40 | 0 | $0 | **$40** |
| 2 | 1,500 | 2,000 | 40 | 1 | 49 | $196 | 1 | $12 | **$208** |
| 3 | 3,000 | 5,000 | 100 | 3 | 146 | $584 | 3 | $36 | **$620** |
| 4 | 4,000 | 9,000 | 140 | 7 | 279 | $1,116 | 6 | $72 | **$1,188** |
| 5 | 4,500 | 13,500 | 170 | 13 | 436 | $1,744 | 10 | $120 | **$1,864** |
| 6 | 5,500 | 19,000 | 220 | 20 | 636 | $2,544 | 16 | $192 | **$2,736** |
| 7 | 5,000 | 24,000 | 200 | 25 | 811 | $3,244 | 22 | $264 | **$3,508** |
| 8 | 5,000 | 29,000 | 200 | 32 | 979 | $3,916 | 28 | $336 | **$4,252** |
| 9 | 5,500 | 34,500 | 220 | 39 | 1,160 | $4,640 | 35 | $420 | **$5,060** |
| 10 | 5,500 | 40,000 | 220 | 46 | 1,334 | $5,336 | 42 | $504 | **$5,840** |
| 11 | 5,000 | 45,000 | 200 | 53 | 1,481 | $5,924 | 48 | $576 | **$6,500** |
| 12 | 5,000 | 50,000 | 200 | 59 | 1,622 | $6,488 | 55 | $660 | **$7,148** |

### Year 1 Summary

| Metric | Value |
|--------|-------|
| Total free users | 50,000 |
| Active Pro subscribers | ~1,622 |
| Active Team subscribers | ~55 |
| Month 12 MRR | ~$7,148 |
| ARR run rate | ~$85,776 |
| Total Year 1 revenue (cumulative MRR) | ~$38,000–42,000 |

### Revenue Upside Scenarios

**With upsell products (Month 6+):**
Add 15–25% to MRR from Meeting Scheduler and Business Card Generator. Month 12 MRR could reach $8,500–9,000.

**With AppSumo launch (Month 2–3):**
A successful AppSumo deal could add $25,000–50,000 in one-time revenue but cannibalize some recurring conversions.

**With aggressive SEO (Month 6+):**
If industry landing pages rank well, organic traffic could double free user acquisition. This pushes Month 12 MRR toward $10,000+.

### Expense Model

| Category | Month 1–2 | Month 3–6 | Month 7–12 |
|----------|-----------|-----------|------------|
| Hosting (Netlify + API server) | $20/mo | $50/mo | $100/mo |
| Database (Supabase/PlanetScale) | $25/mo | $25/mo | $50/mo |
| Email (Resend/Postmark) | $0/mo | $20/mo | $40/mo |
| Stripe fees (2.9% + 30¢) | ~$5/mo | ~$30/mo | ~$200/mo |
| Google Ads | $500–1,000/mo | $2,000–4,000/mo | $3,000–5,000/mo |
| Domain + CDN | $20/mo | $20/mo | $20/mo |
| Tools (analytics, email marketing) | $50/mo | $100/mo | $150/mo |
| **Total monthly cost** | **~$650–1,150** | **~$2,250–4,250** | **~$3,550–5,550** |

**Break-even point:** When MRR exceeds monthly costs. At $3,000–5,000/month in costs and the revenue ramp above, break-even (excluding founder time) is around Month 6–8.

---

## Growth Channels Ranked by Priority

| Priority | Channel | Cost | Expected Impact | Timeline |
|----------|---------|------|-----------------|----------|
| 1 | Badge viral loop | Free | Compounds over time. 300K+ impressions/month by Month 6 | Immediate |
| 2 | Google Ads (core keywords) | $500–5,000/mo | Direct, measurable conversions | Month 1+ |
| 3 | SEO (industry pages) | Time only | Long-term organic traffic. 5,000+ visits/month by Month 6 | Month 2–6 |
| 4 | Product Hunt | Free | One-time burst. 1,000–5,000 visits | Month 1 |
| 5 | Content marketing (blog) | Time only | SEO + thought leadership. Compounds. | Month 3+ |
| 6 | Directory listings | Free–$129 | Steady trickle of qualified leads + backlinks | Month 1–2 |
| 7 | Google Ads (long-tail) | $500–2,000/mo | Lower CPC, higher conversion rate | Month 2+ |
| 8 | Partnerships | Time only | Co-promotion with complementary tools | Month 4+ |
| 9 | Affiliate program | 30% rev share | Scales with affiliate network size | Month 5+ |
| 10 | AppSumo | Rev share | One-time cash injection + users | Month 2–3 |
| 11 | Shopify App Store | 20% rev share | E-commerce niche distribution | Month 5+ |
| 12 | WordPress Plugin | Free | Developer distribution | Month 5+ |

---

## Key Growth Metrics Dashboard

Track these weekly:

| Metric | How to Measure | Target (Month 6) |
|--------|---------------|------------------|
| New free signups | Analytics events | 5,000+/month |
| Free → Pro conversion rate | Stripe + analytics | 4% within 90 days |
| Pro monthly churn | Stripe subscription data | < 5% |
| Badge click-through rate | UTM tracking | 0.1–0.3% |
| Google Ads CPA (free signup) | Google Ads + conversion tracking | < $8 |
| Google Ads CPA (Pro conversion) | Google Ads + Stripe attribution | < $20 |
| Organic traffic | Google Search Console | 10,000+ visits/month |
| Top SEO positions | Google Search Console | 3+ keywords in top 10 |
| NPS score | In-app survey (quarterly) | > 50 |
| Time to first signature | Analytics events | < 90 seconds |
