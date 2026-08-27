<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<p><a href="https://github.com/Mek3/flight-booking-api/wiki">← Back to Wiki Home</a></p>
<h2>Style: Modular Monolith</h2>
<p>The project is a single deployable Spring Boot application, organized into cohesive packages by technical layer rather than split into services. At this stage of the project, a well-structured monolith gives more signal about design discipline than a premature microservices split would — service boundaries can be extracted later, once domain boundaries have proven stable under real features (bookings, pricing, notifications).</p>
<h2>Layering</h2>
<p>Requests flow through a conventional layered structure:</p>
<pre><code>Controller  →  Service (interface + Impl)  →  Repository  →  Entity
                     ↕
                  Mapper (MapStruct)  ↔  DTO
</code></pre>
<ul>
<li><strong>Controllers</strong> stay thin — they validate input, delegate to a service, and translate the result into an HTTP response. No business logic lives here.</li>
<li><strong>Services</strong> are always split into an interface and an <code>*Impl</code> class (e.g. <code>FlightService</code> / <code>FlightServiceImpl</code>). This keeps controllers and tests dependent on an abstraction, not a concrete class, and makes mocking straightforward in unit tests.</li>
<li><strong>Repositories</strong> extend Spring Data JPA for standard CRUD, with custom repository interfaces (<code>*RepositoryCustom</code> + <code>*Impl</code>) where Spring Data's abstraction doesn't fit — see <code>SeatRepositoryCustom</code>.</li>
<li><strong>Mappers</strong> are MapStruct interfaces, one per domain area, responsible for all Entity ↔ DTO translation. Business code never manually copies fields between an entity and a DTO.</li>
</ul>
<h2>Package Map</h2>

Package | Responsibility
-- | --
config/ | Cross-cutting infrastructure: JPA auditing (ApplicationAuditAware), Redis (RedisConfig), scheduling (SchedulingConfig), and RestPageImpl — a custom wrapper so Spring Data's Page can be safely (de)serialized to/from Redis.
controllers/ | REST endpoints, one controller per resource (FlightController, ReservationController, AuthController, etc.).
dtos/ | Request/response contracts, grouped into per-domain subpackages (dtos/airport, dtos/aircraft, dtos/route, dtos/Seat) once a domain has more than one or two DTOs.
exceptions/ | AppBaseException as the root, with ResourceNotFoundException and BusinessRuleViolationException as concrete cases, plus a centralized ErrorCode enum so error responses don't rely on hardcoded strings.
mappers/ | MapStruct interfaces — FlightMapper, ReservationMapper, AirportMapper, etc., plus a shared ReferenceMapper for mapping FK references.
models/ | JPA entities, plus BaseEntity (a @MappedSuperclass carrying audit columns: createdAt, createdBy, updatedAt, updatedBy, deletedAt, deletedBy) and models/enums for domain enums like FlightStatus.
repositories/ | Spring Data JPA repositories, plus the custom repository pattern (SeatRepositoryCustom / SeatRepositoryImpl) for operations Spring Data can't express — bulk batch inserts, in this case.
schedulers/ | ShedLock-protected @Scheduled jobs: UpcomingFlightInstanceScheduler, UpComingSeatScheduler, ReservationCleanupScheduler.
security/ | JWT filter chain (JwtAuthenticationFilter), custom entry points and handlers for 401/403, and SecurityConfig.
services/ | Business logic, always as an interface + *Impl pair.
specifications/ | JPA Criteria API specifications (FlightSpecification) powering dynamic, multi-parameter search with pagination.


<h2>Design Patterns in Use</h2>
<ul>
<li><strong>Repository pattern, extended</strong> — standard Spring Data repositories for CRUD, with a custom repository interface layered on top (<code>SeatRepositoryCustom</code>) when raw JDBC batch operations are needed. This is the textbook way to escape Spring Data's abstraction without abandoning it.</li>
<li><strong>Dependency Inversion via interface + Impl</strong> — every service is consumed through its interface. Controllers and tests never depend on <code>*ServiceImpl</code> directly.</li>
<li><strong>DTO / Mapper separation</strong> — MapStruct interfaces keep mapping logic declarative and out of services, and make the entity-to-API-contract boundary explicit.</li>
<li><strong>Template-method-flavored inheritance</strong> — <code>BaseEntity</code> as a <code>@MappedSuperclass</code> centralizes audit fields and the <code>markAsDeleted()</code> soft-delete behavior so every entity gets consistent auditing without repeating it.</li>
<li><strong>Strategy-shaped locking</strong> — reservation flows lean on JPA Optimistic Locking (<code>@Version</code>) for concurrent purchase attempts; the seat-materialization path additionally uses database-level idempotency (<code>INSERT IGNORE</code> + unique constraint) rather than application-level locking, because the guarantee needed there is different (safe re-run, not conflict resolution).</li>
</ul>
<p>See <a href="https://github.com/Mek3/flight-booking-api/wiki/Technical-Decisions">Technical Decisions</a> for the reasoning behind the less obvious choices above.</p></body></html><!--EndFragment-->
</body>
</html># Architecture

