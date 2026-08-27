<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Flight Booking API — Wiki</h1>
<p>Welcome to the internal documentation for <strong>Flight Booking API</strong>, the core backend engine for an airline booking system: flight scheduling, physical seat inventory materialization, concurrency-safe reservations, and role-based access control.</p>
<p>This wiki goes deeper than the <a href="https://github.com/Mek3/flight-booking-api/blob/main/README.md">README</a> — it documents <em>why</em> things are built the way they are, not just <em>what</em> is implemented. Think of the README as the pitch, and this wiki as the design log.</p>
<h2>📄 Pages</h2>
<ul>
<li><strong><a href="https://github.com/Mek3/flight-booking-api/wiki/Architecture">Architecture</a></strong> — package structure, layering, and the design patterns used throughout the codebase.</li>
<li><strong><a href="https://github.com/Mek3/flight-booking-api/wiki/Technical-Decisions">Technical Decisions</a></strong> — the reasoning behind the trickier engineering choices (idempotency, locking, encapsulation, caching).</li>
<li><strong><a href="https://github.com/Mek3/flight-booking-api/wiki/Roadmap">Roadmap</a></strong> — sprint-by-sprint status, past and planned.</li>
<li><strong><a href="https://github.com/Mek3/flight-booking-api/wiki/Getting-Started">Getting Started</a></strong> — local setup, running the app, running tests, and authenticating via Postman.</li>
</ul>
<h2>🛠️ Tech Stack at a Glance</h2>

Layer | Choice
-- | --
Framework | Spring Boot 3.5
Language | Java 17
Database | MySQL + Spring Data JPA
Migrations | Flyway
Cache | Redis
Security | Spring Security + JWT
Distributed Scheduling | ShedLock
Testing | JUnit 5, Mockito, Testcontainers, MockMvc
Object Mapping | MapStruct
CI/CD | GitHub Actions


<h2>🏆 What's Actually Verified (Not Just Implemented)</h2>
<p>Two behaviors in this project are backed by tests that prove the property, not just exercise the code:</p>
<ul>
<li><strong>Zero overbooking under real concurrency</strong> — a multi-threaded stress test (<code>ExecutorService</code> + <code>CountDownLatch</code>) fires simultaneous purchase attempts at the same flight and asserts the seat is never oversold, validating JPA Optimistic Locking (<code>@Version</code>) under actual load.</li>
<li><strong>Genuinely idempotent seat generation</strong> — a <code>@DataJpaTest</code> against a real MySQL instance (Testcontainers) runs bulk seat materialization twice for the same flight and asserts the seat count doesn't move.</li>
</ul>
<h2>🗺️ Current Status</h2>
<p>Sprints 5 and 6 (foundations, scheduling, and seat materialization) are merged. Sprint 7 (routing, multi-segment itineraries, and pessimistic/optimistic seat locking) is in progress. See <a href="https://github.com/Mek3/flight-booking-api/wiki/Roadmap">Roadmap</a> for the full picture.</p></body></html><!--EndFragment-->
</body>
</html># Flight Booking API — Wiki

Welcome to the internal documentation for **Flight Booking API**, the core backend engine for an airline booking system: flight scheduling, physical seat inventory materialization, concurrency-safe reservations, and role-based access control.

This wiki goes deeper than the [[README](https://github.com/Mek3/flight-booking-api/blob/main/README.md)](https://github.com/Mek3/flight-booking-api/blob/main/README.md) — it documents *why* things are built the way they are, not just *what* is implemented. Think of the README as the pitch, and this wiki as the design log.

## 📄 Pages

* **[[Architecture](https://github.com/Mek3/flight-booking-api/wiki/Architecture)](https://github.com/Mek3/flight-booking-api/wiki/Architecture)** — package structure, layering, and the design patterns used throughout the codebase.
* **[[Technical Decisions](https://github.com/Mek3/flight-booking-api/wiki/Technical-Decisions)](https://github.com/Mek3/flight-booking-api/wiki/Technical-Decisions)** — the reasoning behind the trickier engineering choices (idempotency, locking, encapsulation, caching).
* **[[Roadmap](https://github.com/Mek3/flight-booking-api/wiki/Roadmap)](https://github.com/Mek3/flight-booking-api/wiki/Roadmap)** — sprint-by-sprint status, past and planned.
* **[[Getting Started](https://github.com/Mek3/flight-booking-api/wiki/Getting-Started)](https://github.com/Mek3/flight-booking-api/wiki/Getting-Started)** — local setup, running the app, running tests, and authenticating via Postman.

## 🛠️ Tech Stack at a Glance

| Layer | Choice |
|---|---|
| Framework | Spring Boot 3.5 |
| Language | Java 17 |
| Database | MySQL + Spring Data JPA |
| Migrations | Flyway |
| Cache | Redis |
| Security | Spring Security + JWT |
| Distributed Scheduling | ShedLock |
| Testing | JUnit 5, Mockito, Testcontainers, MockMvc |
| Object Mapping | MapStruct |
| CI/CD | GitHub Actions |

## 🏆 What's Actually Verified (Not Just Implemented)

Two behaviors in this project are backed by tests that prove the property, not just exercise the code:

* **Zero overbooking under real concurrency** — a multi-threaded stress test (`ExecutorService` + `CountDownLatch`) fires simultaneous purchase attempts at the same flight and asserts the seat is never oversold, validating JPA Optimistic Locking (`@Version`) under actual load.
* **Genuinely idempotent seat generation** — a `@DataJpaTest` against a real MySQL instance (Testcontainers) runs bulk seat materialization twice for the same flight and asserts the seat count doesn't move.

## 🗺️ Current Status

Sprints 5 and 6 (foundations, scheduling, and seat materialization) are merged. Sprint 7 (routing, multi-segment itineraries, and pessimistic/optimistic seat locking) is in progress. See [[Roadmap](https://github.com/Mek3/flight-booking-api/wiki/Roadmap)](https://github.com/Mek3/flight-booking-api/wiki/Roadmap) for the full picture.