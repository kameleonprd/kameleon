# Kameleon Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend                                 │
├─────────────────────────────┬───────────────────────────────────┤
│     kameleon-home           │       kameleon-dashboard          │
│     (Public Landing)        │       (Authenticated App)         │
│     Next.js + SSG           │       Next.js + CSR               │
└─────────────────────────────┴───────────────────────────────────┘
                                        │
                                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway                                 │
│                   (REST + Cognito Auth)                         │
└─────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Lambda Functions                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │ Axioms   │ │Templates │ │ Personas │ │Documents │           │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                        │
│  │ Reviews  │ │   Auth   │ │   Sub    │                        │
│  └──────────┘ └──────────┘ └──────────┘                        │
└─────────────────────────────────────────────────────────────────┘
          │                    │                    │
          ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│    DynamoDB     │  │  AWS Bedrock    │  │    Cognito      │
│    (8 tables)   │  │  (Claude AI)    │  │   (Auth)        │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

## Data Model

### Users
- `userId` (PK) - Cognito sub
- `email`, `name`, `preferredLocale`
- `subscriptionTier` - free | pro | enterprise
- `subscriptionStatus` - active | trialing | canceled

### Axioms
- `userId` (PK), `axiomId` (SK)
- `name`, `description`
- `isDefault` - System-provided vs custom
- `isActive`, `sortOrder`

### Templates
- `userId` (PK), `templateId` (SK)
- `name`, `audienceType` - engineering | product | leadership | custom
- `structure` - JSON defining sections
- `isDefault`, `isActive`

### Personas
- `userId` (PK), `personaId` (SK)
- `name`, `title`, `description`
- `extractedProfile` - AI-generated preferences
- `calibrationCount`, `lastCalibratedAt`
- `isModelReviewer` - Can simulate reviews

### Calibration Examples
- `personaId` (PK), `exampleId` (SK)
- `exampleType` - before_after | liked | disliked
- `beforeContent`, `afterContent`, `content`
- `notes`

### Documents
- `userId` (PK), `documentId` (SK)
- `title`, `status` - draft | transforming | review | finalized
- `templateId`, `personaId`, `axiomIds`
- `originalContent`, `transformedContent`
- `currentVersion`

### Document Versions
- `documentId` (PK), `versionId` (SK)
- `versionNumber`, `content`
- `changeDescription`, `createdBy`

### Reviews
- `documentId` (PK), `reviewId` (SK)
- `reviewerType` - human | model
- `reviewerPersonaId` or `reviewerName`
- `status`, `overallScore`, `feedback`
- `predictedApproval` (model only)

## API Endpoints

| Domain | Endpoints |
|--------|-----------|
| /auth | register, login, refresh, forgot-password, reset-password, me |
| /axioms | list, create, get, update, delete, reorder |
| /templates | list, create, get, update, delete, duplicate |
| /personas | list, create, get, update, delete, calibrate, examples/* |
| /documents | list, create, get, update, delete, transform, versions/*, export |
| /reviews | list, create, get, update, delete, model |

## AI Services

### transformDocument
Transforms content using axioms + template + persona.

**Input**: originalContent, axioms[], template, persona
**Output**: transformedContent, changesSummary

### extractPersonaProfile
Learns preferences from calibration examples.

**Input**: examples[] (before/after, liked, disliked)
**Output**: ExtractedProfile (tone, depth, triggers, prompt)

### runModelReview
Simulates reviewer feedback based on persona profile.

**Input**: documentContent, persona
**Output**: score, feedback, predictedApproval

## CDK Stack Organization

```
AuthStack           → Cognito User Pool
    ↓
DatabaseStack       → DynamoDB Tables (8)
    ↓
StorageStack        → S3 (exports)
    ↓
ApiStack            → API Gateway
    ↓
├── AxiomHandlersStack
├── TemplateHandlersStack
├── PersonaHandlersStack
├── DocumentHandlersStack
├── ReviewHandlersStack
├── AIStack         → Bedrock integration
└── MonitoringStack → CloudWatch
```

## Environment Strategy

| Branch | Environment | Domain |
|--------|-------------|--------|
| dev | Development | dev.api.kameleon.com |
| stage | Staging | stage.api.kameleon.com |
| main | Production | api.kameleon.com |
