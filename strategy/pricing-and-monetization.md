# SignatureCraft — Pricing & Monetization Strategy

## Pricing Tiers

### Free — $0/forever

**Purpose:** Maximum top-of-funnel acquisition. Every free user is a walking billboard (badge in signature) and a potential conversion.

**Includes:**
- 1 signature
- 3 basic templates (1 classic, 1 modern, 1 minimal)
- Standard fields: name, title, company, phone, email, website
- Mobile-responsive output
- Copy-to-clipboard and install instructions for Gmail, Outlook, Apple Mail
- "Made with SignatureCraft" badge with link (non-removable)

**Limitations:**
- No custom colors (uses template defaults)
- No social media icons
- No banner image or CTA
- No appointment/booking link
- No headshot upload (text-only on free templates)
- SignatureCraft badge required

**Why this works:** The free tier must be genuinely useful — not a crippled demo. A user should be able to create a real signature they'd actually use. The badge creates viral distribution, and the limitations create natural upgrade triggers when the user wants "just one more thing" (custom colors, a headshot, social links).

---

### Pro — $4/month or $39/year

**Purpose:** Core revenue driver. This is where solo professionals land. The price is low enough to be an impulse purchase and high enough to build meaningful MRR at scale.

**Includes everything in Free, plus:**
- Unlimited signatures (for multiple email accounts, aliases, or seasonal variations)
- Full template library (30+ templates including all industry-specific designs)
- Custom brand colors (pick any primary, accent, and text color)
- Headshot / profile photo upload with auto-crop and optimization
- Social media icons (LinkedIn, Twitter/X, Instagram, Facebook, YouTube, TikTok, GitHub, custom URL)
- Banner image (promotional banners, seasonal graphics, event announcements)
- Appointment / booking link (integrated CTA button: "Book a Meeting", "Schedule a Call", etc.)
- Custom CTA button (text + URL, any label)
- No SignatureCraft badge
- Priority email support
- Signature analytics (views and clicks — basic)

**Upgrade triggers from Free:**
- "I want to add my headshot" → Pro
- "I want to match my brand colors" → Pro
- "I want to remove the badge" → Pro
- "I want social media icons" → Pro
- "I need more than one signature" → Pro

---

### Team — $12/month or $99/year

**Purpose:** Higher ARPU tier for small businesses with 2+ people. Centralized management justifies the price jump.

**Includes everything in Pro, plus:**
- Centralized signature management dashboard
- Up to 50 team members (additional members at $2/user/month)
- Brand controls: lock colors, fonts, logo, and template to enforce brand consistency
- Deploy to team members: generate and distribute signatures via email or direct link
- Bulk signature generation from CSV upload (name, title, phone, email → batch generate)
- Signature update propagation: edit the template once, regenerate all team signatures
- Team analytics dashboard: aggregate views, clicks, and engagement across all team signatures
- Banner campaign management: schedule and rotate promotional banners across team signatures
- Admin role + member roles (admins control templates; members can edit their own details within locked parameters)
- Priority support with live chat during business hours

**Upgrade triggers from Pro:**
- "I need to set up signatures for my whole team" → Team
- "I want everyone's signature to match our brand" → Team
- "I keep having to recreate signatures when someone joins" → Team
- "I want to run a promotion across all our email signatures" → Team

---

## Stripe Integration Plan

### Technical Architecture

```
User signs up (email + password or Google OAuth)
    ↓
Free tier activated immediately (no payment required)
    ↓
User clicks "Upgrade to Pro" or "Upgrade to Team"
    ↓
Stripe Checkout Session created (server-side)
    ↓
User completes payment on Stripe-hosted checkout
    ↓
Stripe webhook (checkout.session.completed) → activate subscription
    ↓
Stripe manages recurring billing, invoices, receipts
    ↓
Stripe webhook (invoice.payment_failed) → grace period → downgrade
```

### Stripe Products and Prices

Create these in Stripe Dashboard or via API:

| Product | Price ID (Monthly) | Price ID (Annual) |
|---------|-------------------|-------------------|
| Pro | $4/month recurring | $39/year recurring |
| Team | $12/month recurring | $99/year recurring |

