# Kameleon PRD Assistant

A PRD authoring assistant that adapts documents to specific reviewer preferences on the first pass, using learned profiles built from real feedback examples.

## Repository Structure

This is the **orchestrator repository** containing documentation and links to implementation repos via git submodules.

```
kameleonprd-workspace/          # Orchestrator (this repo)
├── CLAUDE.md                   # AI assistant guidelines
├── README.md                   # Project overview
├── docs/
│   ├── architecture/           # System design
│   └── requirements/           # Functional requirements
├── kameleon-home/              # Submodule: Public landing page
├── kameleon-dashboard/         # Submodule: Authenticated dashboard
└── kameleon-backend/           # Submodule: AWS CDK + Lambda
```

## Quick Start

```bash
# Clone with submodules
git clone --recurse-submodules https://github.com/Kameleon/kameleon.git

# Or initialize submodules after clone
git submodule update --init --recursive
```

## Core Concepts

### Axioms
Guiding principles for all PRD content. Every sentence must:
- Be factual
- Carry weight
- Serve the audience
- Be actionable

### Templates
Document structures tailored to audience type:
- **Engineering** - Specs, diagrams, acceptance criteria
- **Product** - Problem/solution, success metrics
- **Leadership** - Executive summary, ROI, timeline

### Personas
Individual reviewer profiles built from real examples:
1. Provide examples (liked/disliked, before/after)
2. System extracts patterns into a profile
3. Apply profile when writing for that reviewer

### Reviewers
- **Human reviewers** - Real stakeholders providing feedback
- **Model reviewers** - AI simulating reviewer preferences

## Tech Stack

- **Backend**: AWS CDK, Lambda, DynamoDB, Cognito
- **Frontend**: Next.js 14+, Tailwind CSS, Radix UI
- **AI**: AWS Bedrock (Claude)
- **Auth**: AWS Cognito + Amplify

## Development

See individual repo READMEs for setup instructions:
- [kameleon-backend](./kameleon-backend/README.md)
- [kameleon-dashboard](./kameleon-dashboard/README.md)
- [kameleon-home](./kameleon-home/README.md)

## License

Proprietary
