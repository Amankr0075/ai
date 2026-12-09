# MarketPulse — Implementation Plan

**Status:** Proposed; awaiting review before application implementation  
**Date:** 8 December 2026  
**Scope:** Educational SDE assessment project for a fictional jewellery ERP provider  
**Baseline:** [README](README.md) and [technical architecture](architecture.md). The repository is currently documentation-only. No implementation or runtime testing is claimed.

## 1. Objective and delivery strategy

Build a working, maintainable MERN application that turns account engagement into explainable sales and marketing actions. Use React, Express, Node.js, MongoDB/Mongoose, JWT, bcrypt and Socket.IO in a modular monolith. Deliver mandatory workflows before optional AI and avoid unnecessary infrastructure. Use synthetic data only.

Each increment follows: confirm requirements → propose implementation and acceptance tests → obtain approval → implement on a feature branch → run tests and review → update README and decisions → open PR → merge only after approval. Keep each PR small and independently reviewable.

## 2. Dependency-ordered backlog

All items below are unchecked; estimates are indicative focused development effort, not a promised deadline.

| Phase | Goal | Depends on | Estimate |
|---|---|---|---|
| 1 | Requirements and detailed design | Architecture | 1 day |
| 2 | Frontend foundation | 1 | 0.5–1 day |
| 3 | Backend/database foundation | 1 | 1 day |
| 4 | Identity and authorization | 2, 3 | 1–2 days |
| 5A | Companies and contacts | 4 | 1 day |
| 5B | Leads and follow-ups | 5A | 1 day |
| 5C | Demo website and intent engine | 5A | 1–2 days |
| 5D | Campaigns | 5B, 5C | 1 day |
| 6A | Tasks and notifications | 5B, 5C, 5D | 1 day |
| 6B | Analytics | 5D, 6A | 1 day |
| 7 | Integration, deployment and presentation | All mandatory phases | 1–2 days |
| Optional | AI enhancements | 7 and separate approval | Estimate after scope |

Total indicative effort: 10.5–14 days; prioritize a complete approved vertical slice if time is constrained rather than claiming incomplete features work.

### Phase 1 — Requirements and detailed design
- [ ] Add approved project brief (description.md) and engineering rules (agent.md); reconcile against architecture and SRS before coding.
- [ ] Map required use cases to four roles: Admin, Sales Manager, Sales Representative, Marketing Manager.
- [ ] Approve page wireframes, navigation, responsive design, accessibility and original brand tokens.
- [ ] Finalize RBAC matrix, record ownership, registration, team and assignment rules.
- [ ] Finalize ER diagram, field types, constraints, lifecycle rules, indexes and JSON REST contracts with errors/pagination.
- [ ] Resolve architecture questions Q01–Q06 or explicitly defer questions not needed for the next slice.
- [ ] Choose compatible dependency versions, test runner, MongoDB environment and hosting topology.
**Gate:** Approved design, requirement-to-test mapping and acceptance criteria. No coding before relevant approval.

### Phase 2 — React foundation
- [ ] Initialize frontend with approved build tooling, router, shared layouts, accessible controls and API client.
- [ ] Implement role-aware navigation shell and dashboard skeleton; distinguish placeholders from live data.
- [ ] Establish loading, empty, error, validation and responsive states.
**Gate:** Clean build, route navigation and desktop/mobile keyboard checks; no simulated data presented as live.

### Phase 3 — Express and persistence
- [ ] Initialize Express app separately from startup; configure environment validation, MongoDB connection, health endpoint, error middleware and sanitized logging.
- [ ] Create Mongoose models for Users, Companies, Contacts, Leads, Activities, Campaigns, CampaignAccounts, Tasks and Notifications as needed by each slice.
- [ ] Add validated reference checks, enums, unique and query-driven indexes, separate test DB and synthetic seeds; never commit secrets.
- [ ] Establish test scripts and CI lint/test/build checks.
**Gate:** Fresh setup succeeds, invalid configuration fails safely, schema/index tests pass; test DB cannot target production.

### Phase 4 — Authentication and authorization
- [ ] Implement approved registration/provisioning, login/logout, JWT lifecycle, bcrypt, profile, password changes, user/role management and settings.
- [ ] Protect routes and enforce operation-level and record-level scopes, including lists and aggregation. Default deny; block privilege escalation.
- [ ] Apply approved token storage, HTTPS/CORS/CSRF controls as appropriate, login rate limits and safe error messages.
**Gate:** Valid and invalid login, expired tokens, disabled users, role escalation and cross-record access tested; password hashes never exposed.

