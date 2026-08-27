# Technical Decisions

Short ADR-style write-ups for the decisions that aren't self-explanatory from the code alone.

---

## 1. Idempotent Flight Instance Generation

**Context.** A `@Scheduled` job translates recurring `FlightSchedule` blueprints into concrete `FlightInstance` records for a rolling 30-day window. It must run safely across multiple server nodes, and must never produce duplicate instances — including if the distributed lock itself were to fail.

**Decision.** Two independent layers of protection, not one:
1. **Application-level check** before inserting.
2. **Database-level `UNIQUE` constraint** on a generated `active_flag` column, so even if the application-level check were somehow bypassed (a race, a bug, a retry), the database itself refuses the duplicate.

Distributed execution safety is handled separately by ShedLock (`@SchedulerLock`), so only one node runs the job at a time — but the uniqueness guarantee doesn't *depend* on that lock succeeding.

**Why not just the lock?** A distributed lock protects against concurrent execution, not against logic bugs. Defense in depth here means the correctness property (no duplicate instances) holds even if a different layer fails.

---

## 2. Bulk Seat Materialization

**Context.** For every flight instance, the assigned aircraft layout has to become hundreds of individually addressable seat rows in the database — a genuine bulk-insert problem, not a "few rows via JPA" problem.

**Decision.**
* **Bypass JPA `saveAll()` entirely.** A custom repository (`SeatRepositoryCustom` / `SeatRepositoryImpl`) uses `JdbcTemplate.batchUpdate()` directly, avoiding per-entity overhead for what can be hundreds of inserts per flight.
* **Idempotency lives in the database, not the application** — `INSERT IGNORE` backed by a `(flight_instance_id, seat_row, seat_letter)` unique constraint. Re-running generation for an already-seated flight is a safe no-op, the same defense-in-depth principle as decision #1, applied at the row level instead of the instance level.
* **Decoupled from the flight-generation job's own schedule, on purpose.** Instead of coordinating by date or run order, seat generation asks "which instances have no seats yet" via a `NOT EXISTS`-based query, and processes whatever it finds. This makes it self-healing: a failed or delayed flight-generation run doesn't cascade into a broken seat-generation run.
* **Each instance's batch insert runs in its own `REQUIRES_NEW` transaction**, so one bad flight instance can't roll back or block the others. This requires `generateSeatsForInstance` to live in a *separate Spring bean* from its caller — a same-class self-invocation would silently skip the `@Transactional` annotation, since Spring's proxy-based AOP wouldn't intercept the call.
* **Repository and service responsibilities are kept separate on purpose**: `SeatRepositoryImpl` only knows SQL and batch mechanics; `SeatServiceImpl` only knows how to interpret the result (inserted vs. ignored counts, what to log). Each is independently testable.

**Deferred, tracked as follow-up:** multi-cabin-class layouts (e.g. Business + Economy on the same aircraft) and irregular seating (extra-legroom rows, missing row 13) are out of scope for now. `AircraftLayout` currently assumes one uniform seat grid per aircraft — a conscious simplification to ship the end-to-end pipeline first.

---

## 3. Domain Entity Encapsulation

**Context.** Infrastructure fields (`id`, and the audit columns in `BaseEntity`) were exposed to mutation through Lombok-generated setters, which is a real risk for fields that should never be reassigned after creation.

**Decision.** Apply `@Setter(AccessLevel.NONE)` at the **field level** on `id`. In Lombok, a field-level access annotation overrides the class-level `@Setter`, so business fields (`name`, `code`, `city`, etc.) still get generated setters, while the primary key becomes read-only without hand-writing setters for everything else.

**Status.** The `id` field is protected across domain entities. Extending the same protection to the audit fields inside `BaseEntity`, and removing `ReflectionTestUtils` usage for business-field mutation in tests, were evaluated and deliberately descoped from this pass — tracked separately if/when needed.

---

## 4. Concurrency-Safe Purchases

**Context.** Two users must not be able to both successfully book the last seat on a flight.

**Decision.** JPA Optimistic Locking (`@Version`) on the entities involved in a purchase, rather than pessimistic (row-lock) reservations for the base purchase flow. Correctness is proven, not assumed: a multi-threaded stress test (`ExecutorService` + `CountDownLatch`) fires concurrent purchase attempts at the same flight and asserts the seat is never oversold.

**Note.** Sprint 7 introduces transactional pessimistic locking for multi-segment itineraries specifically (where a failed second-segment lock must roll back the first) — a different concurrency shape than a single-seat purchase, hence a different locking strategy for that case.

---

## 5. Redis Caching & Cache Invalidation

**Context.** Flight search is read-heavy and a good caching candidate, but stale seat-availability data is worse than a slower query.

**Decision.**
* Redis serves read-heavy flight search queries directly.
* Cache invalidation (`@CacheEvict`) is tied explicitly to the events that can change availability: reservation create, cancel, confirm, expire — not to a TTL alone. A TTL bounds *how* stale the cache can get; the event-driven eviction is what keeps it correct in the common case.
* A custom `RestPageImpl` wrapper natively deserializes Spring Data's `PageImpl` from JSON, since `PageImpl` isn't Jackson-friendly by default.

**Security note.** The Jackson `ObjectMapper` used for Redis serialization is hardened with a `BasicPolymorphicTypeValidator`, specifically to avoid Remote Code Execution risk from unrestricted polymorphic deserialization — a known Jackson footgun when caching arbitrary object graphs.

---

## 6. Modular Monolith Over Microservices

**Context.** It would be possible to split scheduling, seat inventory, and reservations into separate services.

**Decision.** Stay a single deployable application for now. A cleanly layered monolith with clear package boundaries demonstrates architectural discipline more convincingly than a microservices split done prematurely, before the domain boundaries have been tested against real feature growth (pricing, multi-segment itineraries, payments). Service extraction remains an option once those boundaries prove stable.