# MarketPulse — Complete Implementation Plan & System Architecture

> MarketPulse is a B2B Sales & Marketing Intelligence Platform inspired by account-based marketing and buyer-intent platforms. It is a separate project from ConnectKaro; these files are stored in this repository at the owner's request.
>
> **Product promise: Build. Analyze. Prioritize. Convert.**

## 1. Executive summary

MarketPulse helps B2B sales and marketing teams identify organizations showing interest in a product, understand the digital activities behind that interest, prioritize accounts using a transparent buying-intent score, coordinate outreach, and measure campaign engagement.

The first implementation uses the MERN stack and a **modular monolith**. One deployable backend contains clearly separated business modules. This keeps development and operations manageable while preserving boundaries that could later support service extraction if real scale or ownership needs justify it.

A demonstration ERP website for jewellery businesses generates first-party activity. MarketPulse ingests these events, associates them with a known demo account/contact only when a reliable association exists, updates account timelines and intent scores, and surfaces qualified accounts to sales users.

## 2. Goals and non-goals

### Goals
- Role-aware workspaces for Admin, Sales Manager, Sales Representative, and Marketing Manager.
- Manage companies/accounts, contacts, leads, activities, campaigns, tasks, and notifications.
- Track activity on a demonstration ERP website: home, product, pricing, about, contact, and brochure download.
- Calculate explainable buying-intent scores and classify accounts as Low, Medium, or High.
- Let teams filter, assign, prioritize, and follow up with accounts.
- Provide campaign and account analytics.
- Demonstrate validation, authorization, auditability, testing, observability, and deployment automation.

### Non-goals for the first release
- A global third-party identity graph or anonymous-person deanonymization.
- Real-time bidding, ad serving, or a full marketing automation suite.
- Microservices, Kafka, or Kubernetes before a measured need.
- AI decisions that automatically contact prospects or change customer data without review.
- Guaranteed identification of anonymous website visitors. Anonymous activity remains anonymous until a lawful, reliable association exists.

### MVP success criteria
1. Users can sign in and only perform actions allowed by their role and resource scope.
2. A demo website event is validated, persisted, and visible in the correct account timeline when identity is known.
3. Retrying an event with the same ID does not create duplicate activity or score contributions.
4. Account scores are explainable from underlying activities.
5. Sales representatives can filter accounts and create follow-up tasks.
6. Marketing managers can create campaigns and associate target accounts.
7. Critical flows have automated tests and a documented deployment process.

## 3. Users and permissions

| Role | Responsibilities | Typical permissions |
|---|---|---|
| Admin | Configure workspace and users; oversee data | Manage users, roles, settings, and audit records |
| Sales Manager | Manage sales team and account ownership | View team accounts, assign owners, inspect performance |
| Sales Representative | Work assigned accounts and contacts | View permitted accounts, update lead status, create tasks and notes |
| Marketing Manager | Plan campaigns and analyze engagement | Manage campaigns, target accounts, review engagement metrics |

Enforce RBAC in the API, not only in React. A role grants capabilities; resource-level checks decide whether a user may access a particular account, contact, task, or campaign. Never trust a role, owner ID, or workspace ID supplied by the browser without verifying it against the authenticated principal.

Even for a single-organization demo, include workspaceId in tenant-owned records to establish a consistent isolation boundary.

## 4. Technology stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React, Vite, Tailwind CSS | Responsive workspace and demo-site UI |
| Routing/data | React Router, TanStack Query or a consistent fetch layer | Navigation, caching, request state |
| Backend | Node.js, Express | REST API and business modules |
| Database | MongoDB, Mongoose | Domain records, activity history, indexes |
| Authentication | JWT access tokens, bcrypt | Authentication and password hashing |
| Validation | Zod, Joi, or express-validator | Request and event validation |
| Real-time | Socket.IO | Live notification delivery |
| File storage | S3-compatible object storage (optional) | Campaign assets |
| Testing | Vitest/Jest, Supertest, Playwright | Unit, API integration, end-to-end tests |
| Delivery | GitHub Actions, Docker | CI checks and repeatable deployment |
| Observability | Structured logs, health checks, error monitoring | Debugging and operational visibility |

Choose one library per responsibility unless a clear need requires otherwise.

## 5. High-level architecture