### Phase 5A — Companies and contacts
- [ ] Implement company CRUD/archive, assignments, search, filter, sorting, bounded pagination and detail pages.
- [ ] Implement company-linked contact CRUD/search and approved deletion/reference rules.
- [ ] Build account profile with related contacts, leads and later activity/score evidence.
**Gate:** Permissions, malformed IDs, validation, duplicate handling, reference integrity and pagination tested through API and UI.

### Phase 5B — Leads and follow-ups
- [ ] Implement lead CRUD, assignment, notes, company/contact linkage, opportunity value and conversion timestamps.
- [ ] Validate approved transitions: New, Contacted, Qualified, Proposal, Negotiation, Converted, Lost.
- [ ] Link follow-ups to task records without duplicating task lifecycle.
**Gate:** Assigned-user scope, mismatched contact/company, invalid transitions, conversion and follow-up flows tested.

### Phase 5C — ERP demo website and buying intent
- [ ] Create public Home, Product, Pricing, About, Contact and brochure download flows.
- [ ] Implement controlled demo visitor attribution; do not invent real identity resolution.
- [ ] Validate events, rate-limit ingestion, create stable unique event IDs and derive weights server-side.
- [ ] Store activities and show chronological timeline, points and score classification.
- [ ] Approve repeated-visit semantics and transaction/reconciliation strategy; ensure concurrent retries cannot double count.
- [ ] Score accepted events: homepage 5, product 10, pricing 20, brochure 15, contact 30, repeated visit 10; cap at 100. Low 0–39, Medium 40–69, High 70–100.
**Gate:** Verify all weights, boundaries 39/40/69/70/100, cap, unattributed events, concurrent duplicates and recovery after failure. Scores are engagement indicators, not ML purchase probabilities.

### Phase 5D — Campaign management
- [ ] Implement campaign CRUD, Draft/Active/Completed lifecycle and date checks.
- [ ] Preview eligible companies by industry, location, size and minimum intent; persist unique campaign-account links.
- [ ] Approve snapshot/dynamic audience, campaign targets, engagement and conversion attribution.
- [ ] Display recorded performance, without claiming real advertising/email delivery.
**Gate:** Audience preview matches fixtures, duplicate links rejected, stage and date validation, attribution correctness and role isolation tested.

### Phase 6A — Tasks and notifications
- [ ] Implement assigned tasks, due dates, status, completion and overdue views.
- [ ] Persist notification events for high-intent transitions, lead assignment/stage updates, approaching follow-ups and campaign target achievement.
- [ ] Approve recipient rules, reminder windows and simple restart-safe scheduler; deduplicate notices.
- [ ] Authenticate Socket.IO connections, isolate recipient rooms, restore persisted history/unread state via REST after reconnect.
**Gate:** Unauthorized socket subscription denied; duplicate events and scheduler retries do not duplicate alerts; offline/reconnect recovery and task lifecycle verified.

### Phase 6B — Analytics and final UX integration
- [ ] Build scoped database-backed KPIs: companies, contacts, leads, high-intent accounts, active campaigns, conversions, conversion rate and estimated open revenue pipeline.
- [ ] Build charts: lead stage, industry, monthly lead generation, campaign performance, high-intent companies and representative performance.
- [ ] Agree currency, pipeline inclusion, conversion denominator, timezone and date filters.
- [ ] Add evidence-first account priorities and follow-up queue; ensure charts handle empty datasets and zero denominator.
**Gate:** Every KPI and chart matches known fixtures and approved formulas; role filters apply before aggregation. No hardcoded production metrics.

### Phase 7 — Verification, deployment and handover
- [ ] Run clean install, lint, build, unit, integration, browser E2E and manual Postman checks.
- [ ] Review security: auth scope, input validation, rate limiting, secrets, safe errors, dependency vulnerabilities and socket authorization.
- [ ] Review performance: bounded results, indexes, representative queries, UI responsiveness and error recovery. Record measured results and limitations.
- [ ] Deploy approved frontend/API/database topology with HTTPS/WSS, restricted origins, deployment secrets, health checks and rollback steps.
- [ ] Run deployment smoke tests, verify repeatable setup and document environment variables and seed commands.
- [ ] Deliver README updates, API documentation/Postman collection, screenshots, demo video and presentation with architecture, tradeoffs, verified results and limitations.
**Gate:** All mandatory acceptance tests pass or blockers are explicitly reported and resolved before claiming completion.

### Optional AI (only after mandatory scope)
- [ ] Select one approved feature: account summary, natural-language account search, sales assistant, advanced scoring or campaign content generation.
- [ ] Verify provider, privacy, cost and input/output contracts; send only authorized minimal data, enforce structured outputs, and never execute generated DB queries directly.
- [ ] Label AI outputs, cite evidence from allowed account records, test hallucination/prompt-injection resistance, timeouts and deterministic fallback.
**Gate:** Core workflows operate without AI; optional feature tested separately and accurately described.