[[← Back to Wiki Home](https://github.com/Mek3/flight-booking-api/wiki)](https://github.com/Mek3/flight-booking-api/wiki)

## Style: Modular Monolith

The project is a single deployable Spring Boot application, organized into cohesive packages by technical layer rather than split into services. At this stage of the project, a well-structured monolith gives more signal about design discipline than a premature microservices split would — service boundaries can be extracted later, once domain boundaries have proven stable under real features (bookings, pricing, notifications).

## Layering

Requests flow through a conventional layered structure:

```
Controller  →  Service (interface + Impl)  →  Repository  →  Entity
                     ↕
                  Mapper (MapStruct)  ↔  DTO
```

* **Controllers** stay thin — they validate input, delegate to a service, and translate the result into an HTTP response. No business logic lives here.
* **Services** are always split into an interface and an `*Impl` class (e.g. `FlightService` / `FlightServiceImpl`). This keeps controllers and tests dependent on an abstraction, not a concrete class, and makes mocking straightforward in unit tests.
* **Repositories** extend Spring Data JPA for standard CRUD, with custom repository interfaces (`*RepositoryCustom` + `*Impl`) where Spring Data's abstraction doesn't fit — see `SeatRepositoryCustom`.
* **Mappers** are MapStruct interfaces, one per domain area, responsible for all Entity ↔ DTO translation. Business code never manually copies fields between an entity and a DTO.

## Package Map

| Package | Responsibility |
|---|---|
| `config/` | Cross-cutting infrastructure: JPA auditing (`ApplicationAuditAware`), Redis (`RedisConfig`), scheduling (`SchedulingConfig`), and `RestPageImpl` — a custom wrapper so Spring Data's `Page` can be safely (de)serialized to/from Redis. |
| `controllers/` | REST endpoints, one controller per resource (`FlightController`, `ReservationController`, `AuthController`, etc.). |
| `dtos/` | Request/response contracts, grouped into per-domain subpackages (`dtos/airport`, `dtos/aircraft`, `dtos/route`, `dtos/Seat`) once a domain has more than one or two DTOs. |
| `exceptions/` | `AppBaseException` as the root, with `ResourceNotFoundException` and `BusinessRuleViolationException` as concrete cases, plus a centralized `ErrorCode` enum so error responses don't rely on hardcoded strings. |
| `mappers/` | MapStruct interfaces — `FlightMapper`, `ReservationMapper`, `AirportMapper`, etc., plus a shared `ReferenceMapper` for mapping FK references. |
| `models/` | JPA entities, plus `BaseEntity` (a `@MappedSuperclass` carrying audit columns: `createdAt`, `createdBy`, `updatedAt`, `updatedBy`, `deletedAt`, `deletedBy`) and `models/enums` for domain enums like `FlightStatus`. |
| `repositories/` | Spring Data JPA repositories, plus the custom repository pattern (`SeatRepositoryCustom` / `SeatRepositoryImpl`) for operations Spring Data can't express — bulk batch inserts, in this case. |
| `schedulers/` | ShedLock-protected `@Scheduled` jobs: `UpcomingFlightInstanceScheduler`, `UpComingSeatScheduler`, `ReservationCleanupScheduler`. |
| `security/` | JWT filter chain (`JwtAuthenticationFilter`), custom entry points and handlers for 401/403, and `SecurityConfig`. |
| `services/` | Business logic, always as an interface + `*Impl` pair. |
| `specifications/` | JPA Criteria API specifications (`FlightSpecification`) powering dynamic, multi-parameter search with pagination. |

## Design Patterns in Use

* **Repository pattern, extended** — standard Spring Data repositories for CRUD, with a custom repository interface layered on top (`SeatRepositoryCustom`) when raw JDBC batch operations are needed. This is the textbook way to escape Spring Data's abstraction without abandoning it.
* **Dependency Inversion via interface + Impl** — every service is consumed through its interface. Controllers and tests never depend on `*ServiceImpl` directly.
* **DTO / Mapper separation** — MapStruct interfaces keep mapping logic declarative and out of services, and make the entity-to-API-contract boundary explicit.
* **Template-method-flavored inheritance** — `BaseEntity` as a `@MappedSuperclass` centralizes audit fields and the `markAsDeleted()` soft-delete behavior so every entity gets consistent auditing without repeating it.
* **Strategy-shaped locking** — reservation flows lean on JPA Optimistic Locking (`@Version`) for concurrent purchase attempts; the seat-materialization path additionally uses database-level idempotency (`INSERT IGNORE` + unique constraint) rather than application-level locking, because the guarantee needed there is different (safe re-run, not conflict resolution).

See [[Technical Decisions](https://github.com/Mek3/flight-booking-api/wiki/Technical-Decisions)](https://github.com/Mek3/flight-booking-api/wiki/Technical-Decisions) for the reasoning behind the less obvious choices above.