```mermaid
flowchart LR
  D[Demonstration ERP Website] -->|Tracking events| API[Express REST API]
  U[React MarketPulse Workspace] -->|HTTPS REST| API
  API --> AUTH[Authentication and RBAC]
  API --> MOD[Domain Modules]
  MOD --> DB[(MongoDB)]
  MOD --> EVT[Internal Event Dispatcher]
  EVT --> SCORE[Buying-Intent Scoring]
  EVT --> NOTIF[Notification Service]
  SCORE --> DB
  NOTIF --> DB
  NOTIF --> RT[Socket.IO]
  RT --> U
```

### Architectural style: modular monolith
- One Node/Express application and one primary MongoDB deployment.
- Modules own routes, validation, services, and persistence logic.
- Modules communicate through explicit service interfaces or domain events.
- Retryable or long-running work can move to a background worker/queue when justified.
- Socket.IO is a delivery channel; MongoDB remains the durable source of notification records.

This is simpler to build and operate than microservices while retaining logical boundaries.

## 6. Suggested repository structure

```text
marketpulse/
├── client/
│   └── src/
│       ├── app/                 # router, providers, app shell
│       ├── components/          # shared UI components
│       ├── features/
│       │   ├── auth/
│       │   ├── dashboard/
│       │   ├── accounts/
│       │   ├── contacts/
│       │   ├── activities/
│       │   ├── campaigns/
│       │   ├── tasks/
│       │   └── notifications/
│       ├── layouts/
│       ├── hooks/
│       └── services/            # API client
├── server/
│   └── src/
│       ├── config/
│       ├── middleware/
│       ├── modules/
│       │   ├── auth/
│       │   ├── users/
│       │   ├── workspaces/
│       │   ├── accounts/
│       │   ├── contacts/
│       │   ├── activities/
│       │   ├── intent/
│       │   ├── campaigns/
│       │   ├── tasks/
│       │   ├── notifications/
│       │   └── analytics/
│       ├── events/
│       ├── sockets/
│       ├── jobs/
│       ├── utils/
│       └── app.js
├── demo-erp/
├── docs/
├── tests/
├── docker-compose.yml
└── README.md
```

A backend module should normally contain routes, controller, service, model, and validation. Controllers translate HTTP requests into service calls; business rules belong in services.

## 7. Core data model

Use Mongoose schemas with timestamps, explicit validation, and workspace scoping.

| Collection | Important fields | Purpose |
|---|---|---|
| Users | workspaceId, name, email, passwordHash, role, isActive | Application users |
| Workspaces | name, plan, settings | Tenant boundary and configuration |
| Companies / Accounts | workspaceId, name, domain, industry, size, location, ownerId, intentScore, intentLevel, lastActivityAt | Target organizations |
| Contacts | workspaceId, accountId, name, email, jobTitle, source | People associated with accounts |
| Leads | workspaceId, accountId, contactId, status, source, ownerId | Sales qualification workflow |
| Activities | workspaceId, accountId, contactId, eventId, type, page, occurredAt, metadata | Engagement history |
| Campaigns | workspaceId, name, channel, status, startAt, endAt, createdBy | Marketing initiatives |
| CampaignAccounts | workspaceId, campaignId, accountId, status, engagementSummary | Campaign/account relationship |
| Tasks | workspaceId, accountId, contactId, assignedTo, dueAt, status, priority | Follow-up work |
| Notifications | workspaceId, userId, type, title, body, readAt, relatedResource | Durable alerts |
| AuditLogs | workspaceId, actorId, action, resourceType, resourceId, changes | Sensitive action history |

### Relationships and data rules
- One workspace has many users, accounts, campaigns, and tasks.
- One account can have many contacts, leads, and activities.
- Campaign-to-account is many-to-many through CampaignAccounts.
- An activity preserves its original event timestamp and source.
- Store password hashes only; never plaintext passwords.
- Prefer soft deletion for business records that must remain in audit history.
- Define retention and deletion rules before production.

### Important indexes
- Users: unique workspaceId + email.
- Accounts: workspaceId + ownerId + intentScore; workspaceId + domain where domain semantics allow uniqueness.
- Contacts: workspaceId + accountId; carefully managed email uniqueness.
- Activities: unique workspaceId + eventId for idempotency; workspaceId + accountId + occurredAt descending.
- Tasks: workspaceId + assignedTo + status + dueAt.
- CampaignAccounts: unique workspaceId + campaignId + accountId.
- Notifications: workspaceId + userId + readAt + createdAt descending.

