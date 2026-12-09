# MarketPulse — 100 Solution Architecture Questions

> Structured architecture review and interview-preparation set for the MarketPulse B2B Sales & Marketing Intelligence Platform. MarketPulse is separate from ConnectKaro; this file is stored in this repository at the owner's request.

## Section 1 — Architecture Fundamentals (1–10)

1. What problem does MarketPulse solve, and who are its primary users?
2. What are the functional requirements of the first MarketPulse release?
3. Which non-functional requirements matter most for this platform?
4. Why is a modular monolith a suitable starting architecture?
5. What is the difference between a monolith, modular monolith, and microservices?
6. Why should the first release avoid premature microservices?
7. What are the main architectural components of MarketPulse?
8. How should the frontend, backend, database, and tracking website communicate?
9. What is a domain boundary, and how should modules respect it?
10. What measurable criteria define a successful MVP?

## Section 2 — High-Level System Architecture (11–20)

11. What responsibilities belong to the React application?
12. What responsibilities belong to the Express API?
13. Why is MongoDB suitable for the initial domain model?
14. What role does the demonstration ERP website play?
15. How does a visitor activity event travel through the system?
16. What is the role of the internal event dispatcher?
17. Why should notifications be persisted before Socket.IO delivery?
18. How should the system separate synchronous and asynchronous work?
19. What happens when the tracking website is temporarily unable to reach the API?
20. How could the architecture evolve as traffic and team size increase?

## Section 3 — Backend Architecture (21–30)

21. How should Express routes, controllers, services, and models be organized?
22. Why should controllers remain thin?
23. Where should buying-intent business rules live?
24. How should modules communicate without creating tight coupling?
25. What responsibilities belong in middleware?
26. How should centralized error handling work?
27. How should request validation be implemented?
28. How should configuration and environment variables be managed?
29. How should background jobs be introduced?
30. How should API versioning be handled?

## Section 4 — Database Architecture and MongoDB (31–40)

31. What are the core collections in MarketPulse?
32. How are accounts and contacts related?
33. Why is CampaignAccounts a separate relationship collection?
34. Which activity fields should be immutable?
35. Which indexes are important for account and activity queries?
36. How should duplicate company domains be handled?
37. When should data be embedded and when should it be referenced?
38. How should workspace isolation be represented in schemas?
39. How can MongoDB aggregation pipelines support analytics?
40. How should activity history, retention, and archival be managed?

## Section 5 — API Architecture (41–50)

41. Why should the API use a versioned prefix such as /api/v1?
42. What endpoints are required for authentication?
43. How should account CRUD endpoints be designed?
44. How should the tracking ingestion endpoint validate events?
45. What response format should successful and failed requests use?
46. When should the API return 401, 403, 404, 409, and 422?
47. How should pagination, filtering, and sorting work?
48. How should an API prevent mass assignment?
49. How should rate limiting be applied?
50. How should API documentation and contract tests be maintained?

## Section 6 — Event-Driven Architecture (51–60)

51. What is a domain event in MarketPulse?
52. What should happen after an ActivityRecorded event is emitted?
53. Why is idempotency essential for tracking ingestion?
54. How can event IDs prevent duplicate activity processing?
55. What is the outbox pattern, and when is it useful?
56. How should failed event processing be retried?
57. What is a dead-letter queue?
58. When is an in-process event dispatcher sufficient?
59. When would a durable message broker become necessary?
60. How should event schemas evolve without breaking consumers?

## Section 7 — Core Business Logic (61–70)

61. What is the purpose of the buying-intent scoring engine?
62. How are the initial activity weights selected?
63. How should scores be normalized to a 0–100 range?
64. What do Low, Medium, and High intent levels mean?
65. How can score contributions be explained to a sales representative?
66. How should repeated page views affect the score?
67. What is score decay, and why might it be useful?
68. How should score recalculation work when weights change?
69. How should account ownership and lead qualification be managed?
70. How can campaign engagement be measured without overstating attribution?

## Section 8 — Security and Authorization (71–80)

71. How should passwords be stored?
72. How does JWT authentication work in this application?
73. What is the difference between authentication and authorization?
74. How should RBAC be enforced on API routes?
75. Why is resource-level authorization also required?
76. How can cross-workspace data leakage be prevented?
77. How should tracking ingestion credentials be scoped?
78. How can NoSQL injection and mass-assignment risks be reduced?
79. What security events should be written to audit logs?
80. What privacy safeguards are required for website visitor tracking?

## Section 9 — Scalability and Performance (81–90)

81. How can indexes improve MarketPulse query performance?
82. What is the trade-off of adding too many indexes?
83. Why should activity feeds use pagination?
84. When should caching be introduced?
85. What could Redis provide in a scaled deployment?
86. How should Socket.IO work across multiple API instances?
87. How can analytics aggregation affect production workloads?
88. When should activity data be archived or partitioned?
89. Which signals indicate that a module should become a separate service?
90. Why should performance optimization be based on measurement?

## Section 10 — Deployment, Reliability, and Real-World Scenarios (91–100)

91. What environments should be maintained for development and release?
92. What stages should a GitHub Actions CI pipeline contain?
93. How should application secrets be managed?
94. What health checks should the API expose?
95. How should logs, metrics, and errors be monitored?
96. How should MongoDB backups and restore tests be handled?
97. What should happen if Socket.IO delivery fails after a notification is saved?
98. How should the system recover from a duplicate tracking-event retry?
99. How should the team respond to a sudden increase in activity ingestion volume?
100. What is the recommended end-to-end production architecture for MarketPulse?

---

## Suggested way to use these questions

- **Pass 1 — Understand:** Answer each question in your own words without looking at notes.
- **Pass 2 — Draw:** Sketch the relevant flow or component boundary for architecture, events, APIs, and data questions.
- **Pass 3 — Defend:** Explain trade-offs, failure modes, and alternatives rather than memorizing definitions.
- **Pass 4 — Apply:** Connect each answer to a MarketPulse feature such as tracking, scoring, campaigns, or notifications.
- **Pass 5 — Review:** Mark answers as confident, partial, or revisit and repeat the weak areas.
