# MarketPulse — 75 Advanced Architecture Questions & Answers

> Advanced system-design preparation for the MarketPulse B2B Sales & Marketing Intelligence Platform. The platform uses a MERN modular monolith as its starting point. This document is stored in the ConnectKaro repository at the owner's explicit request; it describes MarketPulse, not ConnectKaro.

## Part 1 — Advanced System Architecture (1–8)

### Q1. Why choose a modular monolith instead of microservices for MarketPulse?
**Answer:** A modular monolith provides clear domain boundaries while keeping deployment, debugging, local development, and transactions relatively simple. MarketPulse's initial modules share one team, one primary database, and closely related workflows, so distributed service discovery, network failure handling, and independent deployments would add cost without a demonstrated benefit. Keep module interfaces explicit so a module can be extracted later if independent scaling or ownership becomes necessary.

### Q2. How would you define module boundaries?
**Answer:** Organize around business capabilities: identity/users, accounts, contacts/leads, activities, intent scoring, campaigns, tasks, notifications, and analytics. Each module owns its routes, validation, service rules, and persistence access. Other modules should use documented service methods or domain events rather than importing internal model logic.

### Q3. How would you prevent a modular monolith from becoming a tightly coupled monolith?
**Answer:** Establish ownership rules for collections and prohibit arbitrary cross-module writes. Expose narrow interfaces, use dependency direction rules, and test module contracts. Review imports and database access during code review; a module should not bypass another module's service to mutate its records.

### Q4. How should MarketPulse support multiple customer workspaces?
**Answer:** Include workspaceId on every tenant-owned record and derive it from the authenticated user/session, not from an untrusted request body. Every query, aggregation, update, background job, and socket-room authorization must enforce that scope. Add tests that deliberately attempt cross-workspace reads and writes using guessed identifiers.

### Q5. What is the difference between tenant isolation and role authorization?
**Answer:** Tenant isolation determines which organization's data is in scope; RBAC determines what an authenticated user may do within that scope. Both checks are necessary. A Sales Representative may have permission to read accounts generally but still must not read an account belonging to another workspace or outside their assigned visibility policy.

### Q6. How would you design for future service extraction?
**Answer:** Keep module contracts independent of Express request objects and avoid shared mutable state. Publish domain events with stable identifiers and versioned payloads. If a module later needs independent deployment, its service boundary, data ownership, and event contract are already visible.

### Q7. How would you decide whether a module should become a microservice?
**Answer:** Look for a measured reason: a distinct scaling profile, different availability requirement, independent team ownership, release bottleneck, or isolation requirement. Estimate the cost of network calls, eventual consistency, observability, deployment, and on-call operations. Extract only when the benefit exceeds those costs.

### Q8. What architecture principles should guide the MVP?
**Answer:** Prefer the simplest design that meets explicit requirements, keep security boundaries server-side, make event processing idempotent, preserve an auditable activity history, and instrument critical flows. Avoid adopting distributed infrastructure merely for appearance; reliability and clear business behavior are more valuable than unnecessary technology.

## Part 2 — Advanced Backend and API Architecture (9–16)

### Q9. How should the backend separate controllers and services?
**Answer:** Controllers should parse the HTTP request, invoke a service, and map the result to an HTTP response. Services should implement business rules and coordinate repositories or other modules. This keeps rules testable without Express and prevents controllers from becoming a second business-logic layer.

### Q10. How would you design consistent API errors?
**Answer:** Use a centralized error type with a stable machine-readable code, safe message, HTTP status, and optional field details. A final Express error middleware should log the internal error with a request ID but return no stack trace or secret-bearing details to clients. Keep validation, authorization, conflict, and unexpected errors distinguishable.

### Q11. How should pagination work for a large activity timeline?
**Answer:** Prefer cursor pagination using a stable sort such as occurredAt plus _id rather than large offsets. The cursor should encode the last seen sort values and be validated by the server. This avoids increasingly expensive skips and reduces duplicates or omissions when new activities arrive during browsing.

### Q12. How should API filtering be secured?
**Answer:** Parse filters against an allow-list of supported fields and operators. Never pass arbitrary client-supplied MongoDB query objects directly to Mongoose. Validate types, constrain date ranges and page sizes, and apply workspace scope independently of user filters.

### Q13. How should API versioning be introduced?
**Answer:** Start with /api/v1 and maintain a documented contract. Prefer additive changes where possible; for breaking changes, introduce a new version or a planned compatibility period. Track usage of old endpoints before removing them.

