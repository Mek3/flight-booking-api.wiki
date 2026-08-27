<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Roadmap</h1>
<p>Reflects current intent and may be reprioritized as the project evolves.</p>

Sprint | Focus | Status
-- | -- | --
5 | Foundations — static real-world topology (airport, route, aircraft_model, aircraft, user) and the underlying Flyway migration / JPA relationship groundwork. | ✅ Merged
6 | Calendars & Physical Inventory — the idempotent flight-instance generator and the bulk seat materialization engine (see Technical Decisions). | ✅ Merged — 10/10 issues closed
7 | Routing & Booking Engine — multi-segment itineraries (itinerary, flight_segment, booking, ticket), temporal coherence validation across layovers, transactional optimistic/pessimistic seat locking (a failed second-segment lock rolls back the first), and a TTL-based reservation cart. | 🔜 In progress
8 | Financial Domain — dynamic pricing (base fare + seat extras + baggage), Idempotency-Key-protected payment endpoints, and an append-only invoice model with asynchronous refund processing. | 🔜 Planned
9 | Bulk Data Ingestion — Spring Batch job to chunk-process large route/schedule CSV imports without locking up the system, with a dead-letter table for corrupt rows. | 🔜 Planned
11 | Event-Driven Architecture — publishing a BookingConfirmedEvent on booking confirmation, consumed asynchronously by workers for ticket PDF generation and email dispatch. | 🔜 Planned
12 | Observability — Actuator + Micrometer metrics, Prometheus/Grafana dashboards for the background jobs. CI/CD quality gate is already in place. | 🔜 Planned
13 | AI Assistant — natural-language querying via Spring AI function calling, grounded entirely in real transactional data (no hallucinated availability). | 🔜 Planned
14 | Identity Hardening — password-reset flow with prior-hash validation and a revoked-JWT blacklist. Core RBAC is already in place. | 🔜 Planned


<h2>Already Shipped, Cross-Cutting</h2>
<p>Some capabilities aren't tied to a single sprint and are already in place across the codebase:</p>
<ul>
<li>JWT authentication + RBAC (<code>ROLE_USER</code> / <code>ROLE_ADMIN</code>) with method-level security.</li>
<li>IDOR protection — identity is read from the Security Context, never trusted from client payloads.</li>
<li>Global exception handling via <code>@RestControllerAdvice</code>, standardized on an <code>ErrorCode</code> enum.</li>
<li>Spring Data JPA Specifications for dynamic, paginated flight search.</li>
<li>Redis caching with event-driven invalidation.</li>
<li>Full Testcontainers-backed test suite (Docker MySQL, singleton container pattern) wired into GitHub Actions CI on every PR.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Roadmap

Reflects current intent and may be reprioritized as the project evolves.

| Sprint | Focus | Status |
|---|---|---|
| 5 | **Foundations** — static real-world topology (`airport`, `route`, `aircraft_model`, `aircraft`, `user`) and the underlying Flyway migration / JPA relationship groundwork. | ✅ Merged |
| 6 | **Calendars & Physical Inventory** — the idempotent flight-instance generator and the bulk seat materialization engine (see [[Technical Decisions](https://claude.ai/chat/Technical-Decisions)](Technical-Decisions)). | ✅ Merged — 10/10 issues closed |
| 7 | **Routing & Booking Engine** — multi-segment itineraries (`itinerary`, `flight_segment`, `booking`, `ticket`), temporal coherence validation across layovers, transactional optimistic/pessimistic seat locking (a failed second-segment lock rolls back the first), and a TTL-based reservation cart. | 🔜 In progress |
| 8 | **Financial Domain** — dynamic pricing (base fare + seat extras + baggage), `Idempotency-Key`-protected payment endpoints, and an append-only `invoice` model with asynchronous refund processing. | 🔜 Planned |
| 9 | **Bulk Data Ingestion** — Spring Batch job to chunk-process large route/schedule CSV imports without locking up the system, with a dead-letter table for corrupt rows. | 🔜 Planned |
| 11 | **Event-Driven Architecture** — publishing a `BookingConfirmedEvent` on booking confirmation, consumed asynchronously by workers for ticket PDF generation and email dispatch. | 🔜 Planned |
| 12 | **Observability** — Actuator + Micrometer metrics, Prometheus/Grafana dashboards for the background jobs. CI/CD quality gate is already in place. | 🔜 Planned |
| 13 | **AI Assistant** — natural-language querying via Spring AI function calling, grounded entirely in real transactional data (no hallucinated availability). | 🔜 Planned |
| 14 | **Identity Hardening** — password-reset flow with prior-hash validation and a revoked-JWT blacklist. Core RBAC is already in place. | 🔜 Planned |

## Already Shipped, Cross-Cutting

Some capabilities aren't tied to a single sprint and are already in place across the codebase:

* JWT authentication + RBAC (`ROLE_USER` / `ROLE_ADMIN`) with method-level security.
* IDOR protection — identity is read from the Security Context, never trusted from client payloads.
* Global exception handling via `@RestControllerAdvice`, standardized on an `ErrorCode` enum.
* Spring Data JPA Specifications for dynamic, paginated flight search.
* Redis caching with event-driven invalidation.
* Full Testcontainers-backed test suite (Docker MySQL, singleton container pattern) wired into GitHub Actions CI on every PR.