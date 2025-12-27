# Kameleon Functional Requirements

## User Management

### REQ-001: User Registration
- Users can register with email and password
- Email verification required
- Creates user profile with free tier subscription

### REQ-002: User Authentication
- Email/password login
- JWT token-based sessions
- Password reset via email

### REQ-003: User Profile
- View and update profile (name, locale)
- View subscription status
- Delete account

## Axioms

### REQ-010: Default Axioms
System provides default axioms:
- Be factual
- Every sentence counts
- Serve the audience
- Be actionable

### REQ-011: Custom Axioms
- Users can create custom axioms
- Edit and delete custom axioms
- Reorder axioms (affects application priority)

### REQ-012: Axiom Toggle
- Users can enable/disable individual axioms
- Disabled axioms not applied during transformation

## Templates

### REQ-020: Default Templates
System provides templates for:
- Engineering (specs, acceptance criteria)
- Product (problem/solution, metrics)
- Leadership (executive summary, ROI)

### REQ-021: Custom Templates
- Users can create custom templates
- Define sections with:
  - Name
  - Description
  - Required/optional
  - Guidelines

### REQ-022: Template Duplication
- Duplicate existing template as starting point
- Edit duplicated template

## Personas

### REQ-030: Persona Creation
- Create persona with name and description
- Optional: title/role

### REQ-031: Calibration Examples
Add examples to train persona:
- Before/after pairs (revision examples)
- Liked content (what they approve)
- Disliked content (what they reject)
- Notes for context

### REQ-032: Profile Extraction
- Trigger calibration after adding examples
- AI extracts preferences:
  - Preferred tone
  - Technical depth tolerance
  - Approval/pushback triggers
  - Terminology preferences
  - Revision patterns
- Generates prompt instructions for transformation

### REQ-033: Model Reviewer
- Toggle persona as model reviewer
- Model reviewers can simulate feedback

## Documents

### REQ-040: Document Creation
- Create document with title
- Select template (optional)
- Select target persona
- Select axioms to apply

### REQ-041: Document Editor
- Rich text editor for content
- Auto-save drafts

### REQ-042: Document Transformation
- Apply axioms + template + persona
- Show original vs transformed side-by-side
- Show changes summary
- Save as new version

### REQ-043: Version History
- Track all document versions
- View any previous version
- Restore previous version

### REQ-044: Document Export
- Export as Markdown
- Export as PDF
- Export as DOCX (future)

## Reviews

### REQ-050: Model Review
- Request AI review using persona profile
- Returns:
  - Overall score (1-10)
  - Detailed feedback
  - Predicted approval (yes/no)

### REQ-051: Human Review
- Request review from collaborator
- Reviewer submits feedback
- Author sees feedback in document

### REQ-052: Review History
- View all reviews for a document
- Compare feedback across reviewers

## Subscription

### REQ-060: Tier Limits
| Feature | Free | Pro | Enterprise |
|---------|------|-----|------------|
| Documents/month | 5 | 50 | Unlimited |
| Personas | 2 | 10 | Unlimited |
| Transforms/month | 10 | 100 | Unlimited |
| Model reviews | No | Yes | Yes |
| Custom templates | 2 | 10 | Unlimited |
| Team members | 1 | 1 | Unlimited |

### REQ-061: Upgrade Flow
- View current plan and usage
- Upgrade to higher tier
- Manage billing (Stripe portal)

## Localization

### REQ-070: Language Support
- UI available in multiple languages
- User can set preferred locale
- Auto-detect from browser

### REQ-071: Supported Locales (MVP)
- English (en)
- Spanish (es)