## 3. Required end-to-end demo
1. Admin authenticates; creates synthetic company, contact and a sales representative assignment.
2. Representative creates lead and follow-up; unrelated representative is denied access.
3. Visitor engages with ERP demo; accepted events produce explainable intent (first five listed event types once each total 80, High).
4. Marketing manager previews eligible accounts, creates campaign and records approved attribution.
5. Authorized user views notification, completes follow-up and updates lead.
6. Dashboard updates from database and matches fixture calculations; reconnect restores alerts.
7. Show invalid inputs, duplicate event protection and an empty dataset as reliability evidence.

## 4. Test strategy and definition of done

| Level | Minimum coverage |
|---|---|
| Unit | Scoring, status transitions, audience eligibility, KPI math, validation |
| API integration | CRUD, auth/RBAC, references, indexes, pagination, retry/concurrency, error responses |
| Browser/manual | Complete role-specific demo, mobile/responsive UX, forms, failure and empty states |
| Security | Secret handling, privilege escalation, cross-record access, public ingestion abuse, socket isolation |
| Deployment | Fresh install, DB connectivity, health endpoint, HTTPS/WSS, smoke checks and documented rollback |

A task is done only when requirements are satisfied; actual commands/results are recorded; tests and code review pass; no secrets or unrelated changes are committed; README status, API contracts and architecture decisions are updated; and the PR is reviewed. Never fabricate passing tests. Critical security/data-integrity failures block release.

## 5. Git and progress tracking

Use branches such as `feat/auth-rbac`, `feat/company-contacts`, `feat/intent-engine` and `test/release-verification`. Each PR targets main and describes scope, acceptance criteria, tests run/results, security impact, screenshots where relevant, risks and rollback. Avoid force pushes and do not merge without approval. Track each task as Not started / In progress / Blocked / Verified / Merged; record actual commit/PR links and remaining issues in README after each completed task.

## 6. Risks and decisions

| Risk | Mitigation |
|---|---|
| Ambiguous permissions or metrics | Approve RBAC, team scope and formulas before concerned modules |
| Duplicate or concurrent tracking | Unique event IDs, atomic/reconciled scoring, tested idempotency |
| Public tracking abuse | Controlled demo attribution, server validation and rate limiting |
| Unreliable notifications | Persist before emit; recipient isolation, dedupe and reconnect recovery |
| Deadline pressure | Prioritize required vertical slice; defer AI and nonessential styling |
| Deployment/configuration drift | Pin verified dependencies, sanitized examples, clean setup and smoke tests |

**Next approval:** Phase 1 scope and detailed design. Do not start application implementation merely because this plan is merged.


## 7. Developer-ready technical specification (proposed)

This section translates the roadmap into concrete contracts and implementation tasks. All newly specified API paths, field limits, permissions, infrastructure choices and policies are proposals, not additional confirmed requirements. Review the original brief/SRS and approve the unresolved decisions before implementing the affected slice. Existing architecture takes precedence over accidental inconsistencies.

### 7.1 Repository and runtime foundation

| Path | Responsibility |
|---|---|
| frontend/src/App.jsx | Router and application providers |
| frontend/src/layouts/ | Public ERP and protected CRM shells |
| frontend/src/pages/ | Route-level screens |
| frontend/src/features/{auth,companies,contacts,leads,activities,campaigns,tasks,notifications,analytics}/ | Module components and hooks |
| frontend/src/components/ | Accessible shared form, table, pagination, dialog, error and chart components |
| frontend/src/services/api.js | HTTP client, consistent errors, credentials and cancellation |
| backend/app.js | Express app configuration without listening |
| backend/server.js | Environment, DB, HTTP server and socket startup/shutdown |
| backend/config/ | Validated configuration and database setup |
| backend/models/ | Nine Mongoose models |
| backend/routes/, controllers/ | Route/middleware composition and HTTP response mapping |
| backend/services/ | Authorized business operations, scoring, aggregation, notifications |
| backend/middleware/ | Auth, RBAC, input validation, rate limiting, errors, request ID |
| backend/tests/ | Unit and integration fixtures/tests |
| docs/ | Approved contracts, ADRs, wireframes, Postman and verification evidence |

Use npm lockfiles and compatible pinned Node/dependency versions selected during Phase 1. Proposed scripts: frontend dev/build/lint/test; backend dev/start/lint/test/seed; confirm all actual names after scaffolding. Environment examples contain placeholders only: PORT, MONGODB_URI, JWT_SECRET, JWT_TTL, APP_ORIGIN, NODE_ENV; public frontend API origin only. Validate configuration at startup. Maintain separate test DB and refuse test/seed reset against production. Start with one API instance and one database; no queues, Redis, Kubernetes or microservices without measured need.

