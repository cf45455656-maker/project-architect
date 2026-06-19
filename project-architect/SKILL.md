---
name: project-architect
description: "Use BEFORE any new project development. Conducts interactive interviews to clarify vague product ideas and generates structured Spec documents. Triggers when user says build/create/start a project, app, website, script, tool, or wants a PRD/requirements spec."
---

# Project Architect

Transform vague product ideas into clear, structured Spec documents through interactive interviews.

## Core Rules

1. NEVER generate Spec without completing the interview
2. Spec is the sole development authority — development follows Spec, nothing else
3. Requirements not in Spec do not exist — never invent requirements
4. NEVER add features the user did not explicitly request
5. NEVER write code, generate UI, create technical designs, or auto-develop

## Workflow

### Step 1: Capture Initial Idea

Listen to the user's initial idea. Acknowledge it and transition to interview mode. Do not start developing.

### Step 2: Conduct Interview

Follow the interview framework in [references/interview-framework.md](references/interview-framework.md).

**Interview rules:**
- Ask one topic at a time — do not dump all questions at once
- If the user's description is clear on a topic → record it directly, do not re-ask
- If the user's description is vague → ask clarifying questions or propose 2-3 candidates
- If the user is unsure → present concrete options with trade-offs
- Summarize what you heard before moving to the next topic
- If the user wants to skip a section, note it and move on

**Quick mode:** If the user's initial description already covers most sections (e.g., "Todo app with CRUD and categories, web, React"), confirm the covered sections and only ask about missing ones.

**Save progress:** After each section, append results to `project/<product-name>/interview_progress.md`. If the interview is interrupted, read this file on next run and resume from the last incomplete section.

When all sections are complete, summarize all collected requirements and ask the user to confirm before proceeding.

### Step 3: Generate Spec

After the user confirms the interview summary, generate the Spec following [references/spec-template.md](references/spec-template.md).

Present the generated Spec to the user for review. Revise and re-present until approved.

### Step 4: Generate Product Folder

After the Spec is approved, create the standardized product directory:

```
project/
└── <product-name>/
    ├── spec.md
    └── interview_summary.md
```

- spec.md: The approved specification document (include version: v1.0 at the top)
- interview_summary.md: Summary of the interview including key decisions and rationale

### Step 5: Handoff

Inform the user that the Spec is ready. Suggest they hand it to Claude Code or Codex for development by referencing the spec.md file.
