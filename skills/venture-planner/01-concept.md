# Phase 0 — Concept, JTBD & Validation — Detailed Breakdown

## Purpose
Select the best wedge (JTBD + persona) with evidence, define success metrics, and de-risk
differentiation, distribution, monetization, and privacy early. This phase answers:
"Which specific problem, for which specific person, is worth building for?"

**This is not brainstorming.** This is evidence-gathering to make a Go/No-Go decision.

## Sub-Tasks

### 0.1 JTBD Map + Persona Selection Doc
**Owner:** Product
**Deliverable:** A Jobs-to-be-Done map identifying 3-5 candidate jobs, with a primary and
secondary persona for each, and a recommendation for which wedge to pursue first.

**Process:**
- List all candidate jobs your product could address
- For each job, document:
  - Who has this job? (persona — specific, not generic)
  - How frequently does this job arise? (daily, weekly, monthly)
  - How urgent is it when it arises? (must solve now vs nice to solve eventually)
  - What do they currently do? (existing behavior, workarounds, tools)
  - How much friction exists in the current approach?
- Score each job on: **Frequency × Urgency × Underservedness**
- Recommend a primary wedge (one JTBD + one persona) and a secondary

**Wedge selection criteria:**
- High frequency (creates habit potential)
- High urgency (creates pull — users seek you out)
- Clear willingness to pay (or strong signal of it)
- Reachable audience (you can find and acquire these people)
- Expandable (this wedge is a doorway to broader product value)

### 0.2 Problem Validation Insights Report
**Owner:** Product
**Deliverable:** Qualitative and quantitative evidence that the selected wedge has real pull,
with a "pull score" for each candidate job.
**Dependencies:** 0.1 JTBD map

**Pull scoring framework** (rate each 1-5):
- **Frequency**: How often does the user encounter this problem?
- **Intensity**: How painful is the problem when it occurs?
- **Willingness to act**: Have they tried to solve it? Spent money?
- **Current dissatisfaction**: How unhappy are they with existing solutions?
- **Pull score** = average of the four dimensions

**Evidence gathering:**
- 8-12 qualitative interviews with target persona
- Survey validation (if audience is accessible) for quantitative signal
- Behavioral evidence: what are they already doing to solve this?
- Spending evidence: are they paying for anything related?