### 7.2 Physical data design proposal

Common fields: ObjectId _id, createdAt, updatedAt. References use ObjectId and service-level existence/scope validation. All text is trimmed; normalized emails stored lower-case. Monetary amounts stored as integer minor units with approved currency, never floating-point arithmetic. Date values are UTC instants. Validate both API input and schema; reject unexpected writable fields.

| Collection | Fields and constraints (proposed) | Indexes to validate |
|---|---|---|
| Users | name required 1–100; email required normalized; passwordHash excluded from normal queries/serialization; role enum Admin/Sales Manager/Sales Representative/Marketing Manager; active boolean; managerId optional User ref; tokenVersion nonnegative | unique email; managerId + active |
| Companies | name required 1–150; website optional valid HTTP(S); industry/location strings; employeeCount nonnegative integer; annualRevenueMinor nonnegative integer; currency approved; size Small/Medium/Large; status Prospect/Customer/Inactive; assignedRepId optional; archivedAt nullable; intentScore integer 0–100 (if cached) | assignedRepId + archivedAt; intentScore + _id; industry/location/size according to query plans |
| Contacts | companyId required; firstName/lastName; email optional normalized; phone optional string; designation; archivedAt nullable | companyId + archivedAt; companyId + email where useful |
| Leads | companyId required; contactId optional pending approval; assignedRepId required; title; stage enum; notes bounded entries with authorId/text/time; estimatedValueMinor; currency; convertedAt nullable; archivedAt nullable | assignedRepId + stage; companyId + createdAt; stage + createdAt |
| Activities | eventId required stable unique; visitorId/sessionId opaque; companyId nullable verified attribution; eventType enum; page allowlist; occurredAt; receivedAt; server-derived weight; metadata bounded allowlist | unique eventId; companyId + occurredAt; visitorId + sessionId |
| Campaigns | name; description; createdBy; criteria industry/location/sizes/minIntentScore; startsAt/endsAt; status Draft/Active/Completed; target metric and value pending approval | status + startsAt; createdBy |
| CampaignAccounts | campaignId; companyId; selectedAt; approved attribution data; optional attributed lead reference if policy calls for it | unique campaignId + companyId; companyId |
| Tasks | title; description; assigneeId; companyId and/or leadId; dueAt; status Pending/In Progress/Completed; completedAt; createdBy | assigneeId + status + dueAt |
| Notifications | recipientId; type; message; referenceType/referenceId; readAt; dedupeKey; createdAt | recipientId + createdAt; unique recipientId + dedupeKey |

Proposed length caps: names 150 chars, free-text descriptions 2,000, notes 1,000 per entry and at most 100 per lead until an approved alternative; pagination default 20, max 100. Do not create speculative indexes blindly: verify representative query plans, especially scoped sorting before release. Prefer archive for entities with history; prohibit orphaning. Companies archived from active lists must retain historical activities and conversion evidence according to approved analytics rules. Lead/contact/task company references must be mutually consistent. Never let clients write intentScore, passwordHash, recipient ID or system timestamps directly.

### 7.3 API conventions and contract catalogue

Base /api, JSON, UTC ISO dates, string ObjectIds. Proposed list envelope: data array, pagination object with page, limit, total, totalPages. Detail/write responses contain data. Errors contain error.code, error.message, optional fieldErrors and requestId. Use 200 read/update, 201 create, 204 delete/archive where no body, 400 malformed/invalid data, 401 invalid/missing authentication, 403 forbidden action, 404 missing or concealed out-of-scope resource, 409 duplicate/conflicting state, 429 rate limit, 500 safe generic message. Reject unsupported sort/filter properties; enforce scope before pagination/count/aggregation.

