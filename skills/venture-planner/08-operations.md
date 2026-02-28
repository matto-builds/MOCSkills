# Phase 6 + Ongoing: Steady-State Operations — Detailed Breakdown

## Purpose
Define the recurring workstreams, decision rhythms, and operational systems needed to run and
grow the product post-launch. This is not one-time work — these are compounding systems that
turn data into decisions and decisions into growth.

**Entry criteria:** Stable iOS growth + retention; predictable release process.
**Exit criteria for Phase 6:** Sustainable growth model, clear roadmap for new features/wedges,
Android decision made.

## Phase 6: Steady-State + Expansion Tasks

### 6.1 Roadmap v2
**Owner:** Product
**Deliverable:** Next-phase roadmap covering new wedge expansion, retention deepening, and
monetization optimization.
**Dependencies:** Phase 5 scale/hold decision

**Roadmap inputs:**
- Beta and launch cohort data (what's working, what's not)
- User feedback themes (from support, reviews, community)
- Competitive moves (what have competitors shipped?)
- Experiment results (what have you learned?)
- Revenue and unit economics trends

### 6.2 Android Feasibility + ROI Decision
**Owner:** Eng
**Deliverable:** Decision document on whether and when to pursue Android.
**Dependencies:** 6.1 Roadmap v2

**Decision framework:**
- What % of target audience is Android? (varies enormously by market)
- What is iOS retention and monetization? (must be strong before splitting focus)
- Cross-platform vs native rebuild? (cost, timeline, quality tradeoffs)
- Team capacity: can you maintain iOS quality while building Android?
- Revenue opportunity vs opportunity cost of NOT building next iOS features

### 6.3 Platform Scalability + Cost Optimization
**Owner:** Eng
**Deliverable:** Infrastructure plan for next growth stage with cost projections.
**Dependencies:** Phase 5 launch hardening

### 6.4 Lifecycle LTV Model + Cohort Profitability
**Owner:** Data
**Deliverable:** Mature LTV model based on real cohort data, with profitability analysis by
acquisition channel.
**Dependencies:** Phase 5 North Star dashboard

### 6.5 Channel Scaling Playbook
**Owner:** Growth
**Deliverable:** Repeatable creative pipeline, budget rules, and scaling triggers for each channel.
**Dependencies:** Phase 5 launch campaign data

### 6.6 Brand System v2
**Owner:** Brand/Marketing
**Deliverable:** Evolved brand system including voice refinement, community presence, and
partnership identity (if relevant).
**Dependencies:** Phase 5 App Store listing final

### 6.7 Annual Privacy/Security Review
**Owner:** Legal/Privacy
**Deliverable:** Comprehensive review of data handling, vendor compliance, and policy accuracy.
**Dependencies:** Phase 5 public-facing policies

### 6.8 Community + Reputation Program
**Owner:** Ops/Support
**Deliverable:** Structured community program including moderation rules, ambassador program,
and review health management.
**Dependencies:** Phase 5 scaled support operations

## Go/No-Go Gate (end of Phase 6)
**Decision:** Expand scope (Android, new markets, new wedges) vs optimize core?

**Decision owners:** Product + Growth + Eng + Data

**Criteria:**
- Core flywheel strong (retention + monetization + distribution compounding)
- Unit economics understood and trending positive
- Operational maturity adequate for expansion

---

## Ongoing Operating Model

These are the recurring rhythms and systems that run continuously once the product is live.

### Weekly Rhythms

**Weekly Business Review (WBR)**
**Owner:** Product + Data
**Cadence:** Every week, same day, same time — non-negotiable

**WBR agenda:**
1. North Star Metric trend (this week vs last week vs 4-week average)
2. Acquisition: installs, install sources, CAC by channel
3. Activation: activation rate, time-to-value, onboarding funnel conversion
4. Retention: D1/D7/D30 cohort curves, this week's cohorts vs prior
5. Engagement: sessions per active day, core loop completion rate, notification metrics
6. Monetization: conversion rate, ARPU, churn rate, MRR/ARR
7. Top issues: crashes, support ticket themes, app store review themes
8. Actions: decisions made, owners assigned, deadlines set

**Rules:** Data-first, opinion-second. Every claim has a metric. Every issue has an owner.

**Experiment Review**
**Owner:** Data + Growth + Product
**Cadence:** Weekly (can combine with WBR or separate)

**Agenda:**
- Results from concluded experiments (with statistical rigor)
- Decisions: ship, iterate, or kill each experiment
- New experiments launching this week
- Experiment queue reprioritization

**Quality Review**
**Owner:** Eng + Ops
**Cadence:** Weekly

**Agenda:**
- Crash-free rate trend
- Performance metrics vs budgets
- Support ticket volume and top themes
- App store review sentiment and volume
- Incidents from past week (if any) and postmortem status

### Monthly Rhythms

**Roadmap Calibration**
**Owner:** Product
**Cadence:** Monthly

**Agenda:**
- Keep/kill/scale decisions on current bets
- Risk register review and update
- Roadmap reprioritization based on data
- Resource allocation adjustments

**Channel Scaling Review**
**Owner:** Growth
**Cadence:** Monthly