Confirm indexes against real query patterns using explain plans. Indexes improve reads but add write and storage cost.

## 8. Main application modules

### 8.1 Authentication and user management
- Register or invite users according to workspace policy.
- Login validates credentials and issues a short-lived access token.
- Hash passwords with bcrypt using a suitable work factor.
- Middleware verifies token signature, expiry, and active user status.
- Implement logout/session invalidation appropriate to the token design.
- Password reset uses single-use, expiring tokens delivered through a verified channel.
- Rate-limit login and reset endpoints.

### 8.2 Accounts and contacts
- Create, edit, search, filter, and view company accounts.
- Normalize domains and avoid accidental duplicate companies.
- Associate contacts with accounts.
- Assign account ownership and support manager-level team views.
- Maintain an account activity timeline.

### 8.3 Demonstration ERP website and visitor tracking
Build a small demonstration ERP website aimed at jewellery businesses. Suggested pages:
- Home
- Product / ERP features
- Pricing
- About
- Contact
- Brochure download

A tracking event can include:
- eventId: unique client-generated ID
- eventType: page_view, brochure_download, form_submit, etc.
- occurredAt
- anonymousVisitorId: pseudonymous first-party identifier
- sessionId
- pagePath and safe metadata
- optional known contact/account reference only when legitimately established

Do not collect passwords, payment details, form contents, or unnecessary personal data in tracking metadata. Display a consent/privacy notice where required. Anonymous visitor activity must not be presented as a known person or company without a reliable basis.

### 8.4 Activity ingestion flow
1. Receive event at POST /api/v1/tracking/events.
2. Validate schema, allowed event types, timestamp, and payload size.
3. Authenticate the tracking source with a scoped public-site key or signed token; do not expose privileged API secrets in browser code.
4. Deduplicate by eventId and workspace.
5. Persist the activity.
6. Resolve a known account/contact only through approved matching rules.
7. Emit an internal ActivityRecorded event after persistence.
8. Update intent score and notify relevant users if a threshold or rule is met.

For production-grade delivery, use an outbox pattern so a database write and the intention to publish an event cannot silently diverge.

### 8.5 Buying-intent scoring engine

Initial transparent demonstration weights:

| Activity | Points |
|---|---:|
| Home page visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeat visit | +10 |

Normalize/cap the account score to 0–100:
- Low: 0–39
- Medium: 40–69
- High: 70–100

Example: product (+10) + pricing (+20) + brochure (+15) + repeat visit (+10) = 55, classified as Medium.

Implementation considerations:
- Keep scoring weights in versioned configuration.
- Record score contributions so sales users can understand score changes.
- Make processing idempotent; a retried event must not add points twice.
- Define repeated page view rules, time windows, score decay, and negative signals.
- Recompute scores from activity history when rules change.
- Treat these weights as a demo heuristic, not a validated purchase probability.

### 8.6 Campaign management
- Create and edit campaigns with channel, status, dates, and owner.
- Select target accounts using industry, intent level, and owner filters.
- Track campaign-account membership and engagement.
- Measure reach and activity using clear definitions.
- Do not claim revenue attribution unless a defensible attribution model and source data exist.

### 8.7 Tasks and notifications
- Create follow-up tasks against an account/contact.
- Assign tasks, due dates, priorities, and statuses.
- Persist notifications before Socket.IO delivery.
- On reconnect, clients fetch unread notifications from the API.
- Authorize socket rooms by verified user/workspace identity; never trust arbitrary room names from clients.

### 8.8 Analytics
Initial dashboards should answer operational questions:
- How many accounts are in each intent level?
- Which accounts have the highest recent intent?
- How many new activities occurred in a selected period?
- Which campaigns have the most engaged target accounts?
- Which tasks are overdue or due soon?
- How are accounts distributed by owner, industry, or status?

Use MongoDB aggregation pipelines with workspace filters at the beginning of every pipeline. Define metric semantics and date boundaries explicitly. Prefer useful lists, filters, and timelines over decorative charts.

## 9. REST API design