| Method / path | Payload or query | Expected behavior |
|---|---|---|
| POST /auth/register | name,email,password | Safe default role or pending approval; reject role injection |
| POST /auth/login | email,password | Verify credentials, issue approved session, return safe user |
| POST /auth/logout | none | Invalidate session per approved policy |
| GET /auth/me | none | Active identity and allowed role |
| PATCH /users/me | name, approved profile fields | Self-service only |
| PATCH /users/me/password | currentPassword,newPassword | Reauthenticate and revoke older sessions |
| GET /users | role,active,page,limit | Admin or approved manager scope |
| POST /users | name,email,password,role,managerId | Admin provision; validate manager relation |
| PATCH /users/:id | role,active,managerId,name | Admin manage; protect last active admin |
| GET /companies | search,industry,location,size,status,minIntentScore,sort,page,limit | Scoped list |
| POST /companies | name,website,industry,location,employeeCount,annualRevenueMinor,currency,size,status | Authorized create |
| GET /companies/:id | none | Scoped detail |
| PUT /companies/:id | approved editable company fields | Validate update; preserve score/history |
| DELETE /companies/:id | none | Approved archive behavior |
| PATCH /companies/:id/assignment | assignedRepId | Allowed manager/admin assignment |
| GET /companies/:id/intent | none | Score, category, event breakdown and calculation time |
| GET /contacts | companyId,search,page,limit | Scope via owning company |
| POST /contacts | companyId,firstName,lastName,email,phone,designation | Validate company access |
| GET /contacts/:id | none | Scoped contact |
| PATCH /contacts/:id | approved contact fields | Prevent inconsistent re-parenting |
| DELETE /contacts/:id | none | Archive or reject linked deletion per policy |
| GET /leads | companyId,assignedRepId,stage,page,limit | Scoped list |
| POST /leads | companyId,contactId,assignedRepId,title,estimatedValueMinor,currency | Validate references and assignment |
| GET /leads/:id | none | Detail, notes and related tasks |
| PUT /leads/:id | approved fields including stage | Validate transition; set conversion timestamp |
| POST /leads/:id/notes | text | Append bounded note with authenticated author |
| GET /activities | companyId,eventType,from,to,page,limit | Authorized event history |
| POST /activities | eventId,eventType,page,sessionId,visitor identity token | Controlled public ingestion; server determines attribution/weight |
| GET /campaigns | status,search,page,limit | Scoped list |
| POST /campaigns | name,description,criteria,startsAt,endsAt,target | Create draft |
| GET /campaigns/:id | none | Detail and selected accounts |
| PATCH /campaigns/:id | approved fields/status | Validate lifecycle/dates |
| DELETE /campaigns/:id | none | Approved archive/delete policy |
| POST /campaigns/audience/preview | criteria | Return paginated eligible scoped accounts and count |
| PUT /campaigns/:id/accounts | companyIds | Validate eligibility; atomically/reconcilably update selection |
| GET /campaigns/:id/performance | from,to | Approved attribution metrics |
| GET /tasks | status,assigneeId,companyId,from,to,page,limit | Scoped tasks |
| POST /tasks | title,description,assigneeId,companyId,leadId,dueAt | Validate references and assignee |
| PATCH /tasks/:id | approved fields/status | Enforce lifecycle and scope |
| GET /notifications | unread,page,limit | Current recipient only |
| PATCH /notifications/:id/read | none | Idempotent read timestamp |
| GET /analytics/dashboard | from,to,approved filters | Scoped metrics/charts with currency and range metadata |
| GET /health | none | Minimal readiness; no secrets |

All paths above are relative to /api. Exact methods for additional endpoints remain proposed. No real advertising sends or external contact collection. Use a request schema per write and an allowlisted DTO per response. For example, POST /companies accepts {"name":"Demo Jewels","industry":"Jewellery","size":"Small","status":"Prospect"} and returns 201 with a safe created-company DTO. POST /activities accepts an eventId and allowed event type but never a client-supplied weight. A duplicate returns a documented idempotent outcome without additional score effect; same ID with divergent payload yields conflict.

### 7.4 Authorization implementation matrix

A = all permitted records; T = designated team; O = assigned/own; C = approved campaign audience subset; D = deny. Permissions marked ? require approval, and default to D until resolved.

| Resource/action | Admin | Sales Manager | Sales Rep | Marketing Manager |
|---|---|---|---|---|
| Manage roles/users | A | T? | D | D |
| Read/update own profile | O | O | O | O |
| Company read | A | T | O | C? |
| Company create/edit/archive | A | T? | O? | D |
| Assign companies/leads | A | T | D | D |
| Contact/lead read | A | T | O | C? |
| Contact/lead write, notes, stage | A | T | O | D |
| Activities/intent read | A | T | O | C? |
| Campaign create/edit/audience | A | D | D | C? (approved marketing scope) |
| Campaign read/performance | A | T? | D | C? |
| Task create/assign/update | A | T | O | O? |
| Analytics | A | T | O | C? |
| Personal notifications | O | O | O | O |

Implement authenticate → resolve current active user → validate input → capability check → apply record scope in database filter → business service → safe DTO. Scope must not trust IDs supplied by the client; frontend menus are UX only. Administrators cannot read another user's inbox via the normal self-service endpoint. Audit sensitive writes with sanitized actor/action/resource identifiers. Test allowed AND denied paths for each approved matrix cell; no elevated public registration.

### 7.5 Frontend routes, components and UX acceptance

