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

---

## 7. Round Trips as Separate Itineraries

**Context.** A booking can cover a one-way trip, a return trip, or a multi-city route. Routing validation compares each segment's arrival against the next segment's departure, derives the layover from the gap, and rejects anything outside the minimum and maximum connection windows.

**Decision.** A booking holds one or more itineraries, ordered by `sequence_order`. An outbound journey is one itinerary; its return is another. Temporal validation runs *within* an itinerary and never *across* itineraries. A direct flight is an itinerary with a single segment.

**Why not one itinerary per booking?** The four days between an outbound flight and its return are not a layover. With both legs in one itinerary, the maximum-layover rule would reject a perfectly valid booking, and the minimum-connection-time rule would be comparing two flights the passenger was never meant to connect between. Putting the boundary in the data model rather than in a condition inside the validator means a future query cannot accidentally treat an outbound and a return as connected — they are not in the same itinerary to begin with.

**Why no special case for direct flights?** Four of the five routing rules compare *pairs* of consecutive segments, and a one-segment itinerary contains no pairs, so the loop runs zero times. A branch would create a second code path that most bookings never exercise and that drifts out of step with the first.

---

## 8. Segments Reference Flight Instances

**Context.** A `flight_segment` is one leg of an itinerary. It needs a departure time, an arrival time, and two airports — all of which already exist on the `flight_instance` it points at.

**Decision.** The segment stores `itinerary_id`, `flight_instance_id` and `segment_order`, and nothing else. Times and airports are read through the referenced instance. The schedule additionally carries an `arrival_day_offset`, because splitting a full timestamp into a `LocalDate` on the instance and a `LocalTime` on the schedule loses the day on which an overnight flight lands.

**Why not copy the times onto the segment?** A copied time is correct only until the flight is rescheduled, and then every booked segment holds a stale value with no mechanism to reconcile them — a passenger would see the time they booked rather than the time the aircraft leaves. Reading through the instance makes the operational record the only source of truth, and a delay propagates for free to the layover, the cancellation window and the response payload.

**Why an explicit day offset instead of inferring it?** Comparing clock times works for any flight under twenty-four hours, but it is a heuristic rather than a fact, it cannot express a flight longer than a day, and it leaves the intent implicit. Without it, a 23:00 → 06:00 flight reconstructs as landing seventeen hours before it departs and routing validation rejects a valid segment.

**Known limitation.** Airports carry no timezone, so the inference this column replaces would break for westbound long-haul crossing the date line. Layover calculation is unaffected — both sides of a connection share an airport and therefore a zone — but total segment duration is not trustworthy for those routes until airports carry a zone.

---

## 9. Pessimistic Locking for Seat Holds

**Context.** When an itinerary has connections, a booking needs one seat on each aircraft, and either all of them are secured or none is. A specific seat on a busy flight is exactly where contention concentrates.

**Decision.** `SELECT ... FOR UPDATE` on the contested `seat` rows, acquired in an order sorted in Java, with `NOWAIT`. One transaction covers every seat of the booking, so a failure on the last one rolls back the holds already inserted and releases every lock at once.

**Why not optimistic locking?** It suits low contention, where a conflict is rare and a retry is cheap. Neither holds here: the transaction spans several seats across several aircraft, so a conflict detected at write time on the last seat discards the work done on all the others. Preventing the conflict costs less than retrying the whole transaction.

**Why sort the ids before locking?** Two transactions requesting the same seats in opposite order form a wait cycle — each holds what the other needs. Sorting removes the cycle by construction: the second transaction waits for the first, then fails its availability check cleanly. `ORDER BY` inside the query does not achieve this, since it orders the result set rather than the sequence in which InnoDB takes the locks.

**Why `NOWAIT` rather than a wait window?** MySQL has no per-statement lock timeout, so the choice is between failing immediately and the fifty-second server default. For a shopping cart, telling a client to retry beats holding a thread. The cost is zero tolerance: two simultaneous requests for one seat mean an immediate rejection for the second, even if the first would have finished in milliseconds.

**Why lock `seat` rather than `seat_reservation`?** The reservation row does not exist yet and cannot be locked. The seat acts as the token competitors contend over, which is why it is locked but never modified.

---

## 10. Read Committed While Holding Seat Locks

**Context.** After acquiring the seat locks, the booking flow checks whether any of those seats already has an active reservation.

**Decision.** The booking transaction runs at `READ_COMMITTED` rather than MySQL's default `REPEATABLE READ`.

**Why?** Under `REPEATABLE READ`, a plain `SELECT` reads the snapshot taken when the transaction opened. A locking read always sees the latest committed row, but the availability check that *follows* the lock is an ordinary read — so the sequence was: transaction A takes the lock, inserts its hold, commits and releases; transaction B acquires the lock, then reads a snapshot in which A's hold does not exist, concludes the seat is free, and inserts. The lock was working; the check after it was not. The concurrency test failed with a duplicate-key violation, which meant the unique constraint was what actually prevented the overselling.

**Why not make the check a locking read?** That would also work, but under `REPEATABLE READ` a locking read over a range with no matching rows takes gap locks, which can reintroduce the very deadlocks the sorted acquisition order was designed to eliminate. Lowering the isolation addresses the cause rather than the symptom.

**A note on the constraint.** A unique index over a generated `occupied_flag` column guarantees one active reservation per seat regardless of what the application does. It is on the seat alone, not on `(seat, segment)`: two bookings on the same flight produce two distinct segment rows, so the composite version would have permitted selling the same seat twice. Because the flag evaluates to `NULL` for any status other than `HELD` or `CONFIRMED`, and MySQL does not treat `NULL`s as colliding, an expired hold frees its seat while the row survives as an audit trail.

---

## 11. Seat-Level TTL Ownership

**Context.** A held seat must return to the available pool if payment does not arrive within fifteen minutes, and a payment arriving milliseconds before the sweep must not lose its seats.

**Decision.** `seat_reservation.held_until` is the only deadline in the system; the reservation carries none of its own. A `@Scheduled` sweep guarded by ShedLock starts from expired holds, moves them to `EXPIRED`, and then expires the owning reservation only if no hold still occupies a seat for it. Seats are released by state, never by deleting the row. Confirmation of a booking's holds uses a query with no condition on `held_until`.

**Why not measure reservation age from `created_at`?** What expires is a held seat, not a cart — a reservation whose seats have all expired is a consequence of that, not the other way round. And `created_at` is immutable: extending a customer's cart moves `held_until` and leaves the reservation's own deadline untouched, so the two could disagree with no way to reconcile them. One clock cannot drift from itself.

**Why no time filter when confirming?** A hold one nanosecond from expiry must still be confirmable — filtering on a live window would lose exactly the edge case this is meant to handle. The protection against confirming something already expired comes from the state machine instead: `EXPIRED` is terminal and cannot transition to `CONFIRMED`.

**How the race resolves.** The sweep releases expired holds, then counts the ones still occupying a seat before touching the reservation. If payment confirmed them moments earlier they are no longer `HELD`, the count is not zero, and the reservation is left alone. No timestamp comparison decides which happened first.

**Why the sweep runs every minute for a fifteen-minute TTL.** The TTL is how long a seat is held; the sweep frequency determines how soon after that it is actually released. A sweep at the TTL interval would leave a seat blocked for up to thirty minutes. Running every minute caps the delay at one, and the cost is negligible — the query hits an index on `(status, held_until)` and normally returns nothing. Worth recording: ShedLock's `lockAtLeastFor` is not a safety margin but a floor on how often the job can run, and a value copied from the daily generation jobs silently skipped four runs out of five.