### Q14. How should an API handle duplicate create requests?
**Answer:** For operations that may be retried, accept an idempotency key or a domain-level unique identifier. Store the result or processing state associated with that key and return the prior outcome for a duplicate. Enforce uniqueness in the database as the final concurrency guard.

### Q15. What is the purpose of request correlation IDs?
**Answer:** A correlation ID ties together the API request, logs, internal events, and background-job execution. Generate one at the edge if the caller has not supplied a valid one, propagate it through async work, and include it in error responses. This makes multi-step failures traceable without exposing sensitive payloads.

### Q16. How would you protect expensive analytics endpoints?
**Answer:** Enforce workspace scope, restrict date ranges, paginate detailed results, and apply per-user or per-workspace rate limits. Cache only when freshness requirements are understood, and invalidate or expire results predictably. For costly aggregations, consider background generation and a precomputed read model after measuring load.

## Part 3 — Advanced MongoDB and Database Design (17–24)

### Q17. How should you choose between embedding and referencing?
**Answer:** Embed small, bounded data that is read and updated with its parent, such as a limited settings object. Reference entities with independent lifecycles or unbounded growth, such as contacts, activities, campaigns, and tasks. Avoid embedding an unlimited activity array inside an account because it grows indefinitely and makes updates contentious.

### Q18. Which indexes are most important for MarketPulse?
**Answer:** Start from real query patterns: unique workspace/email for users, workspace plus owner and intent score for account lists, workspace/account/occurredAt for timelines, unique workspace/eventId for event deduplication, and workspace/assignee/status/dueAt for tasks. Use explain plans and production query statistics to validate each index. Indexes consume storage and increase write cost, so do not add them speculatively.

### Q19. How can unique constraints behave in a multi-tenant model?
**Answer:** Include the tenant key in the compound unique index when uniqueness is tenant-scoped, such as workspaceId plus email. Normalize values before indexing, and define how null or missing values behave. If a domain can be shared by multiple customer workspaces, do not impose global uniqueness without a product rule that requires it.

### Q20. How should activity records be modeled?
**Answer:** Treat activities as append-oriented historical facts with event ID, workspace, event type, occurrence time, source, and relevant account/contact references. Avoid mutating the original event to reflect later scoring decisions; store derived score contributions separately or in a versioned projection. This preserves the evidence needed to explain and recompute intent.

### Q21. How should account intent scores be stored?
**Answer:** Store the current score and classification on the account for fast list views, but preserve the contributing events or a score-history record for explanation and recomputation. Include the scoring-rule version and calculation time. The stored score is a projection, not the only source of truth.

### Q22. How can MongoDB transactions be used appropriately?
**Answer:** Use a transaction when multiple writes must succeed or fail together and the deployment supports transactions, such as creating related records that must remain consistent. Do not wrap every read/write in a transaction because it adds overhead. For event publication reliability, consider a transactional outbox rather than assuming a database commit and external publish are atomic.

### Q23. How would you build efficient analytics aggregations?
**Answer:** Match the leading pipeline stages to indexed filters, especially workspaceId and date range. Project only required fields, group at the correct grain, and avoid unbounded lookup operations. For frequently requested expensive metrics, measure whether a pre-aggregated collection is justified.

### Q24. What is your strategy for activity retention and archival?
**Answer:** Establish retention based on privacy, product needs, and operational cost. Archive or expire records only after confirming they are not needed for score recomputation, audit, or customer reporting. If using TTL indexes, remember that deletion is asynchronous and TTL should not replace an explicit retention policy.

## Part 4 — Advanced Event-Driven Architecture (25–32)

### Q25. Why use domain events in MarketPulse?
**Answer:** Events such as ActivityRecorded, IntentScoreChanged, and TaskAssigned let modules react without tightly calling each other's internals. They make workflows easier to extend and provide a clear record of business transitions. Events should represent facts that have occurred, not commands disguised as facts.

### Q26. How should event processing be idempotent?
**Answer:** Assign every incoming tracking event a stable ID and enforce a unique workspaceId plus eventId constraint. A consumer should record which event it processed or make its write naturally idempotent. A retry should return the existing result rather than adding score points again.

### Q27. What is the transactional outbox pattern?
**Answer:** Write the business change and an outbox event record in the same database transaction. A worker reads unpublished outbox records, publishes or dispatches them, and marks them complete. This closes the failure gap where the database commit succeeds but an in-memory publish is lost.

