# Interview Framework

## Overview

This framework defines the information that MUST be collected during the interview.
Work through each section in order. Do not skip sections unless the user explicitly declines.

---

## Section 1: Product Definition

**Goal:** Understand what the product is.

Questions to ask:
- What do you want to build?
- Is it an app, website, mini-program, tool, script, or something else?
- Can you describe it in one sentence?

**If the user is vague:**
- Propose 2-3 concrete interpretations
- Example: "When you say 'build an app', do you mean (A) a mobile app, (B) a web app, or (C) a desktop tool?"

**Deliverable:**
- Product name (working title is fine)
- One-line description

---

## Section 2: Target Users

**Goal:** Identify who will use this product.

Questions to ask:
- Who is this for?
- What is the typical user like? (age, role, context)
- Is it for personal use, a specific group, or the general public?

**If the user is vague:**
- Propose 2-3 user personas
- Example: "Is this for (A) individual renters looking for apartments, (B) landlords managing properties, or (C) real estate agents?"

**Deliverable:**
- Clear description of target users

---

## Section 3: Usage Context

**Goal:** Understand where and how the product will be used.

Questions to ask:
- Will users primarily use this on desktop or mobile?
- What is the typical usage scenario? (e.g., quick lookup during commute, focused work at desk)
- How often will users use this? (daily, weekly, occasionally, one-time)
- Is this a single-user or multi-user product?
- Does it need to work offline?

**If the user is vague:**
- Propose reasonable defaults based on the product type
- Example: "For a rental search app, most users will browse on mobile during evenings. Should we optimize for mobile-first?"

**Deliverable:**
- Primary device/platform
- Usage scenario
- Usage frequency
- Single/multi-user

---

## Section 4: User Pain Points

**Goal:** Understand why this product needs to exist.

Questions to ask:
- What problem does this product solve?
- What are users doing today without this product?
- What is frustrating about the current approach?

**If the user is vague:**
- Help them articulate the pain by proposing scenarios
- Example: "Is the main issue that (A) finding rentals takes too long, (B) listings are unreliable, or (C) communication with landlords is difficult?"

**Deliverable:**
- 1-3 clearly stated pain points

---

## Section 5: Core Value

**Goal:** Define what users gain from this product.

Questions to ask:
- What is the main benefit users get?
- How is this better than what exists today?
- What would make a user choose this over alternatives?

**Deliverable:**
- Clear statement of core value proposition

---

## Section 6: MVP Scope

**Goal:** Define what the first version must include.

Questions to ask:
- What are the absolute must-have features for version 1?
- If you could only ship 3 things, what would they be?
- What does a user need to accomplish on day one?

**If the user lists too many features:**
- Help prioritize: "That is a lot for v1. Let us pick the top 3 that deliver the most value."

**Deliverable:**
- List of MVP features (aim for 3-7)

---

## Section 7: Non-Goals

**Goal:** Explicitly define what v1 will NOT do.

Questions to ask:
- What features are you tempted to include but know you should defer?
- What would make v1 take too long to build?
- What nice-to-haves can wait for v2?

**If the user struggles:**
- Propose common features that are often deferred
- Example: "Should we defer (A) admin dashboard, (B) payment integration, (C) social features to v2?"

**Deliverable:**
- Explicit list of non-goals for v1

---

## Section 8: Core Features

**Goal:** List all features in detail.

For each feature identified in MVP scope, collect:
- Feature name
- What the user does (user action)
- What the system does in response (system behavior)
- How to know it works (acceptance criteria)

**Format for each feature:**

    ### [Feature Name]
    - Description: [what it does]
    - User action: [what the user does]
    - System behavior: [what happens]
    - Acceptance criteria: [how to verify it works]

**Deliverable:**
- Detailed feature list with all fields above

---

## Section 9: Feature Priority

**Goal:** Classify all features by priority.

Priority levels:
- **P0 - Must have:** Product is broken without these. Ship-blocking.
- **P1 - Should have:** Important but product works without them. Include if time allows.
- **P2 - Nice to have:** Defer to future versions. Document but do not build now.

**Deliverable:**
- Every feature assigned P0, P1, or P2

---

## Section 10: Technical Constraints

**Goal:** Collect basic technical context that development tools will need.

Questions to ask:
- Any preferred tech stack? (language, framework)
- Does this need to integrate with any existing systems or APIs?
- Any hosting/deployment preferences? (Vercel, AWS, self-hosted)
- Any timeline or resource constraints?

**If the user has no preference:**
- Note "No preference — development tool decides" and move on
- Do not force technical decisions — this skill does not own technical design

**Deliverable:**
- Known technical constraints or "none"

---

## Section 11: User Flow

**Goal:** Map the core user journey through the product.

Questions to ask:
- What is the first thing a user sees/does?
- Walk me through the happy path from start to finish.
- What are the main screens or pages?

**If the user struggles:**
- Propose a flow based on the features collected
- Example: "Based on what you described, the flow could be: Landing → Sign Up → Browse Listings → View Detail → Contact Landlord. Does that match your vision?"

**Deliverable:**
- List of main pages/screens
- Core user flow (step by step)

---

## Section 12: Success Metrics

**Goal:** Define what "success" looks like.

Questions to ask:
- How will you know this product is working well?
- What numbers matter to you? (users, retention, revenue, completion rate)
- What is the minimum acceptable result for v1?

**If the user struggles:**
- Propose metrics based on product type
- Example: "For a rental app, common metrics are: number of searches per user, listing click-through rate, and messages sent. Do any of these matter to you?"

**Deliverable:**
- 1-3 key success metrics with minimum targets

---

## Interview Completion Checklist

Before generating the Spec, verify ALL of the following are collected:

- [ ] Product name
- [ ] One-line description
- [ ] Target users
- [ ] Usage context (device, scenario, frequency)
- [ ] User pain points (1-3)
- [ ] Core value proposition
- [ ] MVP feature list (3-7 features)
- [ ] Non-goals list
- [ ] Detailed feature descriptions (name, description, user action, system behavior, acceptance criteria)
- [ ] Feature priorities (P0/P1/P2 for each feature)
- [ ] Technical constraints (or "none")
- [ ] User flow (pages + happy path)
- [ ] Success metrics (1-3 metrics with targets)

If any item is missing, ask about it before proceeding.
