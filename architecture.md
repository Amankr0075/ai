# MarketPulse — Proposed Technical Architecture

**Version:** 1.1 | **Date:** 8 December 2026 | **Status:** Proposed architecture (implementation pending)

**Project:** MarketPulse — AI-Powered B2B Sales & Marketing Intelligence Platform

**Requirements baseline:** Supplied MarketPulse project brief (5 December 2026), with the subsequent SRS (7 December 2026). This repository currently contains no application source. The proposed companion documents `description.md`, `README.md` and `agent.md` are not yet committed here.

This document is a design proposal, not a claim that any component exists or works. Approve the design incrementally before implementation. All names below are proposed unless explicitly sourced from the brief.

## 1. Architectural goals and constraints

MarketPulse helps a fictional jewellery ERP vendor centralize target business accounts, track website engagement, prioritize sales opportunities, coordinate marketing campaigns and manage follow-ups. Intended users are Admins, Sales Managers, Sales Representatives and Marketing Managers. This is an independent educational implementation of account-based marketing concepts; commercial-grade visitor identity resolution, real advertising integrations, multi-tenancy and billing are outside the mandatory scope.

### Technology selection

| Layer | Required stack | Proposed implementation choice |
| --- | --- | --- |
| Web client | React.js, JavaScript, HTML5, CSS3, React Router | Vite for build tooling, Tailwind CSS for styling, Fetch for HTTP and Recharts for analytics, subject to approval |
| API | Node.js, Express.js, REST | Modular services with shared validation, authorization and error middleware |
| Persistence | MongoDB, Mongoose | MongoDB Atlas or local MongoDB; select deployment and transaction support before implementation |
| Identity | JWT, bcrypt | Server-validated session, hashed passwords and least-privilege access |
| Real-time | Socket.IO | Authenticated notification delivery with REST recovery |
| Development | Git/GitHub, Postman | Unit/integration tests and CI to be configured alongside code |

Dependency versions and deployment providers are intentionally not fixed before compatibility and assessment constraints are checked.



Use the required MERN stack with a small modular monolith. Preserve a clear separation between React presentation, authorized Express endpoints, business logic and MongoDB persistence. Support demonstration-sized data with sensible indexes, bounded queries and duplicate handling; avoid premature distributed architectures. The real-time channel accelerates updates but MongoDB remains the source of truth.

| Decision | Why | Tradeoff |
| --- | --- | --- |
| One Express backend | Straightforward deployment, testing and debugging | Scale components separately only if evidence requires it |
| REST resources | Simple observable contracts for UI and Postman | Coordinate multi-resource changes server-side |
| Mongoose references | Fits brief's nine related collections without duplicating mutable records | Queries may need joins/population or aggregation |
| Deterministic event scoring | Testable, explainable and independent of an AI provider | Does not predict actual purchase probability |
| Persistent notifications + Socket.IO | Real-time experience with reconnect recovery | Must enforce recipient authorization and handle retries |
| Single educational deployment | No multi-tenant isolation requirement in brief | True multi-tenant SaaS would require separate approved authorization/design work |

## 2. Component and data flow

```mermaid
flowchart TD
  U["Sales / marketing users"] --> R["React CRM"]
  V["Demo website visitors"] --> W["ERP demo pages"]
  R -->|HTTPS REST| E["Express API"]
  W -->|Validated tracking events| E
  E --> A["Auth, validation, RBAC"]
  A --> S["Module controllers and services"]
  S --> M[("MongoDB / Mongoose")]
  S --> N["Notification service"]
  N --> M
  N -->|Socket.IO| R
```

React renders forms, tables, charts and role-specific navigation. Express validates and authorizes access, and performs all authoritative business rules. Use protected routes and shared error/response conventions. The demo website may share the React application under public routes rather than require a separate deployment; its event endpoint is public only to the extent needed and uses a controlled demo attribution mechanism.

## 3. Proposed repository organization

```text
marketpulse/
  agent.md
  README.md
  architecture.md
  description.md
  frontend/
    src/
      components/      # shared accessible UI
      pages/           # route screens
      features/        # module logic, as needed
      services/        # HTTP client
      layouts/
      App.jsx
  backend/
    config/
    models/
    routes/
    controllers/
    middleware/
    services/
    utils/
    tests/
    app.js             # Express configuration, reusable for tests
    server.js          # startup, DB and socket lifecycle
    .env.example
  docs/                # verified API contracts/Postman/wireframes as added
```