### Q28. How should retry policies be designed?
**Answer:** Retry transient failures with bounded exponential backoff and jitter. Do not retry permanent validation or authorization errors indefinitely. Track attempts and last error, alert on repeated failures, and route exhausted messages to a dead-letter store for inspection and safe replay.

### Q29. When is an in-process event dispatcher enough?
**Answer:** It is appropriate when the application has one process or when events are best-effort internal reactions and can be reconstructed. It is not durable across process crashes. For business-critical workflows, persist an outbox or use a durable queue.

### Q30. When would you introduce a message broker?
**Answer:** Add a broker when event volume, consumer independence, buffering, replay, or cross-service delivery requirements exceed what a database-backed worker can handle. Choose the simplest broker that meets throughput and operational needs. Define delivery semantics and idempotency before adopting it.

### Q31. How should event schemas evolve?
**Answer:** Give events a name, version, unique ID, timestamp, and explicit payload schema. Prefer additive optional fields and maintain compatibility for active consumers. For breaking changes, publish a new version and migrate consumers deliberately.

### Q32. How should you handle ordering?
**Answer:** First decide whether strict ordering is actually required. If account-level ordering matters, partition or serialize processing by account key and use event timestamps plus sequence information to detect late arrivals. Do not assume network delivery order equals user action order.

## Part 5 — Advanced Buying-Intent Engine (33–40)

### Q33. How should the intent engine calculate a score?
**Answer:** Map validated activity types to configured point values, apply frequency and time-window rules, sum eligible contributions, and cap or normalize the result to 0–100. Store the rule version and score breakdown. The initial weights are demonstration heuristics, not statistically validated buying probabilities.

### Q34. How do you prevent repeated visits from inflating intent?
**Answer:** Define whether a repeat visit means a new session, a return after a minimum interval, or a distinct event category. Apply frequency caps per activity type and time window, and ignore duplicate event IDs. Make the policy explicit so sales users can understand the score.

### Q35. What is score decay?
**Answer:** Score decay reduces the influence of older activity so recent interest matters more. It can be implemented by time buckets or a decay function, but the product should explain the behavior and choose parameters using observed usage. Do not add decay until the base score is reliable and tested.

### Q36. How should the score be normalized?
**Answer:** A simple MVP can sum configured contributions and cap the result at 100. More advanced normalization can account for activity volume, time, and account characteristics, but should be validated against outcomes. Avoid presenting a normalized score as a purchase probability unless calibrated against labeled conversion data.

### Q37. How should score recalculation work after a rule change?
**Answer:** Version the scoring configuration and retain raw activity history. Run a controlled backfill that computes the new score projection, compare results, then switch the active version. Make the job resumable and observable so partial recalculations do not leave inconsistent scores.

### Q38. How can sales users trust the score?
**Answer:** Show the level, total, recent activity, and a concise contribution breakdown such as pricing-page visits or brochure downloads. Explain the time window and scoring-rule version. Provide a way to inspect the underlying activity timeline rather than exposing an unexplained number.

### Q39. How should anonymous visitor activity be treated?
**Answer:** Keep it associated with a pseudonymous visitor/session until a legitimate identity link exists. Do not infer a person or company from weak signals or device fingerprinting. If an account association is later established through an approved method, record the basis and time of association.

### Q40. How should the scoring engine be evaluated?
**Answer:** Begin with unit tests for weights, caps, repeat rules, and boundaries. Once real labeled outcomes exist, measure whether higher scores correlate with qualified opportunities or conversions, and evaluate precision/recall or ranking quality. Monitor drift and avoid claiming predictive accuracy without evidence.

## Part 6 — Advanced Campaign and CRM Architecture (41–47)

### Q41. Why model CampaignAccounts separately?
**Answer:** A campaign can target many accounts and an account can participate in many campaigns. The relationship record can hold membership status, enrollment time, and engagement summary without duplicating campaign or account data. A compound unique index prevents duplicate membership.

### Q42. How should campaign attribution be handled?
**Answer:** Start with descriptive engagement metrics and clearly defined attribution windows. Store source and touchpoint evidence so future attribution models can be audited. Do not claim a campaign caused revenue merely because an account interacted with it.

### Q43. How should account ownership changes be audited?
**Answer:** Record the actor, previous owner, new owner, timestamp, and reason in an audit log or ownership history. Authorization should verify that the actor can reassign the account. Ownership changes should also update relevant task or notification workflows according to explicit rules.

### Q44. How should lead stages be modeled?
**Answer:** Define a finite set of allowed statuses and valid transitions, such as New → Contacted → Qualified → Converted or Disqualified. Enforce transitions in the service layer and record who changed the status and why. Avoid allowing arbitrary client-provided strings.

