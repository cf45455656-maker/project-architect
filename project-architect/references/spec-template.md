# Spec Template

Use this template to generate the spec.md file. Replace all bracketed placeholders with
actual content from the interview. Do not leave any section empty - if information was
not collected, mark it as "TBD" and note it.

---

# [Product Name] Spec

> Version: v1.0
> Date: [YYYY-MM-DD]
> Status: Draft

## 1. Project Overview

### Product Name
[Product Name]

### One-Line Description
[One sentence describing what this product does]

### Target Users
[Who will use this product - be specific about user characteristics]

### Usage Context
- **Primary device:** [desktop / mobile / both]
- **Usage scenario:** [when and where users use this]
- **Usage frequency:** [daily / weekly / occasional / one-time]
- **User mode:** [single-user / multi-user]

### Core Value
[What benefit does the user get? Why would they choose this?]

---

## 2. MVP Goal

### V1 Objective
[One paragraph describing what v1 achieves and why]

### Success Metrics
- [Metric 1]: [definition] — minimum target: [number/threshold]
- [Metric 2]: [definition] — minimum target: [number/threshold]
- [Metric 3]: [definition] — minimum target: [number/threshold]

---

## 3. Core Entities

[Describe the main "things" in the system and their relationships. No need for ER diagrams — just a clear list.]

| Entity | Description | Key Fields | Relationships |
|--------|-------------|------------|---------------|
| [e.g., User] | [who they are] | [name, email, ...] | [has many Listings] |
| [e.g., Listing] | [a rental property] | [title, price, location, ...] | [belongs to User] |
| [e.g., Message] | [communication] | [content, timestamp, ...] | [between two Users] |

---

## 4. User Flow

### Main Pages/Screens
1. [Page 1 name] — [what it does]
2. [Page 2 name] — [what it does]
3. [Page 3 name] — [what it does]

### Core Flow (Happy Path)
```
[Starting point] → [Step 2] → [Step 3] → ... → [End state]
```

Example:
```
Landing Page → Sign Up → Browse Listings → View Detail → Contact Landlord
```

---

## 5. Feature List

[Repeat this block for each feature]

### 5.1 [Feature Name]

**User Story:**
As a [role], I want to [action], so that [benefit].

**Description:**
[What this feature does]

**User Action:**
[What the user does to trigger/use this feature]

**System Behavior:**
[What the system does in response]

**Acceptance Criteria:**
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

---

## 6. Non-Goals

[Each non-goal with a brief explanation of why it is deferred]

- [Non-goal 1]: [why it is deferred]
- [Non-goal 2]: [why it is deferred]
- [Non-goal 3]: [why it is deferred]

---

## 7. Feature Priority

### P0 - Must Have
[Features that are ship-blocking]

- [Feature name]: [one-line description]

### P1 - Should Have
[Features that are important but not ship-blocking]

- [Feature name]: [one-line description]

### P2 - Nice to Have
[Features deferred to future versions]

- [Feature name]: [one-line description]

---

## 8. Technical Constraints

[Any known constraints from the interview. If none, write "No specific constraints — development tool decides."]

- **Preferred stack:** [or "no preference"]
- **Integrations:** [existing APIs/systems, or "none"]
- **Hosting:** [preference, or "no preference"]
- **Timeline:** [constraints, or "none"]

---

# Interview Summary Template

Use this template for interview_summary.md:

# Interview Summary

## User Initial Request
[What the user originally asked for]

## Key Decisions

### 1. Product Definition
[What was decided]

### 2. Target Users
[What was decided]

### 3. Usage Context
[What was decided]

### 4. Pain Points
[What was decided]

### 5. Core Value
[What was decided]

### 6. MVP Scope
[What was decided]

### 7. Non-Goals
[What was decided]

### 8. Feature Priorities
[What was decided]

### 9. Technical Constraints
[What was decided]

### 10. User Flow
[What was decided]

### 11. Success Metrics
[What was decided]

## Open Questions
[Any unresolved items or risks]