| Route (proposal) | Page and primary components | Required interaction |
|---|---|---|
| /login, /register | AuthForm, ErrorSummary | Form validation, safe errors, loading lock, redirect |
| /dashboard | KPI cards, date filter, charts, PriorityAccounts, FollowupQueue | Real approved role-scoped metrics; empty state |
| /companies | FilterBar, CompanyTable, Pagination, CompanyForm | Search debounce, filters, sort, create/archive confirmation |
| /companies/:id | AccountHeader, Contacts, Leads, IntentBreakdown, ActivityTimeline | Display evidence and permissions; refresh after edits |
| /contacts | ContactTable, ContactForm | Company selection scoped to access |
| /leads, /leads/:id | LeadTable, StageBadge, LeadForm, Notes, LinkedTasks | Allowed stage update, assignment, notes and follow-ups |
| /campaigns, /campaigns/:id | CampaignForm, AudiencePreview, SelectionTable, Metrics | Criteria preview then explicit selection/save |
| /tasks | TaskList, DueDate, StatusFilter | Complete/assign and clear overdue indication |
| /notifications | NotificationList, UnreadBadge | Read state persisted; reconnect refresh |
| /users, /profile | UsersTable, UserForm, ProfileForm | Admin access and self-service |
| /erp, /erp/product, /erp/pricing, /erp/about, /erp/contact | Public ERP layout, brochure action, enquiry form | Controlled demo events and explicit success/failure |

Original visual direction: use a compact sidebar, clear page titles/actions, neutral surfaces, high-contrast semantic intent badges with text labels, consistent spacing and accessible typography. Use CSS tokens for colors, borders, spacing and focus. Desktop tables may become cards or locally scroll on small screens. Each screen includes loading, empty, permission-denied, error/retry and success states. Route filters use URL query state where useful. Cancel obsolete requests, disable duplicate submits, preserve form values on recoverable failures. Use server pagination; no fetching entire database for list filters. Chart labels and numerical summaries remain accessible without color. Test keyboard navigation, focus restoration after dialogs, form labels and 320px-width layout.

### 7.6 Business logic and service algorithms

**Auth:** normalize email; check active identity; bcrypt compare; use approved token transport and expiry; validate signature/claims and current account/tokenVersion; reject changed roles/disabled accounts. Same-origin HttpOnly Secure cookie strategy is proposed, with CSRF defense for writes; if separate origins chosen, review cookie/CORS configuration. Password rules and expiration require approval.

**Lead lifecycle:** validate stage enum; proposed transitions New→Contacted→Qualified→Proposal→Negotiation→Converted, with Lost from an open stage. Reopening and skipping stages remain a business decision, not silently forbidden or allowed. Set convertedAt once at conversion; agree whether company status changes automatically. A contact must belong to the selected company. Follow-up records reference leads/company rather than storing duplicate task state.

**Intent ingestion:** validate allowlisted event type and page; verify demo attribution from server-side mapping or signed identity context; ignore untrusted company/weight fields; use unique eventId and stable payload fingerprint; treat collision with divergent data as 409. Server computes weights (5/10/20/15/30/10 as above). Sum accepted attributed events and cap at 100; classify 0–39 Low, 40–69 Medium, otherwise High. Retain raw total and event breakdown so capped scores remain explainable. Start without recency/decay unless approved. Proposed repeat policy: distinguish a new verified session from retry; add repeat bonus once per qualifying session only after rule approval. Unattributed events cannot increase any company score. Choose transaction support or an approved reconciliation strategy before coding; a unique insert alone does not make cached score updates atomic. Persist high-intent notification with stable dedupe key upon approved threshold crossing, never for retries. Test concurrent ingestion and crash/replay recovery.

**Campaign audience:** normalize criteria; use AND between dimensions, OR within selected values; omit filters only when explicitly empty; require score ≥ threshold; exclude archived accounts. Apply permitted marketing scope before preview/count. Proposed snapshot of selected IDs at activation; revalidate selection server-side. Unique compound campaign/company index prevents duplicates. If activation requires selection, failed validation must not partially activate. Approve attribution rules and target achievement before performance calculations; do not infer causation from company membership alone.

**Tasks:** dueAt stored UTC; overdue derived from dueAt < now and status != Completed. Completing an already completed task is idempotent. Validate company/lead association and assignee. Proposed reminder interval and lead time are configurable and require approval. Use persisted deduplication keys and repeatable due-check scans for restart recovery; do not send unrelated reminders.

**Notifications:** persist with unique recipientId/dedupeKey before socket emit. Use authenticated server-assigned room for the recipient; validate active user at connect and handle session expiry/revocation. Proposed event notification:new contains safe persisted DTO; reconnect fetches unread and recent list, dedupes by notification ID. REST is authoritative. If emit fails, persisted alert remains recoverable.