### Q45. How should task assignment notifications work?
**Answer:** Persist the task change and notification intent, then deliver the notification asynchronously. Use an idempotent event or outbox record so retries do not create multiple alerts. The recipient should be authorized to access the related account before seeing its details.

### Q46. How can campaign performance be compared fairly?
**Answer:** Define comparable metrics, date windows, audience sizes, and engagement events. Normalize counts where appropriate and disclose missing data or different campaign objectives. A brochure-download campaign and a contact-form campaign should not be judged solely by raw click counts.

### Q47. How should CRM data quality be maintained?
**Answer:** Normalize domains and email addresses, validate required fields, detect likely duplicates, and provide a review/merge workflow. Preserve audit history when merging records. Avoid automatic destructive merges based on a single weak matching attribute.

## Part 7 — Security and Access Control (48–54)

### Q48. How should JWT-based authentication be secured?
**Answer:** Use strong secrets or asymmetric keys, short access-token lifetimes, strict issuer/audience validation where applicable, and secure transport. Decide how refresh tokens or session revocation will work and store refresh credentials securely if used. Never put secrets or sensitive personal data in token claims.

### Q49. Why is RBAC alone insufficient?
**Answer:** RBAC grants broad capabilities, but resource-level policy decides whether the user may act on a specific account, task, or campaign. Combine role checks with workspace scope, ownership/team rules, and resource state. Test direct API calls, not just hidden UI controls.

### Q50. How do you prevent cross-tenant access?
**Answer:** Derive the workspace from the authenticated principal and apply it to every database operation. Avoid endpoints that accept arbitrary workspace IDs from clients unless an authorized admin workflow explicitly requires it. Add automated negative tests for read, update, delete, aggregation, and socket access.

### Q51. How should password reset work?
**Answer:** Generate a cryptographically random, single-use, expiring token and store only its hash. Send it through a verified channel, rate-limit requests, and invalidate it after successful use. Avoid revealing whether an email address exists in the system.

### Q52. What is the secure approach to tracking credentials?
**Answer:** A browser-visible tracking key cannot be treated as a secret. Scope it to a public website/workspace and restrict it to event ingestion, origins, and allowed event types; add server-side signing or a proxy when stronger authenticity is required. Never reuse an admin or user JWT for tracking.

### Q53. What should audit logs contain?
**Answer:** Record actor, workspace, action, resource type/ID, timestamp, request/correlation ID, and carefully selected before/after changes. Exclude passwords, tokens, payment data, and unnecessary personal information. Restrict access and define retention for audit records.

### Q54. How should visitor privacy be handled?
**Answer:** Collect only necessary first-party events, disclose tracking where required, respect consent and opt-out signals, and define retention/deletion processes. Avoid covert fingerprinting and unsupported identity inference. Privacy requirements vary by jurisdiction and deployment, so obtain appropriate legal review before production tracking.

## Part 8 — Advanced Performance and Scalability (55–60)

### Q55. How would you optimize a slow account list?
**Answer:** Capture the slow query, inspect its execution plan, and confirm the filter/sort pattern. Add or adjust a compound index, return only needed fields, paginate, and avoid per-row follow-up queries. Validate improvement with realistic data volume rather than a tiny local database.

### Q56. When should caching be introduced?
**Answer:** Cache only data that is expensive to compute and has a clear freshness tolerance. Define cache keys with workspace and authorization scope, expiration, and invalidation behavior. Never allow a shared cache key to return one tenant's data to another tenant.

### Q57. What can Redis provide?
**Answer:** Redis can support shared rate limiting, short-lived cache entries, job coordination, and Socket.IO pub/sub across multiple server instances. It should not silently become the only durable store for business notifications or activities. Define what happens when Redis is unavailable.

### Q58. How should Socket.IO scale horizontally?
**Answer:** Use a compatible adapter such as Redis pub/sub so events can reach clients connected to different API instances, and configure transport/session behavior appropriately for the deployment. Authenticate sockets and authorize room membership on the server. Persist notifications separately so pub/sub loss does not erase user-visible history.

### Q59. How should high-volume activities be handled?
**Answer:** Validate and persist ingestion quickly, then process scoring and secondary reactions asynchronously when needed. Use bounded queues, backpressure, batch writes where safe, and monitoring for lag and failure rates. Keep event deduplication at the persistence boundary.