Create directories only when necessary. File names, source layout, dependency versions and runtime tooling must follow actual repository conventions if existing code is discovered. No extra frontend state or backend repository abstraction without need.

## 4. Data model / ER diagram

MongoDB collections named in the brief are mandatory. ObjectId references below require application-level integrity checks; MongoDB references do not enforce foreign keys automatically. All applicable documents have timestamps. User roles and status strings use validated enums; index names and numeric field types to be finalized during the Phase 1 detailed-design review.

```mermaid
erDiagram
  USERS ||--o{ LEADS : assigned
  USERS ||--o{ TASKS : assigned
  USERS ||--o{ NOTIFICATIONS : receives
  USERS ||--o{ CAMPAIGNS : creates
  COMPANIES ||--o{ CONTACTS : contains
  COMPANIES ||--o{ LEADS : contains
  CONTACTS o|--o{ LEADS : relates
  COMPANIES o|--o{ ACTIVITIES : attributed
  COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : selected
  CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : targets
  LEADS o|--o{ TASKS : links
  COMPANIES o|--o{ TASKS : links
```

Unattributed events may carry a demo visitor ID rather than a company; they contribute to a company score only after valid attribution. User-to-company assignment and manager/team association are additional proposed relationships needed for brief permissions, pending confirmation.

| Collection | Proposed fields and constraints | Query/index candidates |
| --- | --- | --- |
| Users | name, normalized email, passwordHash, role, active status; assigned manager/team relation if approved | unique email; role + team where needed |
| Companies | name, website, industry, location, employeeCount, annualRevenue, size, status, intentScore 0–100; assignedRep/manager references proposed; archive marker if approved | name search; status/industry/location/size based on filters; intentScore, annualRevenue sorting; assignments |
| Contacts | firstName, lastName, email, phone, designation, companyId | companyId; contact search fields |
| Leads | companyId, contactId (requiredness TBD), assignedRepId, stage, notes, follow-up link/date; opportunity value and conversion timestamp proposed for analytics | assignedRepId + stage, companyId, createdAt |
| Activities | stable eventId, companyId or visitorId, eventType, page, timestamp, sessionId, bounded metadata | unique eventId; companyId + timestamp; visitor/session lookup |
| Campaigns | name, description, industry, location, minIntentScore, companySizes, start/end, status, createdBy; measurable target TBD | status, createdBy, start/end where queried |
| CampaignAccounts | campaignId, companyId; selectedAt; approved attribution/link data if required | unique campaignId + companyId; companyId |
| Tasks | title, assigneeId, companyId and/or leadId, dueDate, status, completion timestamp | assigneeId + status + dueDate |
| Notifications | recipientId, type, reference IDs, message or safe payload, readAt, dedupe key | recipientId + createdAt; unique recipient/type/event key if adopted |

### Model rules

- Companies: Small/Medium/Large; Prospect/Customer/Inactive; nonnegative employee counts and revenue; clarify company size methodology/currency.
- Leads: New, Contacted, Qualified, Proposal, Negotiation, Converted, Lost. Validate permitted transitions; do not assume stages must be strictly sequential without confirmation. Lead contact must belong to the same company. Notes can be embedded while bounded; task data stored once in Tasks.
- Campaign: Draft, Active, Completed; start date no later than end date; intent threshold 0–100. Store selected audience relationships, not duplicate whole accounts.
- Task: Pending, In Progress, Completed, Overdue. Prefer deriving overdue from dueDate + non-completed state unless persisted status is required and synchronized.
- Index candidates are not a demand to create every index. Review actual query patterns, selectivity, execution plans and write cost. Use bounded server-side pagination with deterministic tie-break sorting. Keep case-insensitive substring search safe; choose text/prefix strategy after reviewing requirements.
- Decide archive/deletion policy for references, cascading and history before CRUD work. Avoid silently orphaning records.

## 5. API design

The following endpoints are **reference contracts from the brief**, not working endpoints. Additional routes are proposed only to meet already-required functionality; finalize method, paths, validation and schemas during the Phase 1 detailed-design review. No undocumented endpoints or packages are assumed.