**Output format:**
- Pull score per candidate job (ranked)
- Top 5 findings with supporting evidence and quotes
- Assumption scorecard: validated, invalidated, or inconclusive
- Surprise findings (things you didn't expect)
- Recommended wedge with confidence level (high/medium/low)

### 0.3 Competitive Teardown + Differentiation Thesis
**Owner:** Product
**Deliverable:** A competitive landscape map with a clear thesis on what you do uniquely
and why now.
**Dependencies:** 0.2 Problem validation

**Competitive analysis:**
- Direct competitors (same problem, same audience)
- Indirect competitors (different solution to same problem)
- Substitutes (what people do instead, including nothing)
- Adjacent solutions (same audience, different feature)

**Per competitor, document:**
- Positioning and value proposition
- Pricing model and tiers
- Key features and UX approach
- App store ratings, review themes, download estimates
- Strengths and weaknesses (from actual user reviews)
- Funding, team size, trajectory

**Differentiation thesis:**
- What we do that they don't (feature, experience, audience, or model)
- Why this matters to our target persona (evidence from 0.2)
- Why now (timing: technology, behavior, regulation, culture)
- How defensible this is over 12-24 months

### 0.4 Distribution Hypothesis Memo
**Owner:** Growth
**Deliverable:** Top 3 candidate distribution channels with expected CAC constraints and
a recommended primary channel to test first.
**Dependencies:** 0.1 JTBD map

**Per channel, assess:**
- Audience fit (does our persona actually use this channel?)
- Estimated CAC range (based on comparable products)
- Scalability (can this grow beyond early traction?)
- Speed to learn (how quickly can we test and iterate?)
- Control (how much control do we have over targeting and messaging?)

**Channels to evaluate:**
- ASO (App Store Optimization) — organic discovery
- Paid social (Meta, TikTok, Reddit, etc.)
- Content/SEO to app
- Creator/influencer partnerships
- Community (Reddit, Discord, Facebook groups, forums)
- Referral/viral loops
- PR and earned media

### 0.5 Positioning + Messaging Pillars + Naming Direction
**Owner:** Brand/Marketing
**Deliverable:** Working brand positioning, 3-5 core messages, and naming direction.
This is a "working brand" — good enough to build with, refined later.
**Dependencies:** 0.3 Competitive teardown

**Components:**
- Category definition (what space do we compete in?)
- Target (specific persona from 0.1)
- Key differentiator (from 0.3 thesis)
- Reason to believe
- Elevator pitch (10 seconds)
- Value statement (30 seconds)
- Messaging pillars (3-5 core messages for different contexts)
- Naming direction (candidates, domain checks, basic trademark search)

### 0.6 Activation Definition + Onboarding Funnel Draft
**Owner:** Product
**Deliverable:** A defined activation event (the moment a new user first experiences core value),
a target activation rate, and a draft onboarding funnel to get users there.
**Dependencies:** 0.1 JTBD map

**Activation event criteria:**
- Correlates with retention (users who do X in session 1 retain at higher rates)
- Represents the "aha moment" — when the user gets the core value proposition
- Is measurable as a discrete event in analytics
- Happens within a reasonable timeframe (ideally first session)

**Onboarding funnel draft:**
- Steps from first open to activation event
- Expected drop-off at each step
- Target activation rate (benchmark: varies by category, typically 20-40%)
- Friction points to watch
- Fail states and recovery paths

### 0.7 MVP Experience Storyboard + Key User Journeys
**Owner:** Design
**Deliverable:** Visual storyboard of the core experience (happy path + key fail states),
sufficient to align the team on what we're building.
**Dependencies:** 0.6 Activation definition

**Storyboards should cover:**
- First-time user journey (download → activation event)
- Core loop (the repeated action that creates ongoing value)
- Return trigger (what brings them back on day 2, day 7?)
- Key fail states (what can go wrong, and what does recovery look like?)

### 0.8 North Star Metric Proposal + Input Metrics Tree
**Owner:** Data
**Deliverable:** A proposed North Star Metric and the tree of input metrics that drive it.
**Dependencies:** 0.6 Activation definition

**North Star Metric template:**
"Weekly Active Users who complete [core value action] at least [N] times"

**Input metrics tree (examples):**
- **Acquisition**: installs, install-to-signup rate
- **Activation**: activation rate (D0), time-to-value, onboarding completion
- **Retention**: D1/D7/D30 retention, sessions per active day, loop completion rate
- **Engagement**: notification opt-in %, notification CTR, notification-driven return rate
- **Monetization**: trial conversion, ARPU, churn, refund rate
- **Virality**: invite rate, invite-to-activation rate, viral coefficient
- **Distribution**: ASO impression→install CVR, keyword rank, ratings volume

### 0.9 Experimentation Plan v1
**Owner:** Data
**Deliverable:** A prioritized list of what to test first once the product is live, with
hypotheses and measurement approach.
**Dependencies:** 0.8 North Star Metric

**First experiments to plan (examples):**
- Onboarding flow variants (what gets users to activation fastest?)
- Paywall timing and presentation
- Notification permission prompt timing and copy
- Core loop tuning (frequency, difficulty, reward)

### 0.10 Viral/Referral Loop Decision
**Owner:** Growth
**Deliverable:** A decision on whether to build a referral/viral loop, with mechanism concept
if yes, or explicit rationale for "no" with alternative growth loop.
**Dependencies:** 0.4 Distribution hypothesis

### 0.11 Privacy/Permissions Feasibility Review
**Owner:** Legal/Privacy
**Deliverable:** An assessment of privacy, permissions, and policy risks for the planned product.
**Dependencies:** 0.7 MVP storyboard

**Assess:**
- App Tracking Transparency (ATT) / IDFA: Do we need it? What's our stance?
- Kids risk: Could minors use this? Do we need age gating or COPPA handling?
- Health/fitness claims: Are we making claims that require disclaimers?
- Data handling: What personal data do we collect? Sensitive data?
- Permissions needed: Location, camera, notifications, HealthKit, contacts?
- Apple policy risks: Anything that could cause App Store rejection?

### 0.12 Risk Register v1
**Owner:** Product
**Deliverable:** A risk register covering differentiation, feasibility, distribution, privacy,
and monetization risks, with mitigations for each.
**Dependencies:** 0.3 Competitive teardown

**Risk categories:**
- **Differentiation risk**: Can we actually be different enough to win?
- **Feasibility risk**: Can we build this at the required quality in time?
- **Distribution risk**: Can we reach our target users at acceptable cost?
- **Privacy/compliance risk**: Are there regulatory blockers?
- **Monetization risk**: Will users pay enough to sustain the business?

## Go/No-Go Gate (end of Phase 0)

**Decision:** Proceed with selected wedge + MVP plan?

**Decision owners:** Product + Design + Eng + Growth + Legal/Privacy

**Criteria:**
- Clear wedge selected with evidence (pull score above threshold)
- Measurable activation event + North Star Metric defined
- Feasible privacy posture (no blockers)
- Plausible distribution path identified
- MVP scope sized to fit timeline and resources
- No red-flag risks without mitigation

## Common Pitfalls
- **Solution-first thinking**: Building before validating the problem has real pull
- **Skipping pull scoring**: Choosing the wedge based on founder preference, not evidence
- **Too broad a target**: "Everyone who exercises" is not a persona
- **Assumption blindness**: Treating assumptions as facts
- **Ignoring distribution**: A great product nobody can find is not a business
- **Skipping privacy review**: Discovering an App Store policy blocker after you've built