### Q60. When should analytics move to a separate store?
**Answer:** Move only when measured aggregation cost, retention, concurrency, or reporting requirements make the primary operational database unsuitable. A read replica, materialized collection, warehouse, or search engine may be appropriate depending on query shape. Maintain clear freshness and reconciliation guarantees.

## Part 9 — Real-Time Architecture and Reliability (61–67)

### Q61. What is the difference between a notification and a socket event?
**Answer:** A notification is a durable business record describing something a user should know. A socket event is a transient delivery mechanism that tells a connected client about that record. The client should be able to recover by fetching notifications from the API.

### Q62. How should notification delivery failures be handled?
**Answer:** Save the notification first and attempt socket delivery afterward. If delivery fails, leave the notification unread and available through the normal API; reconnecting clients fetch missed records. Track delivery attempts only if operational troubleshooting requires them.

### Q63. How should a client reconnect safely?
**Answer:** Re-authenticate the socket, rejoin only server-authorized rooms, and fetch unread notifications or changes since a known cursor. Do not assume the socket will replay every missed event. Make client updates idempotent by notification ID.

### Q64. How should background jobs be monitored?
**Answer:** Track queue depth, oldest-job age, success/failure count, retry count, and processing duration. Include correlation IDs and safe error details. Alert on sustained lag or dead-letter growth, not just on a single transient failure.

### Q65. How should partial failures be modeled?
**Answer:** Make each step's state explicit and define whether the workflow can be retried, compensated, or marked for manual review. Avoid reporting a whole workflow as successful when only its first step completed. Use idempotency to make safe retries possible.

### Q66. How can the system protect itself during traffic spikes?
**Answer:** Apply rate limits, bounded request sizes, backpressure, queue limits, and graceful degradation for noncritical analytics. Preserve core authentication and data integrity while deferring expensive secondary work. Monitor latency, error rate, saturation, and queue lag.

### Q67. What reliability targets should be defined?
**Answer:** Define service-level indicators such as API availability, p95 latency, event-ingestion success, processing lag, and notification recovery. Choose service-level objectives based on the product's actual needs and deployment budget. Measure them before promising a high availability percentage.

## Part 10 — Deployment, DevOps, and Production System Design (68–75)

### Q68. What should the CI/CD pipeline contain?
**Answer:** Run formatting/lint checks, static checks, unit tests, API integration tests, and production builds on every change. Deploy to staging after required checks, run smoke tests, and promote to production through a controlled process. Keep deployment credentials scoped and never print secrets in logs.

### Q69. How should configuration differ across environments?
**Answer:** Keep environment-specific values outside source control and validate required configuration at startup. Use separate databases, origins, credentials, and tracking keys for development, staging, and production. Maintain an env example file with placeholders, not real secrets.

### Q70. How should database migrations and schema changes be managed?
**Answer:** Treat schema changes as versioned deployment work even when MongoDB is schema-flexible. Use backward-compatible changes where possible: add fields, deploy readers/writers, backfill, then remove obsolete fields in a later release. Make backfills resumable and observable.

### Q71. How should backups and disaster recovery work?
**Answer:** Enable managed database backups or scheduled snapshots, define recovery point and recovery time objectives, and test restores into an isolated environment. A backup that has never been restored is not a verified recovery plan. Document who can initiate recovery and how the application is validated afterward.

### Q72. What observability should be present before production?
**Answer:** Use structured logs with request IDs, error monitoring, health/readiness endpoints, and metrics for API latency, errors, database performance, event lag, and job failures. Avoid logging sensitive payloads. Dashboards and alerts should map to user-impacting symptoms.

### Q73. How should deployment rollback be designed?
**Answer:** Keep releases immutable and maintain a known-good deployment artifact. Prefer backward-compatible database changes so application rollback does not require destructive data reversal. Document the rollback trigger, owner, and verification steps.

### Q74. How should the production architecture change from the MVP?
**Answer:** Retain the modular monolith until evidence calls for more separation. Add managed database backups, a queue/outbox worker, Redis for shared coordination and socket scaling, CDN/static hosting, monitoring, and stricter operational controls as usage grows. Extract services only where independent scale or reliability needs justify it.

