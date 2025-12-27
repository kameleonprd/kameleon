# Kameleon PRD Assistant

## Problem Statement

Different stakeholders have different communication styles and expectations. Conveying the same information effectively across an organization—from engineering to product to leadership—requires constant mental context-switching and revision. Messages that land well with one audience fall flat with another.

## Vision

A PRD authoring assistant that adapts documents to specific reviewer preferences on the first pass, using learned profiles built from real feedback examples.

## Main Goal

Reduce revision cycles and cognitive load when producing stakeholder-ready PRDs by encoding individual reviewer preferences into reusable, selectable profiles.

---

## Core Components

### 1. Axioms

Guiding principles for all PRD content. Customer-customizable.

Default axioms:
- **Be factual** — No speculation, no filler, no hedge words without justification
- **Every sentence counts** — If it can be removed without losing meaning, remove it
- **Serve the audience** — Frame information in terms the reader cares about
- **Be actionable** — Readers should know what to do or decide after reading

### 2. Templates

Document structures tailored to audience type. Customer-customizable.

| Audience | Focus | Structure |
|----------|-------|-----------|
| **Engineering** | Technical feasibility, edge cases, dependencies | Specs, diagrams, acceptance criteria |
| **Product Managers** | User value, scope, tradeoffs | Problem/solution, success metrics, roadmap fit |
| **Leadership** | Business impact, risk, resource needs | Executive summary, ROI, timeline |

### 3. Personas (Calibration Profiles)

Individual reviewer profiles built from real examples. Customer-customizable.

**How it works:**

1. **Select a reviewer** — e.g., "Christian (SVP)"
2. **Provide examples** — Things they liked, things they didn't like, before/after revisions
3. **Iterate** — Add more examples as you receive feedback
4. **Extract prompt** — System distills patterns into a stored profile
5. **Apply** — When writing for Christian, select his profile and the system adapts automatically

**Profile captures:**
- Preferred tone and length
- Technical depth tolerance
- What triggers approval vs. pushback
- Terminology preferences
- Common revision patterns

---

## Reviewers

Reviewers validate PRD output before final delivery. Can be:

- **Human reviewers** — Real stakeholders providing feedback
- **Model reviewers** — AI models simulating reviewer preferences based on calibrated profiles

Use model reviewers to pre-flight documents before sending to actual stakeholders.

---

## Workflow

```
1. Author selects template (Engineering, PM, Leadership, custom)
2. Author selects target reviewer profile (e.g., "Christian - SVP")
3. Author writes or pastes draft
4. System applies axioms + template + persona to transform content
5. Optional: Model reviewer validates against profile
6. Author submits; feedback loops back to refine profile
```

---

## Success Metrics

- Revision requests per PRD (target: <1 on average)
- Time from draft to approval (target: 50% reduction)
- Profile accuracy (model reviewer predictions match human feedback)

---

# Development Guide

## Repository Structure

This is the **orchestrator repository**. It contains documentation and coordinates the implementation repos via git submodules.

```
kameleonprd-workspace/          # Orchestrator (this repo)
├── CLAUDE.md                   # This file
├── README.md                   # Project overview
├── docs/
│   ├── architecture/           # System design
│   └── requirements/           # Functional requirements
├── kameleon-home/              # Submodule: Public landing page
├── kameleon-dashboard/         # Submodule: Authenticated dashboard
└── kameleon-backend/           # Submodule: AWS CDK + Lambda
```

## Tech Stack

| Component | Technology |
|-----------|------------|
| Backend IaC | AWS CDK (TypeScript) |
| Runtime | Node.js 20.x (Lambda) |
| Database | DynamoDB |
| Auth | Cognito |
| AI | AWS Bedrock (Claude) |
| Frontend | Next.js 14+ (App Router) |
| Styling | Tailwind CSS + Radix UI |
| i18n | next-intl |

## Environment Strategy

| Branch | Environment |
|--------|-------------|
| dev | Development |
| stage | Staging |
| main | Production |

## Development Workflow

1. Read & understand the requirement in `docs/requirements/`
2. Review architecture in `docs/architecture/`
3. Determine which repos need changes
4. Implement changes in affected subrepos
5. Test locally
6. Commit to `dev` branch
7. Deploy and verify

## Submodule Commands

```bash
# Clone with submodules
git clone --recurse-submodules <repo-url>

# Initialize submodules after clone
git submodule update --init --recursive

# Update submodule to latest
cd kameleon-backend
git pull origin dev
cd ..
git add kameleon-backend
git commit -m "Update backend submodule"
```

## Key Implementation Principles

1. **Follow apostille patterns** — Reference `/Users/sim4r4/sim4r4/repos/apostille/` for CDK, Lambda, and frontend patterns
2. **Hexagonal architecture** — Domain > Application > Infrastructure
3. **Validate inputs** — Use Zod for all API inputs
4. **DI container** — Get repositories/services from container
5. **Localization** — All user-facing content supports i18n
