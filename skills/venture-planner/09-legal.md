# Legal, Privacy & Compliance — Detailed Breakdown

## Purpose
Protect the business, its users, and its intellectual property — with special attention to
mobile app privacy requirements, Apple policies, and data handling obligations. Legal work
runs in parallel with other phases but has specific checkpoint dependencies.

**Timing:** Legal workstreams begin in Phase 0 and have deliverables in every subsequent phase.
This is not a "Phase 9 waterfall" — it's a continuous parallel workstream.

**Disclaimer:** This is a planning framework, not legal advice. Engage qualified counsel for
your specific jurisdiction and situation.

## Phase 0 Deliverable

### Privacy/Permissions Feasibility Review
**Owner:** Legal/Privacy
**Deliverable:** Assessment of privacy, permissions, and policy risks for the planned product.
**Dependencies:** Phase 0 MVP storyboard

**Assess:**
- **ATT / IDFA stance**: Does the product need cross-app tracking? If so, you must implement
  App Tracking Transparency. If not, avoid it — opt-in rates are ~25% and declining.
  Determine: Can your analytics and attribution work without IDFA?
- **Kids risk**: Could minors use this product? Even if not targeted at kids, if kids could
  plausibly use it, you may need age gating, COPPA compliance, or Kids category on App Store.
  The Kids category has additional restrictions (no third-party analytics, no ads, limited data).
- **Health/fitness claims**: Are you making claims that could be interpreted as medical advice?
  Do you need disclaimers? FDA implications?
- **Data handling**: What personal data will you collect? Any sensitive categories (health,
  location, financial, biometric)?
- **Permissions needed**: Location, camera, microphone, notifications, HealthKit, contacts,
  motion data? Each requires justification and proper permission flow.
- **Apple policy risks**: Review Apple App Store Guidelines for potential rejection reasons.
  Common issues: subscription requirements, in-app purchase rules, privacy violations.

## Phase 1 Deliverable

### Permissions + Disclosures Plan
**Owner:** Legal/Privacy
**Deliverable:** Inputs for App Privacy Nutrition Labels, ATT implementation stance, data
retention policy, and in-app permission flows.
**Dependencies:** Phase 1 event taxonomy + analytics spec

**App Privacy Nutrition Labels:**
- Apple requires disclosure of ALL data collected, linked to user identity or not
- Categories: contact info, health, financial, location, identifiers, usage data, diagnostics
- Must be accurate — Apple audits and reviewers check
- Must include data collected by all third-party SDKs (analytics, attribution, crash reporting)
- Document: which SDKs collect what data, and for what purpose

**ATT Implementation Decision:**
- If using IDFA or cross-app tracking: implement ATT prompt per Apple guidelines
- ATT prompt timing: must be after the user understands why (never on first launch)
- Pre-permission screen: explain value exchange before system prompt appears
- If NOT using IDFA: ensure no SDK is triggering ATT requirement inadvertently
- SKAdNetwork: understand limitations for campaign measurement without IDFA

**Data Retention Policy:**
- Define retention period for each data type
- Implement automated cleanup where possible
- Document: what data is kept, for how long, and why
- User data deletion: process for handling deletion requests (GDPR, CCPA)

**In-App Permission Flows:**
- Each permission request must explain WHY in user-facing language
- Ask for permissions contextually (when the user is about to use the feature), not all at once
- Handle permission denial gracefully (the app must still work)
- Allow re-requesting denied permissions via settings deep-link

## Phase 2 Deliverable

### Privacy-by-Design Review
**Owner:** Legal/Privacy
**Deliverable:** DPIA-style review of the technical architecture with specific recommendations.
**Dependencies:** Phase 2 system architecture doc

**Review checklist:**
- [ ] Data minimization: collecting only what's needed for stated purposes
- [ ] Data retention: automated cleanup schedules defined and implementable
- [ ] Access controls: role-based access to user data, audit logging
- [ ] Encryption: all data encrypted at rest and in transit
- [ ] Data subject rights: technical ability to export and delete individual user data
- [ ] Third-party data flows: mapped which data goes to which vendor and for what purpose
- [ ] Analytics privacy: are analytics collecting PII? Can they be anonymized?
- [ ] Backup privacy: are backups encrypted? Who can access them?
- [ ] Incident response: what happens if there's a data breach? Notification obligations?

## Phase 3 Deliverable