**Analytics:** apply record predicates before aggregation; use one consistent as-of time and documented filter semantics. Proposed total counts within allowed scope excluding archived active-list entities; converted/total leads × 100 using the same approved cohort, zero denominator 0% or explicit no-data; open pipeline sums value of open stages only and never combines unlike currencies. Monthly lead trend groups createdAt by approved timezone, filling empty periods with zero. Campaign conversions count explicitly attributed records only. Representative performance groups allowed leads by assignedRepId; define historical vs current assignee attribution. Return raw numeric metrics, labeled series and range metadata; chart formatting belongs to UI.

### 7.7 Implementation tickets and integration boundaries

| ID | Branch suggestion | Deliverable | Prerequisite |
|---|---|---|---|
| MP-01 | docs/approved-design | Brief, engineering rules, RBAC, ERD, wireframes, contracts, ADRs | Plan review |
| MP-02 | feat/frontend-shell | React routing, shared UI states and build | MP-01 |
| MP-03 | feat/api-foundation | Express, configuration, DB lifecycle, tests, CI | MP-01 |
| MP-04 | feat/auth-rbac | Users, auth, scope middleware and auth screens | MP-02/03 |
| MP-05 | feat/company-contacts | Accounts, scoped contacts and assignments | MP-04 |
| MP-06 | feat/leads | Stages, values, notes and task link contract | MP-05 |
| MP-07 | feat/intent-engine | ERP pages, events, scoring, idempotency | MP-05 |
| MP-08 | feat/campaigns | Criteria, selection, attribution and performance | MP-06/07 |
| MP-09 | feat/tasks-notifications | Task lifecycle, persisted alerts, sockets, recovery | MP-06/07/08 |
| MP-10 | feat/analytics | Tested scoped aggregation and dashboard | MP-08/09 |
| MP-11 | test/release-verification | E2E, security, setup, deployment, demo | MP-02–10 |
| MP-12 | feat/optional-ai | Separately approved AI slice and fallback | MP-11 |

For each ticket: create a short file-level implementation proposal, list affected contracts and tests, obtain approval, build API/service/model and corresponding UI slice, verify with fixtures and review diff. Keep feature flags or clearly labeled unavailable screens for unfinished functionality. Each PR includes acceptance checklist, actual commands and results, risks, screenshots when relevant, rollback and documentation changes. Rebase/merge approved dependencies normally; no force push or direct main edits.

### 7.8 Acceptance test catalogue (planned; not executed)

Use synthetic fixtures with two representatives under different managers, a marketing manager, an admin, accounts assigned to each team, linked contacts, open/converted/lost leads, events, campaigns and due tasks. Verify against fixed clocks where time matters. Test runner choice remains pending.