| Domain | Brief reference endpoints | Additional contract needs (proposed) |
| --- | --- | --- |
| Auth/users | POST /api/auth/register; POST /api/auth/login; GET /api/users | logout, profile, password change, user CRUD/roles, settings |
| Companies | GET/POST /api/companies; GET/PUT/DELETE /api/companies/:id | account assignment, role-scoped timeline/score breakdown |
| Contacts | GET/POST /api/contacts | edit/delete, company filter/search |
| Leads | GET/POST /api/leads; PUT /api/leads/:id | details, assignment, notes and follow-up/conversion |
| Activities | GET/POST /api/activities | scoped filters; tracking ingestion and controlled identity linkage |
| Campaigns | GET/POST /api/campaigns | detail/update/archive, audience preview/selection, performance |
| Tasks | GET/POST /api/tasks | update/complete/assignment and overdue view |
| Notifications | GET /api/notifications | read-state management and authenticated Socket.IO events |
| Analytics | GET /api/analytics/dashboard | role-scoped aggregate KPIs and charts |

Proposed conventions: JSON; appropriate 200/201/204 successes, 400 invalid input, 401 missing/invalid authentication, 403 disallowed access, 404 absent or deliberately concealed inaccessible resources, 409 conflicts and safe 500 errors. Agree error envelope with machine-readable code, human-readable message and optional field errors. Validate allowed sort/filter keys, ObjectIds, dates, enums, request body and page/limit; apply scope to list queries before pagination and aggregation. Do not leak implementation stack traces. Document exact request/response examples only when contracts are approved/verified.

## 6. Authentication and authorization

JWT and bcrypt are required. Propose short-lived tokens, revocation/logout behavior and storage approach after confirming deployment topology: same-origin secure HttpOnly cookies may reduce token theft by scripts but require CSRF protection; cross-origin configurations need careful CORS, cookies and HTTPS. Do not store plaintext passwords, expose hashes or permit client-supplied elevated role assignment. Review session expiration, disabled-user behavior, password changes and registration versus admin provisioning.

| Capability | Admin | Sales Manager | Sales Rep | Marketing Manager |
| --- | --- | --- | --- | --- |
| Users/role management | All | Team management only, exact rules TBD | Own profile | Own profile |
| Companies | All | Team/allowed accounts | Assigned only | Target-audience read subset, confirm |
| Contacts/leads | All | Team scope | Assigned resources | Campaign-relevant data only, confirm |
| Activities/intent | All | Allowed accounts | Assigned accounts | Targeting-relevant evidence, confirm |
| Campaigns | All | Read scope TBD | No management by default | Create/manage campaigns and audiences |
| Tasks | All | Team scope proposed | Assigned/own tasks | Scope TBD |
| Analytics | All | Team sales | Own assigned scope proposed | Marketing |
| Notifications | Admin access as warranted | Own recipient | Own recipient | Own recipient |

This matrix refines the brief provisionally; unspecified permissions **deny by default** until approved. Every endpoint resolves current user identity, role and allowed record scope on the server, including entity ID lookups and list/aggregation filters. Socket.IO authenticates connection and uses server-controlled recipient rooms, never arbitrary client-selected recipients.

## 7. Core business workflows

### 7.1 Activity tracking and explainable intent

ERP website: Home, Product, Pricing, About, Contact and brochure download. Use simulated company identification or a demo form as allowed by the brief. Persist an event only after event type/payload validation; derive weight on the server, not from client input. Prevent abuse with bounded metadata, deduplication, rate limits and controlled attribution.

| Accepted activity | Weight |
| --- | ---: |
| Homepage visit | 5 |
| Product page | 10 |
| Pricing page | 20 |
| Brochure download | 15 |
| Contact/enquiry form | 30 |
| Repeated visit | 10 |

Score = min(100, sum of accepted deduplicated event weights). Low = 0–39, Medium = 40–69, High = 70–100. Example: first five types once each → 80, High. The brief does not define recency decay, scoring windows or repeat-visit semantics; do not silently add them.

```mermaid
flowchart TD
  E["Incoming event"] --> V{"Valid and attributable?"}
  V -->|No| X["Reject or hold unattributed"]
  V -->|Yes| D{"Already accepted?"}
  D -->|Yes| I["Idempotent no-op"]
  D -->|No| P["Persist unique event"]
  P --> C["Calculate score and breakdown"]
  C --> H{"Crosses into high intent?"}
  H -->|Yes| N["Persist and emit notification"]
  H -->|No| U["Return current score"]
  N --> U
```

Implementation design to approve: unique eventId index; compute from accepted events, avoid unsafe read-modify-write concurrency. For MongoDB deployments supporting transactions, evaluate atomic event + score updates with retry; otherwise choose an idempotent reconciliation or query-derived approach and document eventual consistency. Never count retry duplicates, never send duplicate high-intent notifications, and test concurrent writes and recovery after partial failure. Separate legitimate repeated visits from retries by approved session/time rules. Display actual event evidence and explain capped score.