### Key Webhooks to Handle

1. **`checkout.session.completed`** — Activate subscription, store Stripe customer ID and subscription ID in database.
2. **`invoice.payment_succeeded`** — Confirm renewal, extend access.
3. **`invoice.payment_failed`** — Send failed payment email. Enter 7-day grace period. Retry automatically via Stripe Smart Retries.
4. **`customer.subscription.updated`** — Handle plan changes (upgrade/downgrade).
5. **`customer.subscription.deleted`** — Downgrade to free tier. Preserve user data but disable Pro/Team features.

### Customer Portal

Use Stripe Customer Portal for self-service:
- Update payment method
- View billing history and download invoices
- Cancel subscription
- Switch between monthly and annual billing

This eliminates the need to build billing management UI. Link to portal from the SignatureCraft account settings page.

### Implementation Steps

1. Create Stripe account and products/prices
2. Install `stripe` npm package
3. Build server-side endpoints: `/api/create-checkout-session`, `/api/webhook`, `/api/create-portal-session`
4. Set up webhook endpoint in Stripe dashboard
5. Add upgrade buttons in the editor that trigger checkout
6. Store subscription status in user record (database)
7. Gate features based on subscription tier
8. Test with Stripe test mode, then go live

---

## Free Trial Strategy

### Recommendation: No Free Trial for Pro. Use Free Tier Instead.

**Reasoning:**
- The free tier IS the trial. Users experience the product with zero risk.
- Free trials create friction (require payment info upfront) and anxiety ("will I forget to cancel?").
- The free tier creates ongoing value (viral badge) even if the user never upgrades.
- Upgrade happens when the user hits a natural limit, not when a timer expires.

