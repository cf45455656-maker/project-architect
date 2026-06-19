Project Architect
Transform vague product ideas like "build me an app" into complete, structured Spec documents before a single line of code is written.

The Problem
When you tell your coding agent "build me an app" and it jumps straight into writing code:

The AI fills gaps with assumptions
Scope expands uncontrollably
You end up building something you didn't ask for
AI Coding's biggest limitation isn't code quality — it's ambiguous requirements.

The Solution
Project Architect ensures a clear Spec exists before development begins. It does exactly two things:

Interactive Interview — Guides you through structured questions to clarify what you're actually trying to build
Spec Generation — Produces a specification document that becomes the single source of truth

 You: "I want to build a rental website"
              |
              v
     Project Architect
      (12-step interview)
              |
              v
       spec.md + product folder
              |
              v
   Claude Code / Codex  →  Working Product
Quickstart
Claude Code

# Install from your local copy
cp -r project-architect ~/.claude/skills/

# Or clone directly from GitHub
git clone https://github.com/YOUR_USERNAME/project-architect.git ~/.claude/skills/project-architect
Then just describe your idea — the skill triggers automatically:


I want to build a todo app with tags and search
Codex
Copy the project-architect folder to your Codex skills directory:


cp -r project-architect ~/.codex/skills/
How It Works
Step 1 — Capture
You provide an idea. It can be as vague as "I want to build a WeChat mini-program."

Step 2 — Interview
The skill works through 12 sections, one at a time:

#	Section	What It Clarifies
1	Product Definition	What are we building?
2	Target Users	Who will use it?
3	Usage Context	Where, how, how often?
4	User Pain Points	Why does this need to exist?
5	Core Value	What benefit does the user get?
6	MVP Scope	What must v1 include?
7	Non-Goals	What will v1 explicitly NOT do?
8	Core Features	Detailed feature descriptions
9	Feature Priority	P0 / P1 / P2 classification
10	Technical Constraints	Stack, integrations, hosting
11	User Flow	Pages and happy path
12	Success Metrics	What does "done" look like?
Quick mode — If your idea is already well-defined, the skill confirms what's covered and only asks about gaps. No need to rehash what you already know.

Save progress — Progress is saved after each section. If interrupted, the skill picks up where it left off.

When you're vague, the skill proposes 2-3 concrete options for you to choose from. No pressure to know all the answers upfront.

Step 3 — Spec Generation
A structured spec.md is generated containing:

Project overview with usage context
MVP goal with measurable success metrics
Core entities and their relationships
User flow (pages + happy path)
Feature list with user stories and checkbox acceptance criteria
Non-goals with rationale
Priority matrix (P0 / P1 / P2)
Technical constraints
You review and revise until it's exactly right.

Step 4 — Product Folder

project/
└── rental-site/
    ├── spec.md
    └── interview_summary.md
Step 5 — Handoff
Hand the Spec to your coding agent:


Read the spec at project/rental-site/spec.md and start building
The Spec is the sole development authority. If it's not in the Spec, it doesn't exist. No scope creep.

What's Inside

project-architect/
├── SKILL.md                          # Main skill instructions
├── README.md                         # This file
├── LICENSE                           # MIT
├── CHANGELOG.md                      # Version history
├── .claude-plugin/
│   └── plugin.json                   # Claude Code marketplace manifest
├── agents/
│   └── openai.yaml                   # Codex agent configuration
└── references/
    ├── interview-framework.md        # Complete 12-section interview guide
    ├── spec-template.md              # Spec and interview summary templates
    └── example-interview.md          # Full annotated interview example
Core Rules
These are non-negotiable. The skill will not:

Generate a Spec without completing the interview
Add features you did not explicitly request
Write code, generate UI, or create technical designs
Treat anything outside the Spec as a requirement
The Spec is the boundary. The Spec is the authority.

Philosophy
Clarity before code — A crisp spec prevents more bugs than any amount of debugging
Boundaries prevent burnout — Explicit non-goals are as valuable as features
Options, not interrogations — When you're unsure, get concrete choices, not open-ended questions
Small Spec, solid product — MVP means the smallest thing that delivers value, not the biggest thing you can imagine
Contributing
Fork the repository
Create a branch for your changes
Make your changes following the existing conventions
Open a PR describing the problem you're solving
Bug reports and feature requests are welcome via GitHub Issues.

License
MIT — see LICENSE for details.