### 7.2 Lead and campaign flows

Create contacts under companies; validate lead references, assignments and stages. Create follow-up tasks without duplicating their lifecycle. Campaign creation applies industry/location/size/minimum-intent criteria; preview matched accounts; persist selected links. Agree whether audience is a snapshot or dynamic. Campaign engagement may be synthetic/recorded in demo, not simulated as real email/ad delivery. Record attribution explicitly before computing campaign enquiries and conversions.

### 7.3 Analytics

Use authorized MongoDB aggregation pipelines. Required KPIs: total companies, contacts, leads, high-intent accounts (score >=70), active campaigns, converted leads, conversion rate and estimated open revenue pipeline. Required charts: leads by status, industry, monthly lead generation, campaign performance, high-intent companies, representative performance.

Proposed overall conversion rate = converted leads / total leads × 100; zero denominator displays 0% or no-data as agreed. Pipeline = sum of estimated value of open opportunities excluding Converted/Lost, after currency and value semantics confirmed. Campaign conversion denominator (targeted leads vs companies) and attribution rules remain open. Use explicit time zones/time windows and consistent filters. No hardcoded or unauthorized dashboard data.

### 7.4 Tasks and notifications

Persist user assignments and due dates. Produce notices for transition into High Intent, lead assignments, approaching follow-up due dates, lead stage changes and campaigns reaching target. Finalize recipients, lead-change semantics, reminder window and campaign target definitions. Use deterministic event/deduplication keys and a simple approved scheduler or due-check mechanism for time-based notifications; demonstrate how it behaves during restarts. Persist first, then emit to authenticated recipient sockets. Clients refresh unread history via REST after reconnect. Never depend on socket delivery for correctness.

## 8. Original UX design direction (proposal)

**Design around decisions, not replication.** A restrained, accessible editorial analytics workspace with a clear account-priority view, practical information density and original brand/visual tokens. Desktop sidebar and mobile-friendly navigation, role-based menus, shared forms/tables, no decorative complexity.

| Screen | Primary purpose |
| --- | --- |
| Login / Register | Secure identity and clear form errors |
| Dashboard | Authorized KPIs/charts, priority accounts and useful next action |
| Companies | Search/filter/sort, pagination, intent evidence and assignments |
| Company Details | Account profile, contact/lead links, chronological event timeline, score breakdown |
| Contacts / Leads | Manage relationships and stages, record notes, schedule follow-ups |
| Campaigns / Details | Audience criteria and preview, selected records, outcomes |
| Tasks / Notifications | Due/overdue work, alerts and historical read state |
| User Management / Profile | Admin provisioning/roles and user self-service |

Differentiating proposals: (1) evidence-first score trail showing which accepted events contributed points; (2) prioritized follow-up queue showing score and task urgency without opaque AI ranking; (3) campaign audience preview showing reasons for inclusion. These are modest extensions of required workflows, not claims of novel algorithms. Approve detailed wireframes before styling. Use readable typography, contrast, focus indicators, keyboard access, form labels, state feedback and responsive layouts.

## 9. Quality and operational design

- Centralized errors and structured sanitized logs; graceful startup/shutdown, database connection failures, configuration validation and server-side input protection.
- Measure query performance before adding caches; use indexes, bounded payloads, server pagination, debounce search and avoid redundant React requests and renders.
- Separate development/test databases and synthetic fixtures. Use repeatable seed data only with approved reset behavior. Verify real data-driven charts with known fixtures.
- Unit test pure score/math/eligibility functions; integration test REST and permission boundaries; Postman for required independent API checks; browser/E2E verification of the key demo journey.
- Document environment keys once chosen (DB URI, JWT secret, app origin, port and optional AI provider). No secrets in Git; no real contacts in assessment fixtures. Validate security and HTTPS before deployment.
- Deployment provider, runtime versions, package manager, CI, test runner, hosting topology and monitoring are undecided. Choose based on actual assessment constraints; do not introduce Kubernetes, queues, distributed cache or separate AI services without evidence.

## 10. Optional AI boundary

Core scoring remains deterministic. The optional account summary, sales assistant, natural-language search, advanced scoring and campaign generator come after core gates unless explicitly reprioritized. An approved LLM integration would operate server-side using authorized minimal records; provider/model/key management and data policy must be verified. Validate structured outputs against allowlisted filters and refuse unsupported actions; never directly execute generated DB queries. Label AI content, show evidence, handle timeouts/errors and preserve functionality without AI. Do not claim buying likelihood as certainty.

