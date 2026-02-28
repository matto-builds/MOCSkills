# Financial Modeling & Unit Economics — Detailed Breakdown

## Purpose
Build the financial foundation to understand viability, track performance, and make informed
investment decisions. This phase answers: "Can this be a viable business, and how much
will it cost to find out?"

**Timing note:** Financial modeling runs as a parallel workstream starting in Phase 1 (after
revenue model is designed) and iterates continuously as real data arrives from beta and launch.
Early models are rough — that's fine. They get refined as you gather real cohort data.

## Sub-Tasks

### 10.1 Unit Economics Model
**Deliverable:** A clear picture of the economics of acquiring and serving a single customer.

**Core metrics to calculate:**
- **CAC (Customer Acquisition Cost)**: Total acquisition spend ÷ new customers acquired
- **LTV (Lifetime Value)**: Average revenue per user × average customer lifespan
- **LTV:CAC ratio**: Target >3:1 for healthy economics, >1:1 minimum for viability
- **Payback period**: How many months until a customer's revenue covers their acquisition cost
- **Gross margin**: Revenue minus direct costs of serving the customer

**For subscription products:**
- Monthly churn rate → average customer lifespan (1 / churn rate)
- ARPU (Average Revenue Per User)
- Trial-to-paid conversion rate
- Annual vs monthly subscription split
- Expansion revenue (upgrades, add-ons)

**Build three scenarios:** Conservative, Base, Optimistic — with clear assumptions for each.

### 10.2 Cost Structure & Budget
**Deliverable:** A comprehensive cost breakdown covering pre-launch, launch, and ongoing operations.

**Pre-launch costs:**
- Development (agency, contractors, or team time valued)
- Design (brand, UI/UX)
- Legal (entity, IP, contracts)
- Infrastructure (domains, hosting, tools during development)
- Research (if paid user research)

**Ongoing fixed costs:**
- Hosting and infrastructure
- Third-party service subscriptions (analytics, email, support tools)
- App store fees (Apple 15-30%, Google 15-30%)
- Payment processing (typically 2.9% + $0.30)
- Insurance
- Accounting and bookkeeping

**Ongoing variable costs:**
- Marketing spend (tied to acquisition targets)
- Customer support (scales with user base)
- Content creation
- Contractor or freelancer costs

**Cost modeling tip:** Categorize costs as fixed vs variable, and model how total costs
change at 1K, 10K, and 100K users.

### 10.3 Revenue Projections
**Deliverable:** 12-month and 36-month revenue projections with growth assumptions.

**Model inputs:**
- Monthly new user acquisition (by channel)
- Conversion rates at each funnel stage
- Pricing and plan mix
- Churn rate by cohort
- Expansion revenue assumptions

**Model structure:**
- Monthly cohort-based model (each month's new users tracked separately)
- Show cumulative paying users (new adds minus churn)
- Revenue = paying users × ARPU
- Include seasonality if applicable

**Key outputs:**
- Monthly Recurring Revenue (MRR) trajectory
- Annual Recurring Revenue (ARR) projections
- Month-over-month growth rate
- Revenue concentration risk (any single source >30%?)

### 10.4 Cash Flow & Runway Analysis
**Deliverable:** A cash flow model showing when you need money and how long your current
resources last.

**Components:**
- Starting cash position
- Monthly cash inflows (revenue + any funding)
- Monthly cash outflows (all costs from 10.2)
- Net cash flow per month
- Cumulative cash position
- Months of runway remaining

**Key questions this answers:**
- When do you become cash-flow positive?
- If not yet profitable, how many months of runway remain?
- What level of revenue/users do you need to break even?
- When (if ever) do you need to raise money or inject capital?

### 10.5 Funding Strategy (if applicable)
**Deliverable:** A funding plan with milestones, targets, and investor materials.

**For bootstrapped ventures:**
- Revenue milestones that unlock reinvestment
- Personal runway and commitment timeline
- Revenue-based financing options
- When (if ever) to consider outside capital

**For venture-seeking ventures:**
- Funding stage and round size
- Use of funds breakdown
- Milestones to hit before raising
- Investor target list and outreach plan
- Pitch deck
- Financial model formatted for investor review
- Data room preparation

### 10.6 Pricing Sensitivity & Experimentation
**Deliverable:** A plan for testing and optimizing pricing.

**Pre-launch:**
- Competitive pricing analysis (from Phase 2)
- Willingness-to-pay research (from user interviews)
- Price anchoring strategy
- Launch pricing vs long-term pricing (introductory offers?)

**Post-launch:**
- A/B test pricing tiers
- Monitor price elasticity (do signups change with price changes?)
- Analyze conversion by price point
- Geographic pricing considerations
- Annual discount optimization
- Freemium boundary optimization (what moves users to paid?)

### 10.7 Lifecycle LTV Model + Cohort Profitability
**Deliverable:** An LTV model that evolves as real data replaces assumptions, plus
per-cohort profitability analysis.

**Lifecycle LTV model:**
- Calculate LTV by cohort (each month's new users tracked separately)
- Factor in: subscription revenue, churn rate, expansion revenue, refund rate
- Segment LTV by acquisition channel (paid users vs organic vs referral)
- Segment LTV by plan type (monthly vs annual, free vs paid)
- Update monthly as real cohort data matures

**Cohort profitability:**
- For each monthly cohort: total acquisition cost vs total lifetime revenue
- Time to cohort profitability (when does cumulative revenue exceed acquisition cost?)
- Best/worst performing cohorts and why (seasonal? channel? product changes?)
- Use cohort profitability to make channel investment decisions

### 10.8 Key Financial Metrics Dashboard
**Deliverable:** A real-time financial dashboard tracking business health.

**Metrics to track:**
- MRR / ARR
- MRR growth rate (month-over-month)
- Net revenue retention
- Gross margin
- CAC by channel
- LTV and LTV:CAC ratio
- Churn rate (user and revenue)
- Burn rate and runway
- Payback period

## Exit Criteria for This Phase
Before launch, you should have:
- [ ] Unit economics modeled with realistic assumptions
- [ ] Cost structure documented (pre-launch and ongoing)
- [ ] Revenue projections for at least 12 months
- [ ] Cash flow model showing runway or path to profitability
- [ ] Pricing strategy defined with plan to test post-launch
- [ ] Financial dashboard ready to track real data

## Common Pitfalls
- **Hockey stick projections**: Revenue doesn't go exponential just because your spreadsheet says so
- **Ignoring payment processing and app store fees**: These are 15-33% off the top
- **Underestimating CAC**: Early organic users are cheap — paid users are not
- **LTV fantasies**: New products don't know real LTV yet — use conservative estimates
- **No scenario planning**: Only modeling the optimistic case is planning to be surprised
- **Forgetting about taxes**: Revenue is not profit — model tax obligations
