# MarketPulse

**Build. Analyze. Prioritize. Convert.**

An AI-ready B2B sales and marketing intelligence platform designed for a fictional jewellery ERP provider. MarketPulse brings account management, sales opportunities, website engagement, explainable buying-intent scoring, campaign targeting and performance analytics into a single workspace.

Inspired by account-based marketing (ABM) and go-to-market (GTM) concepts. This is an independent educational MERN project for SDE assessment preparation, not an official Demandbase product.

![Status](https://img.shields.io/badge/status-planning-blue)
![Stack](https://img.shields.io/badge/stack-MERN-61DAFB)
![Architecture](https://img.shields.io/badge/architecture-modular%20monolith-informational)

> **Current status — 8 December 2026:** Planning and architecture documentation. The repository contains `README.md`, [architecture.md](architecture.md) and [implementation_plan.md](implementation_plan.md). Application source, dependency installation, database configuration, runtime tests and deployment are not yet available.

## Problem statement

Sales and marketing teams often maintain fragmented customer information, struggle to identify meaningful buying signals and lack visibility into campaign and sales performance. MarketPulse proposes a centralized platform to help a jewellery ERP provider identify potential customers, prioritize account engagement and coordinate follow-ups using evidence-backed insights.

## Key features

| Module | Planned capabilities |
| --- | --- |
| Authentication and user management | Registration, login/logout, JWT, password hashing, profile management, role-based access |
| Company management | Account CRUD/archive, search, filters, sorting, pagination and intent profiles |
| Contacts and leads | Company contacts, representative assignments, sales stages, notes, follow-ups and conversion |
| Website activity tracking | Demo ERP website, visitor attribution, tracked events and activity timelines |
| Buying intent scoring | Server-side weighted scoring, Low/Medium/High classification, score breakdown and duplicate prevention |
| Campaign management | Campaign CRUD, audience criteria, company selection, status and performance |
| Analytics dashboard | Database-backed KPIs, sales trends, campaign performance and representative performance |
| Tasks and notifications | Assigned follow-ups, due dates, status, persisted alerts and Socket.IO updates |

Optional AI extensions, after the core application is functional: account summaries, a sales assistant, natural-language search, advanced intent scoring and campaign-content generation.

## User roles

| Role | Responsibilities |
| --- | --- |
| Admin | User and role management; platform-wide records, analytics and settings |
| Sales Manager | Sales team and account assignments; lead conversion and team performance |
| Sales Representative | Assigned accounts and leads; interactions, status updates and follow-up tasks |
| Marketing Manager | Campaign audiences, campaign management and marketing analytics |

Access control must be enforced by the backend for both operations and individual records.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React.js, JavaScript, HTML5, CSS3, React Router |
| Backend | Node.js, Express.js, REST APIs |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| Real-time communication | Socket.IO |
| Proposed UI and visualization | Tailwind CSS, Recharts; subject to design approval |
| Proposed development tooling | Vite, Fetch API, Git, GitHub, Postman |

Specific dependency versions, test frameworks and deployment providers will be recorded after selection and verification.

## High-level architecture

```mermaid
flowchart TD
    Users["Sales and marketing users"] --> CRM["React CRM"]
    Visitors["Website visitors"] --> Demo["ERP demo website"]
    CRM -->|HTTPS REST| API["Express API"]
    Demo -->|Tracking events| API
    API --> Services["Authorization and business services"]
    Services --> DB[("MongoDB")]
    Services --> Notifications["Notification service"]
    Notifications --> DB
    Notifications -->|Socket.IO| CRM
```

The proposed architecture is a three-tier modular monolith. React handles presentation; Express enforces authentication, validation and business rules; Mongoose persists records in MongoDB. Socket.IO delivers real-time notifications, while MongoDB remains the authoritative record.

See [architecture.md](architecture.md) for detailed component and deployment diagrams, data relationships, API contracts, security decisions, testing gates and unresolved design questions.

## Business workflow

1. Admin provisions users and target accounts.
2. Sales teams manage companies, contacts and leads.
3. The fictional ERP website records engagement signals.
4. The intent engine validates and deduplicates activities, calculates account scores and exposes the evidence.
5. Marketing selects relevant campaign audiences; sales teams prioritize opportunities and assign follow-ups.
6. Notifications and role-scoped dashboards report relevant outcomes.

### Explainable buying-intent scoring

| Activity | Points |
| --- | ---: |
| Homepage visit | 5 |
| Product page visit | 10 |
| Pricing page visit | 20 |
| Brochure download | 15 |
| Contact form submission | 30 |
| Repeated website visit | 10 |

The initial proposed engine sums accepted event points and caps the account score at 100. Scores of 0–39 are Low, 40–69 Medium and 70–100 High. The score is a rule-based engagement indicator, not a validated probability of purchase or a machine-learning prediction. Repeat visits and attribution policies require detailed design approval.

## Database design

Nine required MongoDB collections:

`Users`, `Companies`, `Contacts`, `Leads`, `Activities`, `Campaigns`, `CampaignAccounts`, `Tasks` and `Notifications`.

The architecture document includes proposed schemas, relationships, constraints and indexing strategies. Physical Mongoose schemas will be finalized and tested during development.

## Repository structure

**Current repository:**

```text
ai/
├── README.md
├── architecture.md
└── implementation_plan.md
```

**Proposed application structure (not yet created):**

```text
ai/
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       └── layouts/
├── backend/
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── services/
│   ├── utils/
│   └── tests/
├── docs/
├── agent.md
├── description.md
├── architecture.md
└── README.md
```

## Getting started

Clone the repository and review the architecture:

```bash
git clone https://github.com/Amankr0075/ai.git
cd ai
```

The repository is currently documentation-only. Application installation, environment variables, database seeding, start/build/test commands and deployment instructions will be added when the corresponding implementation has been verified. There is no runnable demo yet.

Planned environment requirements: a compatible Node.js runtime, npm, MongoDB (local or Atlas), and Git. Keep credentials in environment variables and provide a sanitized `.env.example` when backend configuration is introduced.

## Development roadmap and progress

See [implementation_plan.md](implementation_plan.md) for the dependency-ordered backlog, task-level acceptance gates, indicative estimates, test strategy and release checklist. Implementation remains pending approval.

| Phase | Deliverables | Status |
| --- | --- | --- |
| 0 | Repository and architecture documentation | Complete — documentation only |
| 1 | Requirements validation, wireframes, RBAC, ER diagram and API design | In planning |
| 2 | React project setup, navigation, responsive layout | Not started |
| 3 | Express setup, MongoDB connection, schemas, validation | Not started |
| 4 | Authentication, authorization and user management | Not started |
| 5 | Companies, contacts, leads, tracking, scoring and campaigns | Not started |
| 6 | Analytics, task management and real-time notifications | Not started |
| 7 | Integration testing, Postman collection, deployment and demo | Not started |
| Optional | AI-assisted capabilities | Deferred until core completion |

### Assessment readiness checklist

- [x] GitHub repository initialized
- [x] Proposed architecture documented
- [x] Project README and development status documented
- [ ] Requirements and design decisions approved
- [ ] Frontend and backend implemented and integrated
- [ ] Database schemas and indexes verified
- [ ] Authentication and authorization tested
- [ ] Core business workflows tested
- [ ] API documentation and Postman collection completed
- [ ] Environment configuration and setup instructions verified
- [ ] Production deployment and smoke testing completed
- [ ] Presentation, screenshots and demonstration video prepared

## Security, performance and quality

- Passwords must be hashed with bcrypt; private APIs require authentication and role/record-level authorization.
- Validate API inputs, ObjectIds, filters, pagination and allowed status transitions.
- Keep secrets outside source control and avoid real personal data in demo fixtures.
- Deduplicate events, bound queries, index frequent database lookups and centralize error handling.
- Test scoring boundaries, permission failures, duplicate events, analytics accuracy, notification recovery and API failures.
- Keep the design simple and maintainable; introduce additional infrastructure only when justified.

## Testing and deployment status

No automated tests or runtime checks have been executed because application source is absent. The proposed verification plan includes unit tests, API integration tests, manual Postman testing and browser end-to-end checks. Hosting and deployment are pending.

## Development workflow

This repository also demonstrates GitHub integration with ChatGPT for AI-assisted documentation and development. Use descriptive branches and commits, review changes before merging pull requests, and keep implementation status and verified test results up to date. Changes requiring new architectural decisions should be approved before implementation.

## Documentation

| Document | Status |
| --- | --- |
| [README.md](README.md) | Current project overview and progress tracking |
| [architecture.md](architecture.md) | Detailed proposed technical architecture — merged in PR #2 |
| [implementation_plan.md](implementation_plan.md) | Proposed implementation backlog and verification plan |
| Project requirements (`description.md`) | Planned repository addition |
| Engineering rules (`agent.md`) | Planned repository addition |
| API documentation, Postman collection and setup guide | Pending implementation |

## Change log

| Date | Change |
| --- | --- |
| 7 Dec 2026 | Initial repository and GitHub integration README |
| 8 Dec 2026 | Added MarketPulse architecture through [PR #2](https://github.com/Amankr0075/ai/pull/2) |
| 8 Dec 2026 | Updated README to document MarketPulse scope, architecture, planned features and verified repository status |

| 8 Dec 2026 | Added proposed implementation plan with phased delivery and acceptance gates |

**Maintainer:** [Aman Kumar](https://github.com/Amankr0075) · B.Tech Computer Science & Engineering