### Q75. Describe the complete recommended production architecture for MarketPulse.
**Answer:** A React frontend communicates over HTTPS with a versioned Node/Express API organized as a modular monolith. The API authenticates users, enforces RBAC and workspace/resource authorization, and accesses MongoDB through module-owned services. A demonstration ERP website sends validated, scoped, idempotent activity events; persisted activities trigger internal domain events or an outbox worker that updates the versioned buying-intent score, campaign/account summaries, and durable notifications. Socket.IO delivers live notification hints while the API remains the recovery source. Background workers handle retries and expensive work; Redis is introduced for shared cache/rate-limit/socket coordination when required. GitHub Actions runs tests and builds, deployment uses separate environments and managed secrets, and observability covers API health, database performance, event lag, job failures, and user-impacting errors. This keeps the initial system practical while providing a clear path to scale.

---

# MarketPulse Architecture Study Plan

This plan turns the 100 foundational questions and 75 advanced questions into a staged learning and implementation path. The goal is to understand the design, explain trade-offs, and connect each concept to working MarketPulse features.

## Recommended 4-week plan

| Week | Focus | Study material | Practical output |
|---|---|---|---|
| 1 | Architecture foundations and backend | 100 Questions: 1–30; Advanced: 1–16 | Draw architecture, define modules, implement Express structure and auth flow |
| 2 | MongoDB, APIs, and events | 100 Questions: 31–60; Advanced: 17–32 | Design schemas/indexes, build account APIs, implement tracking ingestion and deduplication |
| 3 | Intent engine and CRM workflows | 100 Questions: 61–80; Advanced: 33–54 | Implement score rules, explain score contributions, add campaigns/tasks and authorization |
| 4 | Scaling, reliability, and deployment | 100 Questions: 81–100; Advanced: 55–75 | Add notification recovery, analytics, tests, CI, deployment and production architecture review |

## Daily study routine (about 2 hours)

1. **20 minutes — Review:** Revisit yesterday's notes and key terms.
2. **35 minutes — Learn:** Study one small topic group and write a short explanation in your own words.
3. **40 minutes — Apply:** Implement or diagram the matching MarketPulse feature.
4. **15 minutes — Interview practice:** Answer 3–5 questions aloud without reading.
5. **10 minutes — Recall:** Write what you remember and list unclear areas.

## Topic-to-project mapping

| Concept | MarketPulse feature to build |
|---|---|
| Modular monolith and boundaries | Backend module structure |
| Authentication and RBAC | Login, protected routes, role and resource checks |
| MongoDB modeling and indexing | Accounts, contacts, activities, tasks |
| REST API design | Account and campaign endpoints |
| Event-driven processing | Tracking event ingestion and ActivityRecorded |
| Idempotency and outbox | Duplicate-safe event processing |
| Scoring and rule versioning | Buying-intent engine and score explanation |
| Real-time delivery | Persisted notifications plus Socket.IO |
| Aggregation and analytics | Intent distribution, activity and campaign metrics |
| Security and privacy | Workspace isolation and safe visitor tracking |
| CI/CD and observability | Automated tests, build, deploy, logs and health checks |

## Weekly checkpoints

### End of Week 1
- Explain why the project starts as a modular monolith.
- Draw the React → Express → MongoDB architecture.
- Explain authentication versus authorization.
- Demonstrate a protected account route.

### End of Week 2
- Explain embedding versus referencing and compound indexes.
- Demonstrate an activity event flowing from the demo ERP site to the API.
- Show that retrying the same event ID does not create a duplicate.

### End of Week 3
- Calculate a sample intent score manually.
- Explain Low, Medium, and High thresholds.
- Demonstrate a score breakdown, campaign membership, and assigned follow-up task.
- Explain workspace isolation and resource-level access.

### End of Week 4
- Explain notification persistence versus socket delivery.
- Identify the first performance bottleneck you would measure.
- Describe a safe deployment, rollback, backup, and restore process.
- Present the full production architecture and defend the trade-offs.

## Self-assessment method

For each question, assign one status:
- **Green:** Can explain clearly, give a MarketPulse example, and discuss a trade-off.
- **Yellow:** Understand the idea but need notes or cannot explain the trade-off.
- **Red:** Cannot yet explain it or apply it.

Revisit Yellow and Red questions at the end of each week. Do not memorize answers word-for-word; practice explaining the reasoning and failure cases.

## Final architecture presentation exercise

Prepare a 10-minute walkthrough:
1. Problem, users, and MVP scope.
2. High-level architecture and module boundaries.
3. Data model and workspace isolation.
4. Tracking-event ingestion and idempotency.
5. Buying-intent calculation and explanation.
6. Campaign/task workflow and notifications.
7. Security, testing, observability, and deployment.
8. Scaling decisions and why microservices are not required initially.

A strong explanation connects each technology choice to a requirement, shows what can fail, and explains how the design recovers.