### App Privacy Labels + Consent UX Finalized
**Owner:** Legal/Privacy
**Deliverable:** Completed App Privacy Nutrition Labels and in-app consent flows.
**Dependencies:** Phase 1 permissions + disclosures plan

**Checklist:**
- [ ] All data types accurately declared in App Store Connect
- [ ] Third-party SDK data collection documented and declared
- [ ] ATT prompt implemented (if needed) with pre-permission screen
- [ ] Permission request flows tested (grant, deny, "ask later")
- [ ] Consent language reviewed for accuracy and clarity
- [ ] Age gate implemented (if kids risk identified in Phase 0)

## Phase 4 Deliverable

### Policy Compliance Verification
**Owner:** Legal/Privacy
**Deliverable:** Final verification that all policies, disclosures, and consent flows are
ready for public launch.
**Dependencies:** Phase 3 App Privacy labels + consent UX

**Pre-launch compliance checklist:**
- [ ] App Privacy labels match actual data collection (verified by engineering)
- [ ] ATT flow (if used) is compliant and tested
- [ ] Kids risk addressed (age gating tested, or Kids category requirements met)
- [ ] Terms of Service live and accessible in-app and on web
- [ ] Privacy Policy live and accessible in-app and on web
- [ ] Support/contact page live
- [ ] Data handling matches all disclosures (no undisclosed collection)
- [ ] GDPR rights mechanism working (if serving EU users)
- [ ] CCPA opt-out mechanism working (if serving California users)
- [ ] Apple Guidelines review completed (no likely rejection reasons)

## Phase 5 Deliverable

### Public-Facing Policy Pages Finalized
**Owner:** Legal/Privacy
**Deliverable:** All public policy pages live, linked from app and App Store listing.
**Dependencies:** Phase 4 compliance verification

**Required pages:**
- Terms of Service
- Privacy Policy (with effective date)
- Support/contact information
- EULA (if applicable, beyond Apple's standard EULA)
- Refund policy (or reference to Apple's policy)
- Community guidelines (if user-generated content exists)

---

## Business Entity & IP (Parallel Track)

These tasks run independently of the product phases but should be completed before launch.

### Entity Formation
**Deliverable:** Legally registered business entity.

**Decisions:**
- Entity type: LLC (bootstrapped), C-Corp (seeking VC), or other
- Jurisdiction: Delaware (if seeking investment), home state (if bootstrapped)
- EIN and tax registration
- Business bank account
- Operating agreement or bylaws

**Founder agreements (if multiple founders):**
- Equity split and vesting schedule (standard: 4-year vest, 1-year cliff)
- IP assignment (ALL founders assign IP to the company)
- Roles and decision-making authority
- What happens if a founder leaves

### Intellectual Property Protection
**Deliverable:** Filed IP protections.

**IP checklist:**
- Trademark: file for product name and logo
- Domain: secure primary domain and relevant alternatives
- Copyright: register app creative works (optional but advisable)
- Trade secret: document and protect proprietary algorithms or data
- IP assignment: all contributors assign work to the company

### Contract Templates
**Deliverable:** Standard contracts for common relationships.

**Templates to prepare:**
- Independent contractor agreement (with IP assignment clause)
- NDA (mutual and one-way)
- Agency/vendor agreement
- App developer agreement acknowledgment

---

## Ongoing Legal Operations

### Quarterly Privacy/Security Audit
- Data retention compliance check
- Vendor compliance review
- Policy accuracy review (do policies match actual data handling?)
- Regulatory monitoring (new privacy laws, Apple policy changes)
- App Privacy label accuracy check

### As-Needed
- Privacy policy updates when features change data handling
- Terms updates for new features or policies
- Apple policy compliance for new App Store guideline versions
- Incident response if data breach occurs
- DMCA/IP takedown responses (if user-generated content)

## Common Pitfalls
- **Skipping entity formation**: Operating without an entity exposes founders personally
- **Handshake equity**: Get founder terms in writing before writing a line of code
- **Copy-paste legal docs**: Generic templates miss app-specific and jurisdiction-specific risks
- **Ignoring Apple guidelines**: App Store rejection at launch is a painful (and avoidable) delay
- **App Privacy labels as afterthought**: Inaccurate labels can trigger Apple rejection or removal
- **ATT without strategy**: Showing ATT prompt without understanding the consequences
- **Assuming COPPA doesn't apply**: If any kid could use your app, you may need to comply
- **No data deletion mechanism**: GDPR right to deletion is not optional if you have EU users
