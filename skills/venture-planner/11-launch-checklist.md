# Launch Readiness Checklist

A one-page cross-functional Go/No-Go checklist for public launch. Every item should be
verified before shipping to the App Store. Use this as the final gate before Phase 5.

---

## Product
- [ ] Activation metric defined, tracked, and hitting target conversion rate
- [ ] Retention loop working (D1 and D7 trending up in beta cohorts)
- [ ] D30 retention trending in the right direction (may not have full data yet)
- [ ] Notifications strategy implemented with user controls + quiet hours
- [ ] Onboarding funnel optimized based on beta data
- [ ] Empty states and error states handled gracefully
- [ ] Edge cases documented and addressed (or explicitly accepted as known issues)

## Engineering
- [ ] Crash-free sessions rate meets target (>99.5%)
- [ ] Performance budgets met (startup time, responsiveness, memory, battery)
- [ ] CI/CD pipeline stable; rollback plan tested and documented
- [ ] Incident playbooks live (on-call, alerts, escalation, rollback)
- [ ] Payments/ads integration stable; entitlement edge cases handled
  (restore purchases, family sharing, grace period, billing retry)
- [ ] Observability in place: server monitoring, error tracking, performance dashboards
- [ ] Production environment load-tested for expected launch traffic
- [ ] Database backup and recovery process verified

## Data / Analytics
- [ ] Event taxonomy verified (all events firing correctly, no duplicates, no gaps)
- [ ] Dashboards accurate and live: activation funnel, retention cohorts, loop KPIs,
  monetization metrics
- [ ] Attribution approach set and working (can trace installs to channels)
- [ ] Experimentation platform working: can launch, monitor, and kill experiments
- [ ] Guardrail metrics defined and documented
- [ ] North Star dashboard configured for Weekly Business Review

## Growth / Marketing
- [ ] ASO keywords selected and optimized
- [ ] App Store screenshots final (showing key value propositions with captions)
- [ ] App Store preview video final (15-30 seconds showing core experience)
- [ ] App Store description and listing copy finalized
- [ ] Ratings/reviews prompt logic compliant with Apple guidelines and shipped
- [ ] Review response templates ready (positive and negative)
- [ ] Launch channel plan ready with budgets and KPI targets
- [ ] Referral/viral loop shipped — or explicitly excluded with alternative growth loop documented
- [ ] Launch campaign assets created (ads, social posts, PR materials)
- [ ] Beta testimonials or social proof collected (if available)

## Legal / Privacy
- [ ] App Privacy Nutrition Labels accurate and submitted to Apple
- [ ] ATT flow implemented correctly (if using IDFA) — or explicitly opted out
- [ ] Privacy policy published, accurate, and accessible from within the app
- [ ] Terms of service published and accessible
- [ ] Kids risk addressed: age gating in place if minors could use the product
- [ ] COPPA compliance verified (if applicable)
- [ ] Health/fitness disclaimers in place (if making health-related claims)
- [ ] All permissions and disclosures accurate
- [ ] Refund and cancellation policies documented and accessible
- [ ] Subscription disclosure compliant with Apple requirements

## Ops / Support
- [ ] Support inbox configured and monitored (email, in-app, or both)
- [ ] Canned responses / macros ready for common questions
- [ ] Escalation path defined (critical bugs, security issues, refund disputes)
- [ ] Refund policy clear and support team knows how to process refunds
- [ ] Reputation monitoring plan active (App Store reviews, social mentions)
- [ ] Review response SLA defined (e.g., respond to 1-star reviews within 24h)
- [ ] FAQ / help content published and accessible
- [ ] Community guidelines and moderation plan (if user-generated content exists)
- [ ] Incident response procedure documented (outage, data breach, PR crisis)

---

## How to Use This Checklist

1. **2 weeks before target launch**: Review every item. Flag anything not on track.
2. **1 week before**: All items should be green or have explicit exception documentation.
3. **Launch day -1**: Final pass. Any unchecked item is a discussion with decision owners.
4. **Launch decision**: Product + Growth + Eng + Data + Legal + Ops all confirm readiness.

**Items can be marked as "accepted risk" if:**
- The risk is documented
- Decision owners have explicitly approved proceeding despite the gap
- A mitigation plan and timeline for resolution exists

**Items that are hard blockers (cannot be "accepted risk"):**
- Privacy policy not published
- App Privacy labels not accurate
- Crash-free rate below 99%
- No incident response procedure
- No support channel configured
