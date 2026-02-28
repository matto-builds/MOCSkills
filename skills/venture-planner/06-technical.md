# Phases 2-3: Technical Architecture & MVP Build — Detailed Breakdown

## Purpose
Design the technical foundation (Phase 2), then build the MVP end-to-end with analytics,
onboarding, retention loop, and monetization wiring (Phase 3). This reference covers both
because architecture decisions directly constrain build execution.

**Critical dependencies:**
- Phase 1: PRD v1, Event taxonomy, A/B testing governance, Paywall strategy, Notifications strategy
- Phase 2 design track runs in parallel: Hi-fi design spec unblocks Phase 3 build

## Phase 2: Technical Architecture + Foundations

**Objective:** Translate PRD/UX direction into a buildable architecture with measurement and
compliance built in. Architecture and build are separate phases — don't merge them.

### 2.1 System Architecture Doc
**Owner:** Eng
**Deliverable:** Architecture document defining client architecture, services, data storage,
APIs, and scalability envelope.
**Dependencies:** PRD v1

**Decisions to document:**

**Client architecture:**
- Native iOS (Swift/SwiftUI) vs cross-platform (React Native, Flutter)
- State management approach
- Offline-first vs online-required (critical for many mobile use cases)
- Local data persistence (Core Data, Realm, SQLite)
- Networking layer and API client

**Backend:**
- Cloud provider (AWS, GCP, Firebase, Supabase, etc.)
- Server framework (or serverless approach)
- API design: REST vs GraphQL
- Authentication provider and session management
- File storage and CDN

**Third-party service map:**
- Analytics (Mixpanel, Amplitude, PostHog, Firebase Analytics)
- Payments/subscriptions (RevenueCat, StoreKit 2)
- Attribution (AppsFlyer, Adjust, SKAdNetwork-only)
- Push notifications (OneSignal, Firebase Cloud Messaging)
- Crash reporting (Sentry, Crashlytics)
- Feature flags / remote config (LaunchDarkly, Firebase Remote Config, PostHog)
- Email (if lifecycle messaging is planned)

**Architecture tradeoffs to document:**
- Build vs buy for each component
- Scalability considerations at 1K, 10K, 100K users
- Cost implications and projected cloud spend
- Vendor lock-in risks
- Technical debt being intentionally accepted for speed

### 2.2 Data Model + Sync Strategy
**Owner:** Eng
**Deliverable:** Database schema, sync strategy, and performance budgets.
**Dependencies:** 2.1 System architecture

**Data model:**
- Entity relationship diagram
- Schema definitions with field types, constraints, indexes
- Data migration strategy (how to handle schema changes post-launch)
- Privacy-aware design: what data do we actually need? (minimize by default)

**Sync strategy (mobile-specific):**
- Offline behavior: what works without network? What doesn't?
- Conflict resolution: what happens when offline data syncs with server changes?
- Caching strategy: what's cached locally? For how long?
- Background sync: when and how does the app sync data?

**Performance budgets:**
- App launch time target (cold start < X seconds)
- Screen transition time targets
- Network request timeout and retry policy
- Memory usage limits
- Battery impact targets
- App binary size target

### 2.3 Build Pipeline + Release Process
**Owner:** Eng
**Deliverable:** CI/CD pipeline, environment strategy, and release process.
**Dependencies:** 2.1 System architecture

**Components:**
- Repository setup (branching strategy, PR process, code review standards)
- CI pipeline: build, lint, test on every PR
- CD pipeline: automated deployment to environments
- Environments: development, staging/TestFlight, production
- Crash reporting and monitoring configured
- Rollback plan: how to revert a bad release
- TestFlight configuration for internal and external testers
- App Store submission process

### 2.4 Instrumentation Implementation Plan
**Owner:** Data
**Deliverable:** Technical plan for implementing the event taxonomy from Phase 1 in the codebase.
**Dependencies:** Phase 1 event taxonomy + analytics spec

**Plan must cover:**
- SDK integration approach (which analytics SDK, how events are fired)
- Event validation: how to verify events are firing correctly
- Identity resolution implementation (anonymous → known user)
- Attribution approach (SKAdNetwork, fingerprinting limitations, ATT if used)
- Dashboard setup plan (which dashboards to build, in what order)
- QA process for analytics (how to test that events are accurate)

### 2.5 Experimentation Framework Setup
**Owner:** Data
**Deliverable:** Working feature flag and A/B testing infrastructure.
**Dependencies:** Phase 1 A/B testing governance

**Setup includes:**
- Feature flag service configured (remote config for server-side changes)
- Experiment assignment logic (random, targeted, staged rollout)
- Metrics computation pipeline (how test results are calculated)
- Statistical significance tooling
- Guardrail metric monitoring (alerting when guardrails are breached)
- Rollback triggers (automatic experiment kill-switch)

### 2.6 Privacy-by-Design Review
**Owner:** Legal/Privacy
**Deliverable:** A DPIA-style review of the architecture with specific recommendations.
**Dependencies:** 2.1 System architecture