**Exception — Team Plan Free Trial:**
- Offer a 14-day free trial of the Team plan, requiring payment info upfront.
- Rationale: Team features (centralized management, deploy to members) can't be evaluated without actually using them. A time-limited trial makes sense here.
- After 14 days: auto-convert to paid or downgrade to Pro (not Free — they've already paid for Pro-level features if they were on Pro before).

### Trial Flow for Team Plan

```
User is on Pro plan
    ↓
Clicks "Try Team Free for 14 Days"
    ↓
Stripe Checkout Session with trial_period_days: 14
    ↓
Team features activated immediately
    ↓
Day 12: reminder email ("Your Team trial ends in 2 days")
    ↓
Day 14: Stripe charges first payment → full Team access continues
    OR
Day 14: User cancels → revert to Pro plan
```

---

## Annual Discount Strategy

### Pricing Psychology

| Plan | Monthly | Annual | Annual Monthly Equivalent | Savings | Savings % |
|------|---------|--------|---------------------------|---------|-----------|
| Pro | $4/mo | $39/yr | $3.25/mo | $9/year | 19% |
| Team | $12/mo | $99/yr | $8.25/mo | $45/year | 31% |

### Why These Numbers

- **Pro annual at $39:** Just under $40 — a psychological barrier. Feels like "about $3/month." The 19% discount is enough to be compelling without being so steep that monthly feels like a rip-off.
- **Team annual at $99:** Under $100. The 31% discount is more aggressive because Team customers are higher-value and worth locking in for a year. The dollar savings ($45/year) is meaningful enough to highlight.

### Annual Conversion Tactics

1. **Default to annual on the pricing page.** Show annual prices first with a toggle to monthly. The annual price looks cheaper at first glance.
2. **Show the savings.** Display "Save $9/year" or "Save 19%" next to the annual option. Use the amber/gold accent color for the savings badge.
3. **Monthly → Annual nudge.** After 2 months on a monthly plan, show an in-app prompt: "Switch to annual and save $9/year. That's a free month."
4. **Annual-only perks (optional, Phase 2).** Consider offering annual subscribers a small extra: early access to new templates, or a one-time branded email banner design.

---

## Conversion Optimization

### Free → Pro Conversion Funnel

**Target conversion rate:** 3–5% of free users convert to Pro within 90 days.

#### Trigger Points (in-app moments that drive upgrades)

1. **Template selection:** User browses templates, sees "Pro" badges on most options. Clicking a Pro template shows a preview with an upgrade CTA overlay.
2. **Color customization:** User tries to change colors on the free tier. Show the color picker as disabled with a lock icon and "Upgrade to Pro to customize colors."
3. **Social icons:** User sees the social icons section but it's locked. Show greyed-out icons with "Add your LinkedIn, Twitter, and more — available in Pro."
4. **Badge removal:** The "Powered by SignatureCraft" badge is visible in the preview. Small "Remove badge" link opens upgrade modal.
5. **Second signature:** User tries to create a second signature. "You've used your free signature. Upgrade to Pro for unlimited signatures."

#### Upgrade UX

- Never block the user. Always let them finish creating their signature, then show the upgrade prompt.
- Use a slide-up modal, not a full-page redirect. Keep the signature visible in the background.
- One-click upgrade: "Upgrade to Pro — $4/month" button that goes directly to Stripe Checkout.
- Show the value: "Unlock 30+ templates, custom colors, social icons, and remove the badge."

### Pro → Team Conversion Funnel

**Target conversion rate:** 5–10% of Pro users on business domains convert to Team within 6 months.

#### Trigger Points

1. **Multiple signatures:** Pro user creates 3+ signatures (likely for team members). Prompt: "Managing signatures for your team? Try Team for centralized management."
2. **Business email domain:** If the user's email is @company.com (not Gmail/Yahoo/etc.), show a subtle Team plan callout.
3. **Sharing behavior:** If a Pro user shares a signature link or exports for someone else, suggest Team.

### Pricing Page Optimization

1. **Highlight Pro as the recommended plan.** Use the amber/gold accent color, a "Most Popular" badge, and slightly larger card.
2. **Anchor to competitors.** Subtle comparison: "Premium signatures from $4/month (competitors charge $6–10)."
3. **Social proof.** Show number of signatures created ("50,000+ signatures generated"), testimonials from recognizable industries.
4. **FAQ section.** Address objections: "Can I cancel anytime?" (Yes), "Does it work with Gmail?" (Yes, and 20+ others), "Do I need to install anything?" (No).
5. **Money-back guarantee.** 30-day no-questions-asked refund policy. Reduces risk perception. Very few people actually request refunds for $4/month products, but the guarantee increases conversion significantly.

### Churn Reduction

1. **Cancellation flow:** When a user cancels, show a brief survey (1 question: why are you leaving?) and offer alternatives:
   - "Too expensive?" → Offer annual plan at discounted rate
   - "Not using it enough?" → Offer a 1-month pause
   - "Missing a feature?" → Log the request, offer to notify when it's available
2. **Win-back email:** 30 days after cancellation, send a "We miss you" email with any new features or templates added since they left.
3. **Annual lock-in:** Push annual plans aggressively. Annual subscribers churn at ~50% the rate of monthly subscribers.
4. **Feature drip:** Release new templates monthly. Send a "New template" email to Pro/Team subscribers to reinforce value.

---

## Revenue Milestones and Metrics

### Key Metrics to Track

| Metric | Definition | Target |
|--------|-----------|--------|
| Free → Pro conversion | % of free users who upgrade within 90 days | 3–5% |
| Monthly churn (Pro) | % of Pro subscribers who cancel per month | < 5% |
| Monthly churn (Team) | % of Team subscribers who cancel per month | < 3% |
| ARPU | Average revenue per paying user | $5–6/month |
| LTV (Pro) | Lifetime value of a Pro subscriber | $60–80 |
| LTV (Team) | Lifetime value of a Team subscriber | $200–300 |
| CAC | Customer acquisition cost (paid channels) | < $15 |
| LTV:CAC ratio | Efficiency of growth spending | > 4:1 |
| Badge CTR | Click-through rate on "Made with SignatureCraft" badges | 0.1–0.5% |

### Revenue Formula

```
MRR = (Pro subscribers × $4) + (Team subscribers × $12)
     + (Annual Pro / 12 × $3.25) + (Annual Team / 12 × $8.25)

Target: $10,000 MRR by Month 12
```