**Agenda:**
- CAC trends by channel (is efficiency improving or degrading?)
- Creative fatigue (are conversion rates declining?)
- ASO rank changes and keyword performance
- New channel opportunities to test
- Budget reallocation recommendations

**Pricing/Packaging Review**
**Owner:** Product + Data
**Cadence:** Monthly

**Agenda:**
- Offer and trial performance
- Churn reasons (from surveys, support, cancellation flow)
- Price elasticity data (from experiments)
- Competitive pricing changes
- Recommendations for pricing adjustments

### Quarterly Rhythms

**Strategy Reset**
**Owner:** Product + Growth + Eng
**Cadence:** Quarterly

**Agenda:**
- Are we hitting our North Star Metric trajectory?
- New wedge or market expansion opportunities
- Platform expansion decisions (Android, web, wearable)
- Brand evolution needs
- Team and resource planning for next quarter
- OKR or goal setting

**Privacy/Security Audit**
**Owner:** Legal/Privacy
**Cadence:** Quarterly

**Agenda:**
- Data retention compliance (is automated cleanup working?)
- Vendor review (are all third parties compliant with our privacy posture?)
- Policy accuracy (do our policies match our actual data handling?)
- Regulatory changes to monitor
- App Privacy label accuracy check

---

## North Star Metric + Input Metrics Framework

### North Star Metric

**Template:** "Weekly Active Users who complete [core value action] at least [N] times"

The NSM must:
- Reflect the core value the product delivers to users
- Be a leading indicator of revenue (not revenue itself)
- Be actionable (teams can influence it through their work)
- Be understandable (everyone on the team can explain it)

### Input Metrics Tree

The NSM is driven by input metrics across six categories. Track all of these — they're the
levers your team pulls to move the North Star.

**Acquisition:**
- Installs by source
- Install-to-signup rate
- Signup-to-activation rate (the critical bridge)

**Activation:**
- Activation rate (D0)
- Time-to-value (how long to reach activation event)
- Onboarding completion rate (by step)

**Retention:**
- D1, D7, D14, D30 retention (by cohort)
- Sessions per active day
- Core loop completion rate
- Return frequency (days between sessions)

**Engagement:**
- Notification opt-in rate
- Notification CTR (click-through rate)
- Notification-driven return rate
- Feature adoption rates (% of users who use each feature)

**Monetization:**
- Paywall view-to-trial conversion
- Trial-to-paid conversion
- ARPU (Average Revenue Per User)
- ARPDAU (Average Revenue Per Daily Active User)
- Monthly churn rate
- Refund rate
- Ad load impact on retention (if ad-supported)

**Distribution:**
- App Store impression → page view → install conversion
- ASO keyword rankings
- Ratings volume and average score
- Viral coefficient (if referral loop exists)
- Invite-to-activation rate

---

## Experimentation Governance

### Cadence
- Target: **1-3 experiments per week** once operations are stable
- Fewer during heavy feature work (dev resources are shared)
- Always have at least one experiment running (learning velocity matters)

### Roles
- **Data** defines metrics, minimum sample sizes, and statistical power checks
- **Product** owns experiment prioritization (which hypotheses to test)
- **Eng** owns safe rollout and rollback (feature flags, staged releases)
- **Growth** owns creative and channel experiments
- **Legal** reviews any experiments involving data collection, ad targeting, or claims changes

### Rules
- Every experiment has a written hypothesis before launch
- Minimum run time based on statistical power (Data determines this)
- Guardrail metrics are defined for every experiment (metrics that must not degrade)
- Experiments are killed early only if guardrail metrics are breached
- Results are documented and shared (even failures — especially failures)
- No overlapping experiments on the same surface without Data approval

### Experiment Types
- **Onboarding**: Flow variants, value messaging, step reduction
- **Retention**: Loop tuning, notification timing, re-engagement triggers
- **Monetization**: Paywall placement, pricing, trial length, offer copy
- **Growth**: ASO creative, ad creative, referral incentives, landing pages
- **Feature**: New features behind flags, progressive disclosure

---

## Operational Maturity Stages

**Stage 1 (0-1,000 users): Founder-led**
- Founder handles most operations personally
- Manual processes acceptable
- Focus on learning, not operational excellence
- WBR can be informal (but still weekly)

**Stage 2 (1,000-10,000 users): Tooling + automation**
- Automate repetitive tasks (canned responses, scheduled content, dashboards)
- Implement proper monitoring and alerting
- Establish formal WBR rhythm
- Consider first non-founder help (contractor or part-time)

**Stage 3 (10,000-100,000 users): Team + process**
- Dedicated functions (or dedicated time blocks for each function)
- Documented processes and playbooks
- SLAs for support and incident response
- Experimentation program running at cadence

**Stage 4 (100,000+ users): Scale + optimization**
- Specialized roles within functions
- Advanced analytics (predictive churn, LTV modeling, attribution modeling)
- Multiple growth channels operating simultaneously
- International expansion considerations

## Key Principle
Operations should generate product intelligence, not just handle logistics. Every support ticket,
every review, every analytics anomaly is a signal about what to build next. The operating model
exists to turn these signals into decisions and decisions into shipped improvements — faster
than your competitors can.