Use a versioned prefix: /api/v1. Return consistent response envelopes and meaningful HTTP status codes.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /auth/register | Register permitted user |
| POST | /auth/login | Authenticate |
| POST | /auth/forgot-password | Start password reset |
| POST | /auth/reset-password | Complete reset |
| GET | /users/me | Current user profile |
| GET/POST | /accounts | List/create accounts |
| GET/PATCH/DELETE | /accounts/:id | Read/update/archive account |
| GET | /accounts/:id/activities | Account timeline |
| GET/POST | /contacts | List/create contacts |
| POST | /tracking/events | Ingest demo-site activity |
| GET | /activities | Search activity records |
| GET/POST | /campaigns | List/create campaigns |
| GET/PATCH | /campaigns/:id | Read/update campaign |
| POST/DELETE | /campaigns/:id/accounts | Add/remove target accounts |
| GET/POST | /tasks | List/create tasks |
| PATCH | /tasks/:id | Update task |
| GET | /notifications | Fetch notifications |
| PATCH | /notifications/:id/read | Mark notification read |
| GET | /analytics/overview | Workspace analytics |

API conventions:
- Validate query parameters, request bodies, IDs, and pagination.
- Use cursor pagination for large activity feeds; offset pagination is acceptable for small admin lists.
- Return 401 for unauthenticated requests, 403 for forbidden actions, 404 for missing/inaccessible resources, 409 for conflicts, and 422 for semantically invalid input where appropriate.
- Do not expose database stack traces or sensitive fields.
- Use request IDs and structured error objects.

## 10. Frontend application structure and UX

### Main navigation
Overview; Accounts; Contacts / Leads; Activities; Campaigns; Tasks; Notifications; Team / Settings (role-dependent).

### Key screens
1. Login and password reset.
2. Overview with actionable account and task summaries.
3. Account list with search, filters, sorting, and intent indicators.
4. Account detail with company information, score explanation, contacts, and activity timeline.
5. Contact and lead detail.
6. Campaign list, editor, and campaign-account view.
7. Task list and task detail.
8. Notification center.
9. Admin/team settings.
10. Demo ERP site pages that emit tracking events.

Frontend requirements:
- Responsive layouts and accessible keyboard interactions.
- Loading, empty, error, and success states for every data-driven screen.
- Server-side authorization remains authoritative even when navigation is hidden.
- Keep API calls in a shared client/service layer.
- Use consistent query invalidation after mutations.

## 11. Security, privacy, and governance

- Enforce HTTPS in deployed environments.
- Hash passwords; never log credentials, tokens, or sensitive form values.
- Keep signing keys and database credentials in environment/secret management, never in source control.
- Apply RBAC and workspace/resource-level authorization to every protected endpoint.
- Validate and sanitize input; use safe query construction and output encoding.
- Configure CORS narrowly, secure cookies where used, security headers, and request-size limits.
- Rate-limit authentication, tracking ingestion, and expensive endpoints.
- Protect against NoSQL injection and mass assignment by allow-listing fields.
- Keep audit logs for role changes, account ownership changes, campaign changes, and administrative actions.
- Define data retention, deletion, consent, and privacy-request workflows before collecting real visitor data.
- Minimize visitor identifiers and avoid fingerprinting or unsupported identity inference.

## 12. Reliability, performance, and scaling

### MVP
- Single modular API deployment, MongoDB, and Socket.IO.
- Indexes based on measured query patterns.
- Pagination and bounded payloads.
- Background jobs for work that should not block API responses.
- Health/readiness endpoints and structured logs.

### As usage grows
- Add Redis for shared rate limits, caching, and Socket.IO adapter when multiple API instances are deployed.
- Add a durable queue for high-volume event processing and retry/dead-letter handling.
- Add a read model or analytics store only when MongoDB aggregation is demonstrably insufficient.
- Partition or archive high-volume activity history based on measured retention/query needs.
- Extract a module only when independent scaling, ownership, deployment, or reliability requirements justify it.

Do not introduce Kafka, Kubernetes, or microservices solely to make the architecture look advanced.

## 13. Testing strategy