**Review must cover:**
- Data minimization: are we collecting only what's needed?
- Data retention: how long is each data type stored? Is there automated cleanup?
- Access controls: who can access what data? Are there audit logs?
- Encryption: data at rest and in transit
- Data subject rights: can users export and delete their data?
- Third-party data sharing: what goes to analytics, attribution, and ad partners?
- Apple-specific: ATT compliance, App Privacy label accuracy

### 2.7 Support + Trust Operations Plan
**Owner:** Ops/Support
**Deliverable:** Support tooling, SLAs, refund policy, and escalation paths.
**Dependencies:** Phase 1 paywall + monetization strategy

**Plan must cover:**
- Support channel selection (in-app, email, social)
- Response time targets by severity
- Canned responses for common questions
- Escalation process for bugs, crashes, payment issues
- Refund policy and process (Apple handles most, but need policy)
- Incident response plan (what happens when the app goes down)

### 2.9 Risk Checkpoint
**Owner:** Eng
**Deliverable:** Resolution or scoping of top 3 risks from Phase 0 risk register.
**Dependencies:** 2.2 Data model + sync strategy

**Common risk spikes to resolve:**
- Can the core technical interaction be built at high quality?
- Can analytics attribution work within Apple privacy constraints?
- Can monetization integration (StoreKit, RevenueCat) handle our model?

## Phase 3: MVP Build + Internal Alpha

**Objective:** Build the MVP end-to-end, reach internal quality bar, and prepare for external beta.

### 3.1 MVP Feature-Complete iOS Build
**Owner:** Eng
**Deliverable:** Working app with all core journeys, edge cases handled, running on TestFlight.
**Dependencies:** Phase 2 hi-fi design spec

**Recommended build order:**
1. Authentication and user management (or anonymous-first if applicable)
2. Core data model and API layer
3. Core loop feature (the primary value-generating flow)
4. Onboarding flow (activation path)
5. Secondary features (prioritized from PRD scope)
6. Retention mechanics (streaks, progression, triggers)
7. Payment/subscription integration
8. Notification system
9. Settings, profile, account management
10. Analytics instrumentation throughout (not last)
11. Polish: performance, transitions, edge cases

### 3.2 Performance + Reliability Baseline
**Owner:** Eng
**Deliverable:** Measured performance against budgets defined in 2.2.
**Dependencies:** 3.1 MVP build

**Baseline metrics:**
- Cold start time
- Crash-free session rate (target: >99.5%)
- Network resilience (graceful degradation on poor connectivity)
- Memory usage under normal operation
- Battery impact during core loop usage
- App binary size

### 3.3 Payments/Ads Integration
**Owner:** Eng
**Deliverable:** Working monetization infrastructure with entitlement handling.
**Dependencies:** Phase 1 paywall strategy

**Checklist:**
- [ ] Payment flow works end-to-end (purchase, receipt validation, entitlement grant)
- [ ] Subscription lifecycle handled (renew, cancel, expire, grace period)
- [ ] Restore purchases works correctly
- [ ] Entitlement edge cases: family sharing, refunds, offer codes
- [ ] Revenue tracking connected to analytics
- [ ] Ad integration (if ad-supported): ad load, frequency caps, placement

### 3.4 Event Instrumentation Shipped + Dashboards
**Owner:** Data
**Deliverable:** All events from the taxonomy firing correctly, with dashboards for core metrics.
**Dependencies:** 2.4 Instrumentation plan

**Dashboards to build:**
- Acquisition funnel (install → signup → activation)
- Activation metrics (rate, time-to-value, by source)
- Retention cohorts (D1, D7, D14, D30 by cohort week)
- Core loop KPIs (frequency, completion rate, engagement depth)
- Monetization funnel (paywall view → trial → conversion → churn)
- Notification performance (opt-in, delivery, open, action)

### 3.5 First Experiments Configured
**Owner:** Data
**Deliverable:** First 3-5 experiments ready to run when beta users arrive.
**Dependencies:** 2.5 Experimentation framework

**Typical first experiments:**
- Onboarding flow variant (shorter vs longer, different value messaging)
- Paywall timing (after activation vs after N sessions vs after N days)
- Notification permission prompt timing and copy
- Core loop difficulty or frequency tuning

## Go/No-Go Gate (end of Phase 3)
**Decision:** Open external beta?

**Decision owners:** Product + Eng + Data + Growth + Legal/Privacy + Ops/Support

**Criteria:**
- Instrumentation works and dashboards show accurate data
- Activation is measurable (event fires correctly)
- Crash-free rate meets target
- Performance budgets met
- Privacy disclosures ready (App Privacy labels drafted)
- Support workflows live and tested

## Common Pitfalls
- **Merging architecture and build**: Separate these. Architecture thrash during build is expensive.
- **Over-engineering**: Building for 1M users when you have 100
- **Analytics as afterthought**: Instrument during build, not after — you'll miss critical events
- **Skipping performance budgets**: "It works on my phone" isn't a strategy
- **No offline handling**: Mobile apps must degrade gracefully on bad network
- **Big-bang releases**: Ship incrementally to TestFlight, not all at once
- **Feature flags as optional**: Ship behind flags from day 1 — you'll need them for experiments
- **Ignoring entitlement edge cases**: Family sharing, restore purchases, and refunds will bite you
