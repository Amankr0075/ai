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