| Test level | What to verify |
|---|---|
| Unit | Scoring weights, score caps, classification, validation, permission policies |
| Integration | Auth, account CRUD, event ingestion, deduplication, campaign and task APIs |
| Database | Workspace scoping, unique indexes, aggregation correctness |
| Socket | Authorized room membership and notification delivery |
| End-to-end | Login → account view → activity received → score updated → task created |
| Security | Role bypass, cross-workspace access, injection, rate limits, sensitive-field exposure |
| Resilience | Duplicate event, retry, socket disconnect/reconnect, partial failure |

Acceptance scenarios:
- A Sales Representative cannot read another workspace's account by guessing its ID.
- Replaying the same event ID does not change the score twice.
- A socket reconnect can recover persisted unread notifications.
- An account score can be explained and recomputed from source activities.
- Analytics never include another workspace's records.

## 14. Deployment and DevOps

Suggested deployment:
- React frontend on static hosting or a CDN.
- Express API as a container or managed Node service.
- Managed MongoDB with backups and restricted network access.
- Optional object storage for assets.
- CI: install → lint → type/check → unit/integration tests → build → deploy.
- Separate development, staging, and production environment variables.
- Health checks, logs, error monitoring, and backup-restore verification.

Example environment variables (placeholders only):

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=<managed-or-local-mongodb-uri>
JWT_ACCESS_SECRET=<strong-random-secret>
JWT_ACCESS_TTL=15m
CLIENT_ORIGIN=http://localhost:5173
TRACKING_INGEST_KEY=<scoped-tracking-key>
```

Never commit real secrets. Provide an env example file with placeholders and document how secrets are configured in the hosting platform.

## 15. Phased implementation roadmap

| Phase | Work | Deliverable |
|---|---|---|
| 0. Foundation | Repo setup, linting, env config, database connection, CI | Running skeleton |
| 1. Identity | Workspace, user, login, JWT, RBAC | Secure sign-in and role-aware shell |
| 2. CRM core | Accounts, contacts, leads, ownership | Searchable CRM records |
| 3. Tracking | Demo ERP pages, event contract, ingestion, dedupe | Persisted activity timeline |
| 4. Intent | Scoring service, score explanation, classification | Prioritized accounts |
| 5. Execution | Tasks, campaigns, campaign-account membership | Sales/marketing workflows |
| 6. Realtime | Durable notifications, Socket.IO | Live alerts and reconnect recovery |
| 7. Analytics | Aggregations and operational views | Decision-support overview |
| 8. Hardening | Security, tests, accessibility, observability | Release candidate |
| 9. Deployment | Staging, production config, backups, documentation | Deployed demo |

### Suggested build order
1. Sign in and load the protected application shell.
2. Create and list accounts.
3. View account details and contacts.
4. Send a demo-site event and display it in the timeline.
5. Calculate and explain the score.
6. Create a follow-up task.
7. Add campaigns and target accounts.
8. Add notification delivery and analytics.
9. Test, polish, document, and deploy.

## 16. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Incorrect account identity resolution | Keep anonymous events anonymous; use explicit, auditable matching |
| Duplicate event delivery | Unique event IDs and idempotent processing |
| Score inflation from repeated visits | Frequency caps, time windows, decay, explainable rules |
| Cross-workspace data leakage | Workspace scoping in services, queries, sockets, and tests |
| Real-time notification loss | Persist first; recover unread notifications through API |
| Slow activity feeds | Compound indexes, pagination, retention policy |
| Over-engineering | Modular monolith first; scale only from measured bottlenecks |
| Misleading analytics | Document metric definitions and data limitations |

## 17. Definition of done

A feature is complete when:
- The user story and permissions are documented.
- API input/output validation is implemented.
- Workspace and resource authorization are tested.
- Loading, empty, error, and success UI states exist.
- Unit and integration tests cover business rules and failure paths.
- Logs do not expose secrets or personal data unnecessarily.
- Documentation and environment examples are updated.
- The feature works in staging.

## 18. Final recommended architecture

For the first complete MarketPulse release, use a React frontend, Node/Express modular-monolith backend, MongoDB/Mongoose, JWT authentication with RBAC, an internal event dispatcher, a transparent buying-intent scoring service, and Socket.IO backed by persisted notifications. Use a demonstration ERP website to produce first-party activity, and make every score and metric traceable to its source data.

This architecture is sufficiently realistic to demonstrate system design and full-stack engineering while remaining practical for an individual developer or small team.
