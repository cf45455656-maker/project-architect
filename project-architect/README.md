# Project Architect

**Pre-development requirement planning skill for Claude Code, Codex, and other AI Coding tools.**

---

## The Problem

When a user says "build me an app" and development starts immediately:

- The AI fills in gaps with assumptions
- Scope expands uncontrollably
- The project spirals out of direction

The biggest problem in AI Coding is not code ability — it is **ambiguous requirements**.

## The Solution

Project Architect ensures a complete Spec exists **before any development begins**.

It does exactly two things:

1. **Interactive Interview** — Guides the user through structured questions to clarify requirements
2. **Spec Generation** — Produces a structured specification document that becomes the single source of truth for development

```
User: "I want to build an app"
         |
         v
   Project Architect
         |
         v
   Structured Spec
         |
         v
  Claude Code / Codex
         |
         v
     Working Product
```

## How It Works

### Step 1: User provides a vague idea

> "I want to build a website for finding rental apartments"

### Step 2: Interview

The skill guides the user through 12 sections:

| Section | What It Clarifies |
|---------|-------------------|
| 1. Product Definition | What are we building? |
| 2. Target Users | Who will use it? |
| 3. Usage Context | Where, how, how often? |
| 4. User Pain Points | Why does this need to exist? |
| 5. Core Value | What benefit does the user get? |
| 6. MVP Scope | What must v1 include? |
| 7. Non-Goals | What will v1 NOT do? |
| 8. Core Features | Detailed feature descriptions |
| 9. Feature Priority | P0 / P1 / P2 classification |
| 10. Technical Constraints | Stack, integrations, hosting |
| 11. User Flow | Pages and happy path |
| 12. Success Metrics | What does "done" look like? |

**Quick mode:** If the user's description already covers most sections, the skill confirms what's covered and only asks about missing pieces.

**Save progress:** Interview progress is saved after each section. If interrupted, the skill resumes from the last incomplete section.

If the user is vague, the skill proposes 2-3 concrete options for them to choose from.

### Step 3: Spec Generation

A structured `spec.md` is generated with:

- Project overview (name, description, users, context, value)
- MVP goal with success metrics
- Core entities and their relationships
- User flow (pages + happy path)
- Feature list with user stories and acceptance criteria
- Non-goals
- Priority matrix (P0/P1/P2)
- Technical constraints

### Step 4: Product Folder

```
project/
└── <product-name>/
    ├── spec.md
    └── interview_summary.md
```

The Spec becomes the sole development authority. Requirements not in the Spec do not exist.

## Installation

### For Claude Code

Copy the `project-architect` folder to your Claude Code global skills directory:

```bash
cp -r project-architect ~/.claude/skills/
```

### For Codex

Copy the `project-architect` folder to your Codex skills directory:

```bash
cp -r project-architect ~/.codex/skills/
```

## Usage

Just describe your idea:

```
I want to build a website for finding rental apartments
```

The skill will automatically trigger and guide you through the interview process.

After the interview, you will have:

1. A complete `spec.md` with all requirements defined
2. An `interview_summary.md` documenting key decisions
3. A clear product folder ready for development

Hand the Spec to Claude Code, Codex, or any AI coding tool to start development:

```
Read the spec at project/rental-site/spec.md and start building
```

## What This Skill Does NOT Do

- Write code of any kind
- Generate UI designs or mockups
- Create technical architecture documents
- Auto-develop or set up projects
- Manage development workflows
- Coordinate multiple agents

**It only focuses on requirement definition and Spec generation.**

## Core Rules

1. Never generate Spec without completing the interview
2. Spec is the sole development authority
3. Requirements not in Spec do not exist
4. Never add features the user did not request
5. Never write code, generate UI, or create technical designs

## File Structure

```
project-architect/
├── SKILL.md                          # Main skill instructions
├── README.md                         # This file
├── agents/
│   └── openai.yaml                   # Codex agent config
└── references/
    ├── interview-framework.md        # Interview sections and questions
    ├── spec-template.md              # Spec and interview summary templates
    └── example-interview.md          # Complete interview example
```

## License

MIT