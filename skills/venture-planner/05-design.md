# Phases 2-3: Product Design & Build — Detailed Breakdown

## Purpose
Translate the PRD, UX direction, and retention strategy into buildable designs, then build and
ship the MVP with analytics, onboarding, retention loops, and monetization wiring. This reference
covers two phases because design and build are tightly coupled.

**Critical dependencies:**
- Phase 1 deliverables: PRD v1, Design principles + UX direction, Retention loops design,
  Notifications strategy, Paywall strategy, Event taxonomy
- Phase 2 deliverables: System architecture, Data model, Build pipeline

## Phase 2 (Design Track — runs parallel with Architecture)

### 2.8 High-Fidelity MVP Design Spec
**Owner:** Design
**Deliverable:** Production-ready designs for all MVP screens with final flows, component
behaviors, states, and handoff specifications.
**Dependencies:** Phase 1 Design principles + UX direction pack

This is the single design deliverable that unblocks build. It runs in parallel with
architecture and engineering foundation work.

**Design spec must include:**

**Screens and flows:**
- All screens from every user journey defined in Phase 0 storyboard
- Complete onboarding flow (download → activation event)
- Core loop flow (the primary repeated action)
- Return flow (what they see when they come back on day 2, 7, 30)
- Monetization flow (paywall, trial, upgrade, cancellation)
- Settings, profile, account management
- Empty states (what does the app look like with no data?)
- Error states and recovery paths
- Loading states and skeleton screens

**Component behaviors:**
- Interactive states for every component (default, press, active, disabled, error, loading)
- Dynamic content handling (long names, missing images, extreme values)
- Gesture specifications (swipe, long-press, pull-to-refresh)
- Transitions and animations (meaningful motion, not decoration)
- Micro-interactions (feedback for user actions)

**Design system:**
- Atomic elements: buttons, inputs, toggles, checkboxes, radio buttons
- Molecules: form fields, cards, list items, navigation items
- Organisms: headers, footers, modals, sheets, forms
- Patterns: loading states, empty states, error states, success states
- Spacing scale (4px or 8px grid)
- Color system applied from brand guidelines (including semantic colors)
- Typography scale applied from brand guidelines
- Accessibility: WCAG AA contrast, minimum 44pt touch targets, VoiceOver labels

**Platform-specific (iOS):**
- Follow iOS Human Interface Guidelines
- Navigation patterns (tab bar, navigation stack, modals)
- System integrations (haptics, Dynamic Island, widgets, Apple Watch if applicable)
- Safe areas and device size variations
- Dark mode support

**Handoff package:**
- Annotated designs with measurements
- Exported assets at @1x, @2x, @3x
- Interaction specifications
- Component mapping to design system

## Phase 3 (Build — Design-Adjacent Deliverables)

During the MVP build, several deliverables are design-led but ship as working product.

### 3.6 Onboarding Funnel Shipped
**Owner:** Design
**Deliverable:** Working onboarding flow that gets users to the activation event with minimal friction.
**Dependencies:** MVP feature-complete build

**Design principles for onboarding:**
- Show value before asking for anything (permissions, payment, personal info)
- Minimize steps to activation event
- Personalization should feel like setup, not interrogation
- Empty states should educate and motivate, not feel broken
- Every screen must answer "why am I seeing this?"

**Measure:**
- Drop-off rate at each step
- Time to activation event
- Activation rate (users who reach activation / total installs)
- Correlation between onboarding completion and D7 retention

### 3.7 Retention Loop Shipped
**Owner:** Product
**Deliverable:** Working retention mechanics (progression, triggers, "come back" reasons)
integrated into core experience.
**Dependencies:** Phase 1 retention loops design

**Checklist:**
- [ ] Primary retention mechanism active
- [ ] Variable reward creates novelty on each return
- [ ] User investment deepens over time (data, streaks, achievements)
- [ ] Return triggers scheduled (notifications, if permitted)
- [ ] Progress is visible and motivating
- [ ] Loss aversion used ethically (streak protection, not manipulation)

### 3.8 Notification Templates + Guardrails Shipped
**Owner:** Product
**Deliverable:** Working notification system with opt-in moment, templates, cadence rules,
quiet hours, and relevance logic.
**Dependencies:** Phase 1 notifications strategy

**Checklist:**
- [ ] Permission prompt appears after activation (not first launch)
- [ ] Copy is specific and valuable (not generic "Come back!")
- [ ] Cadence rules enforce maximum frequency
- [ ] Quiet hours respected
- [ ] Each type toggleable independently
- [ ] Notification-driven return rate tracked

## Interactive Prototype (Optional)

Recommended if timeline allows — especially for validating onboarding flow and retention
loop comprehension with 5-8 target users before full development investment.

## Exit Criteria
Before opening external beta (Phase 4):
- [ ] Onboarding funnel hits target activation rate (or trending toward it)
- [ ] Retention loop functional and measurable
- [ ] Notification opt-in rate acceptable
- [ ] All MVP screens implemented to design spec
- [ ] Empty states, error states, loading states all handled
- [ ] Accessibility basics met (contrast, touch targets, VoiceOver)

## Common Pitfalls
- **Designing in isolation**: Design spec without engineering input leads to unbuildable screens
- **Skipping empty states**: Most common new-product state is "nothing here yet"
- **Ignoring error states**: Users will make mistakes — plan for graceful recovery
- **Over-designing before validating**: Pixel-perfect screens for features users don't want
- **Platform-agnostic design**: iOS has specific conventions — respect them
- **Notification permission on first launch**: Kills opt-in rates. Always show value first.
- **Onboarding as interrogation**: Asking 8 questions before showing any value
- **Retention loops bolted on**: If the loop isn't designed into core experience, it feels artificial