## 11. Approval questions and tradeoffs

| ID | Required decision |
| --- | --- |
| Q01 | How are accounts provisioned (public registration safe default vs admin approval), teams defined and account/lead assignments and access scoped? |
| Q02 | How is a demo visitor linked to a company? What qualifies as a repeat visit, and how should retry/concurrent scoring consistency work in the chosen MongoDB environment? |
| Q03 | What counts as campaign attribution, target achievement and conversion? What pipeline value/currency and denominator should be used? |
| Q04 | Delete vs archive behavior, stage transitions, required contact/lead relations, reminder window and notification recipients? |
| Q05 | Local vs Atlas database, allowed frontend styling/chart choices, hosting, deadline and whether optional AI is feasible or expected? |
| Q06 | Approve original wireframes, scope of system settings and UX differentiators? |

The first implementation phase must not start until the relevant decisions and acceptance criteria are approved. Unknowns that are not needed for the first slice may be explicitly deferred and tracked.

## 12. Delivery architecture and rollout

### 12.1 Proposed deployment topology

```mermaid
flowchart TD
  B["Browser: CRM / ERP demo"] -->|HTTPS| F["Static React hosting"]
  B -->|HTTPS REST / WSS| API["Node.js + Express + Socket.IO"]
  API -->|Private authenticated connection| DB[("MongoDB")]
  API -.->|Optional, server-side only| AI["LLM provider"]
```

A single backend instance is sufficient for the initial assessment workload. Deploy frontend assets separately or serve them from Express using a same-origin configuration. Restrict CORS to known origins if separate hosting is selected, require HTTPS/WSS, store DB and JWT credentials in deployment secrets and never expose them through bundled frontend variables. Startup should fail clearly for missing configuration; health/readiness checks should report service availability without exposing credentials. Use synthetic demo records, backups appropriate to the selected database and repeatable deployment/rollback steps. If measured load warrants scaling horizontally later, review Socket.IO connection routing and shared adapter requirements, scheduler coordination and database connection pools before adding infrastructure.

### 12.2 Incremental delivery gates

| Phase | Deliverable | Acceptance gate |
| --- | --- | --- |
| 1 | Requirements, routes, wireframes, ER model | Approve scope, RBAC, schema and API contracts |
| 2 | React shell and dashboard layout | Navigation, responsive UI, loading/empty/error states |
| 3 | Express and database foundation | Configuration, schema validation and integration tests |
| 4 | Authentication and authorization | Valid/invalid login, role and record-scope denial tests |
| 5 | Company, contact, lead, tracking, scoring, campaigns | End-to-end CRUD; duplicate/retry handling; scoring boundaries; campaign selection |
| 6 | Analytics, tasks, notifications | KPIs checked against fixtures; persisted notifications and reconnect recovery |
| 7 | Verification and deployment | Postman collection, test suite, deployment smoke test, documentation and demonstration |
| Optional | AI extensions | Core complete; provider privacy, output validation and fallback reviewed |

Each implementation task should be approved, independently tested and reviewed before proceeding. Record actual test outcomes, decisions, known risks and commands in the project README when it is introduced.

### 12.3 Architecture-level acceptance scenarios

| Scenario | Expected outcome |
| --- | --- |
| Unauthenticated CRM request | 401; no private records returned |
| Sales representative requests another representative's account by ID | Denied according to approved scope policy; no data leakage |
| Duplicate event ID submitted concurrently | A single accepted activity and a single score effect |
| Scores 39, 40, 69, 70, 100 and raw total above 100 | Correct Low/Medium/High boundaries and max-100 cap |
| Visitor identity not linked to a company | No company receives unverified intent points |
| Lead conversion and company analytics refresh | Database-backed, permission-filtered results match fixtures |
| Socket disconnect and reconnect | Persisted notification history and unread state are recoverable via REST |
| Empty dashboard dataset | No division-by-zero, misleading counts or broken charts |
| API/database error | Safe error response and actionable UI feedback; no sensitive stack trace |
| Optional AI provider unavailable | Required deterministic workflows remain fully usable |

These are proposed verification criteria, not executed test results.

## 13. Architecture review and maintenance

This proposal covers the brief's required stack, roles, modules, collections, reference endpoints, pages, scoring, analytics, task/notification behavior and non-functional requirements. It is not a final physical schema or API contract; those need the Phase 1 detailed-design review. Record each approved architectural change in the future README with decision ID, rationale, alternatives, consequences, affected tests and actual implementation status. Update diagrams and contracts after verified changes.