| ID | Scenario | Expected result |
|---|---|---|
| AUTH-01 | Valid login | Safe user/session, no password hash |
| AUTH-02 | Wrong credentials | Generic 401, no user enumeration |
| AUTH-03 | Missing, expired or tampered JWT | 401 |
| AUTH-04 | Disabled user / revoked session | Access denied |
| AUTH-05 | Public register with admin role | Reject/ignore escalation per contract |
| AUTH-06 | Rep reads another rep's ID/list | No unauthorized rows, counts or detail |
| AUTH-07 | Manager assigns outside team | Deny |
| AUTH-08 | Cross-origin/CSRF request | Reject under approved transport |
| CO-01 | Create valid company then edit | Persist, reflect safe DTO |
| CO-02 | Invalid enum/negative revenue | 400; no mutation |
| CO-03 | Search, filters and pagination | Stable results/count scoped to user |
| CO-04 | Invalid ObjectId and nonexistent ID | Safe 400/404 |
| CO-05 | Archive company with history | Preserve history, hide per policy |
| CT-01 | Create contact linked to accessible company | 201 |
| CT-02 | Link contact to forbidden/missing company | Deny without leak |
| CT-03 | Delete contact referenced by lead | Approved safe archive/rejection |
| LE-01 | Create lead with matching contact | Persist valid refs |
| LE-02 | Contact belongs to different company | 400/409 |
| LE-03 | Allowed vs forbidden stage transition | Update only allowed transition |
| LE-04 | Conversion replay | No duplicate conversion effect |
| LE-05 | Oversized note | Reject; no partial write |
| IN-01 | Six weight cases | Exact approved weight per event |
| IN-02 | Totals 0,39,40,69,70,100,120 | Correct boundaries and cap |
| IN-03 | Unverified identity | No company points |
| IN-04 | Event with client weight/company spoof | Reject or ignore untrusted values |
| IN-05 | Identical retry | Exactly one activity and effect |
| IN-06 | Concurrent duplicate requests | Exactly one activity and effect |
| IN-07 | Same eventId different payload | 409 |
| IN-08 | Partial failure after insert | Reconcile without double score |
| IN-09 | Repeat session vs retry | Approved repeat semantics enforced |
| IN-10 | High-intent threshold crossed | One eligible persisted notification |
| CA-01 | Multi-dimension criteria | Exact eligible account fixture set |
| CA-02 | Invalid dates/min score | 400 |
| CA-03 | Duplicate audience selection | Unique campaign/account link |
| CA-04 | Ineligible/out-of-scope company selection | Reject without partial write |
| CA-05 | Performance with no attributed leads | Correct no-data/zero metrics |
| TA-01 | Due time before/after fixed now | Accurate overdue state |
| TA-02 | Complete task twice | Idempotent completion |
| TA-03 | Cross-scope task change | Deny |
| NO-01 | Socket attempts another recipient room | Deny; no data exposure |
| NO-02 | Disconnect before notification emit | REST restores persisted alert |
| NO-03 | Scheduler restart/retry | One reminder per approved policy |
| NO-04 | Read same notification twice | Idempotent, owner only |
| AN-01 | Known fixture KPI calculations | Exact counts/rates/pipeline |
| AN-02 | Empty dataset | No NaN/division-by-zero |
| AN-03 | Rep vs admin dashboard | Different authorized scope only |
| AN-04 | Date range/timezone boundaries | Exact documented cohort |
| AN-05 | Different currencies | No invalid combined pipeline |
| UI-01 | 320px and desktop view | Usable layout and no clipped controls |
| UI-02 | Keyboard forms/dialogs | Labels, focus and escape work |
| UI-03 | Slow/error/empty API | Clear feedback and retry |
| UI-04 | Double submit/rapid filter changes | No duplicate effect or stale result |
| SEC-01 | NoSQL operator/unknown field injection | Rejected safely |
| SEC-02 | Repeated auth/event abuse | Rate limit applies |
| SEC-03 | DB failure | Safe error, sanitized logs |
| REL-01 | Clean checkout install/build/test | Reproducible verified commands |
| REL-02 | Invalid environment | Safe startup failure |
| REL-03 | Deployed HTTPS/WSS + smoke journey | Core workflows work |
| AI-01 | Optional provider timeout/malformed output | Core remains functional |
| AI-02 | Prompt requests forbidden account data | No unauthorized disclosure/actions |

### 7.9 Release checklist and assessment handover

Before merging each feature PR record actual test evidence. Before final release: clean dependency install and build; run all unit/integration/E2E tests; check role boundaries, data integrity, API abuse and client errors; use dependency audit with reviewed findings rather than claiming zero vulnerabilities; inspect representative database queries and payloads; validate environment isolation, synthetic seeds and rollback. Deploy approved static frontend + Node API + MongoDB with TLS and restricted origins. Document start, seed, test, deployment and rollback commands only after successful execution. Avoid committing real customer details or secrets.

Assessment demo script: explain problem → show architecture and authorization boundary → create account/contact/lead → trigger demo website events → show score evidence and duplicate prevention → select campaign audience → receive persisted alert and complete task → show scoped analytics → demonstrate invalid request/permission denial → explain tests, tradeoffs and remaining limitations. Clearly state rule-based intent is not a trained ML model. Prepare screenshots, Postman collection, demo video, README, architecture and approved requirements traceability.

### 7.10 Approval register

| Decision | Proposed default requiring confirmation | Blocks |
|---|---|---|
| D01 Identity | Admin provisioning or safe pending registration; role/team rules | MP-04 |
| D02 Session | Same-origin secure cookie JWT with CSRF defense or approved separate-origin strategy | MP-04 |
| D03 Record lifecycle | Archive linked records; stage reopening and contact requirements | MP-05/06 |
| D04 Visitor attribution/repeat | Controlled synthetic identities; one approved repeat bonus per qualifying session | MP-07 |
| D05 Score consistency | Transaction-capable MongoDB or tested reconciliation | MP-07 |
| D06 Campaign attribution | Explicit link and audience snapshot, approved target metric | MP-08 |
| D07 Task reminders | Approved lead time, recipients and deduplication period | MP-09 |
| D08 Metrics | Cohort, currency, timezone, conversion and pipeline definitions | MP-10 |
| D09 UX/platform | Approve original wireframes, dependencies, hosting, test tools | MP-02/03/11 |
| D10 AI | Provider, privacy, cost and feature scope | MP-12 |

The plan is ready for review, not authorization to begin coding. No source code, dependencies, tests, deployment or functionality are claimed complete by this documentation update.
