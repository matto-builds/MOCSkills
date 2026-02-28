# Phase 1: Strategy, Positioning & Product Definition — Detailed Breakdown

## Purpose
Lock the PRD, UX direction, retention loops, notifications strategy, monetization approach,
and measurement plan — everything needed to enable architecture and build. This phase answers:
"What exactly are we building, how does it retain users, and how do we measure success?"

**Critical dependency:** Phase 0 Go/No-Go must be passed. Wedge selected, baseline risks identified.
**Exit criteria:** PRD signed, UX direction approved, loops + notifications strategy defined,
monetization plan defined, measurement plan finalized.

## Sub-Tasks

### 1.1 Customer Promise + "Why Us" Narrative
**Owner:** Product
**Deliverable:** A one-page narrative that articulates the customer promise and competitive
positioning in plain language. This becomes the North Star for all product decisions.
**Dependencies:** Phase 0 positioning + messaging pillars

### 1.2 PRD v1 (Product Requirements Document)
**Owner:** Product
**Deliverable:** A complete PRD covering MVP scope, explicit non-goals, success metrics,
edge cases, and acceptance criteria.
**Dependencies:** Phase 0 MVP storyboard + user journeys

**PRD must include:**
- Problem statement (from validated research)
- Target persona (from JTBD selection)
- MVP feature scope (Must have / Should have / Won't have)
- Non-goals (what we are explicitly NOT building in v1)
- Success metrics (activation rate, retention targets, monetization targets)
- Edge cases and error states
- Assumptions and risks
- Open questions to resolve during build

### 1.3 Design Principles + UX Direction Pack
**Owner:** Design
**Deliverable:** Information architecture, interaction model, and design system direction
that guides all design work.
**Dependencies:** 1.2 PRD v1

**Components:**
- 3-5 design principles (e.g., "Earn trust before asking for anything")
- Information architecture (how content and features are organized)
- Interaction model (navigation patterns, gesture conventions)
- Design system direction (visual style, component approach)
- Platform conventions to follow (iOS HIG, Material Design)

### 1.4 Retention Loops Design
**Owner:** Product
**Deliverable:** A documented retention system covering habit formation, triggers, rewards,
and progression mechanics.
**Dependencies:** 1.2 PRD v1

**Retention mechanism types** (choose primary + supporting):
- **Content loop**: New content creates reasons to return (feed, recommendations)
- **Utility loop**: Recurring need brings users back (tracking, tools)
- **Social loop**: Other people create reasons to return (social proof, competition)
- **Progress loop**: Advancement and achievement drive return (streaks, levels, goals)
- **Identity loop**: Product becomes part of how user sees themselves
- **Habit loop**: Time-based triggers create automatic behavior (daily check-in)

**Design the loop:**
- **Trigger**: What brings the user back? (push notification, email, internal motivation)
- **Action**: What do they do when they return?
- **Variable reward**: What's different each time? (progress, new content, social)
- **Investment**: What do they put in that makes leaving harder? (data, streaks, community)

### 1.5 Notifications Strategy
**Owner:** Product
**Deliverable:** A notification strategy covering permission moment, cadence, personalization,
and guardrails.
**Dependencies:** 1.4 Retention loops design

**Decisions to make:**
- **Permission moment**: When do we ask for notification permission? (After activation,
  never on first launch. User must see value first.)
- **Cadence rules**: Maximum notifications per day/week by type
- **Personalization**: How do notifications adapt to user behavior?
- **Quiet hours**: Respect user time (no notifications between 10pm-8am)
- **Relevance rules**: Only notify when there's genuine value (not manufactured urgency)
- **Opt-out granularity**: Can users control which notification types they receive?

**Notification types to plan:**
- Transactional (confirmations, completions)
- Engagement (streaks, progress, milestones)
- Re-engagement (lapsed user nudges)
- Social (if applicable: friend activity, challenges)
- Marketing (new features, offers) — use sparingly

### 1.6 Paywall + Monetization Strategy Decision Doc
**Owner:** Product
**Deliverable:** A decision document specifying the monetization model, pricing, paywall
placement, and a pricing test plan.
**Dependencies:** 1.2 PRD v1

**Decisions to make:**
- Monetization model: subscription vs IAP vs ads vs freemium (and why)
- Free vs paid boundary: What's in the free experience? What's locked?
- Paywall placement: Where in the user journey does the paywall appear?
  (After activation? During onboarding? After N free uses?)
- Pricing: Specific price points with competitive context
- Billing: Monthly, annual, or both? Annual discount percentage?
- Trial: Free trial? How long? What's included?
- Pricing test plan: What pricing experiments to run post-launch?

**Critical principle:** Monetization should not undermine retention. Test whether paywall
placement affects D7/D30 retention before committing.

### 1.7 Event Taxonomy + Analytics Spec
**Owner:** Data
**Deliverable:** A complete event taxonomy defining every event to track, with properties,
naming conventions, and identity resolution approach.
**Dependencies:** 1.2 PRD v1

**Taxonomy structure:**
- Standard event naming convention (e.g., `screen_viewed`, `action_completed`)
- Event properties (what metadata accompanies each event)
- Identity resolution (how anonymous users become known users)
- Attribution approach (how installs are attributed to channels)
- Funnel definitions for: onboarding, activation, core loop, monetization

**Events to define for each critical flow:**
- Onboarding funnel (each step, drop-off points)
- Activation event (the defined activation moment from Phase 0)
- Core loop events (start, complete, abandon)
- Retention events (session start, return triggers)
- Monetization events (paywall view, trial start, conversion, churn)
- Notification events (delivered, opened, action taken)

### 1.8 A/B Testing and Remote Config Governance
**Owner:** Data
**Deliverable:** Rules for who can ship experiments, how they're configured, and when to
roll back.
**Dependencies:** Phase 0 experimentation plan

**Governance rules:**
- Who can create and launch experiments? (Roles + approval process)
- Minimum sample size / statistical power requirements
- How long experiments must run before calling results
- Rollback rules (when to kill an experiment early)
- Guardrail metrics (metrics that must not degrade, regardless of test hypothesis)
- Remote config: what can be changed server-side without an app update?

### 1.9 App Store Strategy Brief
**Owner:** Growth
**Deliverable:** ASO strategy including keyword research, category selection, and creative direction.
**Dependencies:** Phase 0 positioning + messaging pillars

**Components:**
- Target keywords (primary and long-tail)
- Category selection (and why)
- Competitor keyword analysis
- Screenshot and preview video creative direction
- App name and subtitle optimization
- Ratings and review strategy (when to prompt, how to respond)

### 1.10 Launch Channel Plan v1
**Owner:** Growth
**Deliverable:** A plan for beta acquisition and initial launch channels with budget allocation.
**Dependencies:** Phase 0 distribution hypothesis

**Plan must include:**
- Beta user acquisition approach (how to get 30-80 beta testers)
- Waitlist mechanics (if using)
- Creator/influencer strategy (if applicable)
- Paid test budget and allocation
- KPI targets per channel
- Timeline aligned with build phases

### 1.11 Referral Loop Spec
**Owner:** Growth
**Deliverable:** If building a referral loop: mechanics, incentives, fraud prevention, and
tracking. If not: explicit rationale and alternative growth loop.
**Dependencies:** Phase 0 viral/referral loop decision

### 1.12 Permissions + Disclosures Plan
**Owner:** Legal/Privacy
**Deliverable:** Inputs for App Privacy labels, ATT stance, data retention policy, and
in-app permission flows.
**Dependencies:** 1.7 Event taxonomy

**Must address:**
- App Privacy Nutrition Labels (what data types to declare)
- ATT (App Tracking Transparency): Will we show the prompt? When? Why or why not?
- Data retention periods for each data type
- Permission request flows in-app (when to ask for each permission)
- Disclosure language for data collection

### 1.13 Technical Feasibility Review + Build Plan Estimate
**Owner:** Engineering
**Deliverable:** Confirmation that the MVP is technically feasible within timeline, with
milestone estimates and risk spikes identified.
**Dependencies:** 1.2 PRD v1

**Review must cover:**
- Can we build this in 8-12 weeks? What's the risk?
- Technical risk spikes (things we need to prototype before committing)
- Third-party dependency assessment
- Team capacity and staffing needs
- Proposed milestone schedule

## Go/No-Go Gate (end of Phase 1)

**Decision:** Commit to build scope + success metrics + monetization + privacy posture?

**Decision owners:** Product + Design + Eng + Data + Growth + Legal/Privacy

**Criteria:**
- PRD + UX direction stable (not still in flux)
- Retention loops and onboarding are measurable
- Privacy posture is compliant (no blockers from legal review)
- MVP scope fits timeline and resources
- Monetization approach defined (even if pricing will be tested)
- Event taxonomy complete enough to instrument during build

## Common Pitfalls
- **PRD without non-goals**: If you don't define what's out of scope, everything creeps in
- **Retention as afterthought**: Designing retention loops after build is too late
- **Notification spam**: Aggressive notification strategy destroys trust and drives uninstalls
- **Paywall too early**: Monetizing before activation kills the funnel
- **Analytics spec too late**: If taxonomy isn't defined before build, instrumentation is bolted on and incomplete
- **Skipping experimentation governance**: Without rules, experiments conflict and data is unreliable
