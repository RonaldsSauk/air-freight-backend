# Air Freight Operations – Backend

**Spring Boot backend for an air-cargo operations platform:** flight schedules, delays and movement times, cargo bookings, load planning with safety checks, and automatic partner messaging — split into modules with hexagonal architecture and connected through events and RabbitMQ.

➡️ **Frontend:** [air-freight-frontend](https://github.com/RonaldsSauk/air-freight-frontend) (React, TypeScript, MUI)

![Java](https://img.shields.io/badge/Java_25-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat&logo=springboot&logoColor=white)
![Spring Modulith](https://img.shields.io/badge/Spring_Modulith-6DB33F?style=flat&logo=spring&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat&logo=keycloak&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat&logo=junit5&logoColor=white)

![Load planning demo](docs/load-planning-demo.gif)

## Highlights

- **Hexagonal architecture + DDD** with three bounded contexts (Flight Operations, Load Planning, Partner Messaging) as Spring Modulith modules, each owning its own database schema
- **Event-driven:** schedules and cargo bookings arrive over RabbitMQ (with retries and dead-letter queues); modules talk through Spring events and a published API (Open Host Service / Published Language)
- **Delay event sourcing with snapshots** (snapshot every 10 events) and CQRS-style separation of commands and queries
- **Load planning rules:** ULD placement on the aircraft deck, lateral balance, offloading routes, cargo-left-behind checks, configurable hard failures vs. warnings
- **Security:** stateless OAuth2 resource server with Keycloak roles (flight planner, load planner, admin)
- **Tests:** JUnit, Mockito, AssertJ and Awaitility, plus IntelliJ HTTP files for the full workflow; OpenAPI spec in [docs/openapi.yaml](docs/openapi.yaml)

![Final load with checks](docs/load-plan-final.png)

## Team

Built by **Ronalds Saukums** and **Paweł Ryfiak** (2-person team) for the Programming 6 course at Karel de Grote University of Applied Sciences and Arts, Antwerp.

**My contributions:** the Load Planning bounded context — ULD placement, load checks and load finalisation.

---

## Challenges & Accomplishments

- Learning and applying a new architecture: As this was our first project using hexagonal architecture, establishing suitable bounded contexts
  and separating domain logic, application services and infrastructure took considerable time. Within six weeks, we implemented the core backend
  workflows while applying the architectural patterns introduced throughout the course.

- Defining boundaries and communication: One of our biggest challenges was deciding which types and contracts belonged in the Shared Kernel and
  which should remain inside a bounded context. We also had to choose between synchronous public APIs, Spring events and RabbitMQ messaging,
  particularly when coordinating flight delays, loading windows, load finalisation and partner notifications.

- Translating business rules into code: Cargo planning required us to account for weight balance, unit conversion, unloading routes and
  configurable hard failures versus warnings. Flight operations introduced additional challenges around estimated and actual times, midnight
  crossings and preserving flight identity.

- Accomplishments: We are particularly proud of connecting schedule processing, cargo booking, load planning and partner-message generation into
  a coherent backend workflow. We applied Open Host Service and Published Language, separated command and query responsibilities, implemented
  delay event sourcing and snapshotting, and secured operations through Keycloak and role-based permissions. Automated tests and HTTP checks
  helped us verify complex business rules and uncover integration problems.

---

## ✅ Finished Features

- [x] Flight schedules received over RabbitMQ automatically create a flight for every operating day, and duplicate schedules are ignored
- [x] Users can list flights and filter them by date, flight number, departure or arrival airport and status
- [x] Flight planners can register, correct and remove departure and arrival delays, and estimated times update automatically
- [x] Every delay change is kept as history, and a flight's delays can be rebuilt from that history
- [x] Flight planners can record actual departure and arrival times; departure is only allowed once the final load is confirmed
- [x] Old flights are removed automatically once the configured retention period has passed
- [x] Cargo bookings received over RabbitMQ are added to the right flight's load, and duplicate bookings are ignored
- [x] Load planners can view the load and the aircraft floor plan, and place, move or remove ULDs while the loading window is open
- [x] Load planners can run load checks for lateral balance, blocked offloading routes and cargo left behind
- [x] Load planners can finalise a load: hard failures block it, and warnings must be confirmed first
- [x] Partners automatically receive flight lists, estimated and actual movement messages, and cargo position messages over RabbitMQ
- [x] Admins can change flight and load policy settings (retention, time tolerance, loading window, balance limit, offloading severity)
- [x] Access is controlled by Keycloak roles (flight planner, load planner, admin)
- [x] Developers can simulate schedule and cargo feeds through test endpoints

---

## ❌ Unfinished / Planned Features

- [ ] Confirming that the broker actually received each partner message
- [ ] Holding cargo bookings that arrive before the flight's load is ready
- [ ] Rescheduling a flight that is delayed by more than twelve hours
- [ ] Changing the aircraft of an existing flight
- [ ] Adding new aircraft types without editing the database

---

# Air Freight Operations

Spring Boot backend for flight schedules, delays, actual movement times, cargo bookings, load planning, configurable policy and partner messages. A separate simulator submits schedules and bookings through the same RabbitMQ feeds as external systems.

## Frameworks and versions

The Gradle wrapper, dependency BOMs and Docker Compose define the versions below. Spring Boot and Spring Modulith manage the other Java dependencies.

| Component | Version |
| --- | --- |
| Java / Gradle (Kotlin DSL) | 25 / 9.5.1 |
| Spring Boot / Spring Framework | 4.1.1 / 7.0.9 |
| Spring Modulith | 2.1.1 |
| Spring Security | 7.1.1 |
| Spring Data JPA / Hibernate ORM | 4.1.1 / 7.4.5.Final |
| Spring AMQP / RabbitMQ Java client | 4.1.1 / 5.31.0 |
| Jackson | 3.1.5 |
| PostgreSQL server / JDBC driver | 18.6-alpine / 42.7.13 |
| RabbitMQ server | 4.3.6-management |
| H2 (tests) | 2.4.240 |
| JUnit Jupiter / Mockito | 6.0.3 / 5.23.0 |
| AssertJ / Awaitility | 3.27.7 / 4.3.0 |
| Keycloak / MySQL | 26.7.4 / 9.7.2 |

## Run locally

Install Java 25 and start Docker Desktop. Import `build.gradle.kts` in IntelliJ, select Java 25 for the project SDK and Gradle JVM, and reload Gradle.

Start the infrastructure:

```sh
docker compose up -d app_postgres app_rabbitmq idp_mysql idp_keycloak
```

For a new Keycloak installation, follow the manual setup in [authentication.http](src/test/http/authentication.http) before making authenticated requests. Create the `airfreight` realm, the three roles and users, the confidential `airfreight-api` client for HTTP testing, and the public `airfreight-web` client for browser login. Configure the `airfreight-api` audience as described there. Keycloak state is retained in MySQL; there is no automatic realm import.

Run the backend with local flight fixtures and the simulator:

```powershell
# Windows PowerShell
.\gradlew.bat bootRun --args="--spring.profiles.active=local,simulation"
```

```sh
# Linux / macOS
sh ./gradlew bootRun --args='--spring.profiles.active=local,simulation'
```

| Service | Local address |
| --- | --- |
| Backend API | `http://localhost:8080` |
| PostgreSQL | `localhost:5443` |
| RabbitMQ AMQP | `localhost:5672` |
| RabbitMQ management | `http://localhost:15672` |
| Keycloak | `http://localhost:8380` |
| Keycloak's MySQL | `localhost:3307` |

Keycloak maps host port `8380` to container port `8080`. This avoids a Windows port reservation previously encountered on `8180`. If Docker reports a forbidden host port, check `netsh interface ipv4 show excludedportrange protocol=tcp` as well as listening processes. Changing the Keycloak host port also requires updating the issuer URI and HTTP client environment.

The `local` profile only enables [data.sql](src/main/resources/data.sql). It adds today's UTC `HJ9010` and `HJ9011` and yesterday's `HJ9001`, `HJ9002` and `HJ9003` fixtures, preserving existing rows. Authentication always uses Keycloak; this profile creates no mock accounts. `HJ9002` has a seeded final-load flag for the flight HTTP examples, not a real CPM history.

The simulator requires `simulation` and is excluded whenever `prod` or `production` is active. Omit `local` to avoid sample data and omit `simulation` to disable simulation. The simulator consists of API endpoints only; no simulator UI is required.

### Create a load-planning demo flight

The `data.sql` flights are persistence snapshots and do not create Load Planning or partner-message state. To create a fresh flight through the real SSM/ULD workflow, keep the backend running with `local,simulation` and follow [simulation.http](src/test/http/simulation.http): submit the schedule as a flight planner, wait for its load, then submit cargo as a load planner. Continue with [loads.http](src/test/http/loads.http) to place cargo and finalise the load. No PowerShell setup script is required.

[schema-creation.sql](init-scripts/sql/schema-creation.sql) creates the module schemas, tables and reference aircraft layout. Docker mounts `./init-scripts/sql` at `/docker-entrypoint-initdb.d` inside PostgreSQL. PostgreSQL runs the SQL files there when it initializes an empty data directory. Restarting an existing database does not run them again.

Partner messages use their existing `message_id` UUID as the primary key. The former generated `sequence` column is removed from the fresh-database schema; an existing database is not upgraded automatically.

Flight Operations owns the `flightoperations` schema, Load Planning owns `loadplanning`, and Partner Messaging owns `partnermessaging`. Spring Modulith's publication registry uses `events`. JPA entities declare their owning schema, and `spring.jpa.hibernate.ddl-auto=validate` checks the prepared database. Normal application startup does not create tables. The `local` profile only inserts sample data into existing tables.

Connection overrides supported by [application.properties](src/main/resources/application.properties) are `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USERNAME`, `RABBITMQ_PASSWORD` and `KEYCLOAK_ISSUER_URI`.

## Authentication and permissions

The API is a stateless OAuth2 resource server. Send `Authorization: Bearer <access-token>`. The backend validates the token's issuer and `airfreight-api` audience and maps Keycloak realm roles to Spring authorities. Session cookies and CSRF tokens are not used by this API.

| Role | Permissions |
| --- | --- |
| `flight-planner` | Read flight/load/policy data; change delays and record actual times; submit simulated schedules when enabled |
| `load-planner` | Read flight/load/policy data; place, move and remove placements, check/finalise loads; submit simulated cargo when enabled |
| `admin` | Read flight/load/policy data and change flight/load policy settings |

Admin does not include planner permissions. The browser client uses Authorization Code with PKCE. The HTTP examples use the configured confidential client and direct access grants. Keep its generated client secret in the ignored `src/test/http/http-client.private.env.json`; follow the placeholder structure in `authentication.http`.

## API and time contract

[docs/openapi.yaml](docs/openapi.yaml) describes all current routes, bodies, responses and role requirements.

| Area | Routes |
| --- | --- |
| Flight queries and changes | `/api/flights` and `/api/flights/{number}/{date}/{airport}/...` |
| Load queries, placement and finalisation | `/api/loads/{number}/{date}/{airport}/...` |
| Policy | `/api/flights/policy` and `/api/loads/policy` |
| Simulation | `/api/simulation/schedules` and `/api/simulation/cargo-bookings` |

API date-times are UTC `LocalDateTime` strings without `Z` or an offset, for example `2026-10-22T10:00:00`. Identity dates are UTC scheduled departure dates. Schedule times are also UTC. The frontend must explicitly interpret this contract and convert display/input to `Europe/Brussels`; see [TODO.md](TODO.md#utc-and-brussels-local-time).

## Tests and HTTP examples

Automated tests cover the assignment's four required areas: time and delay rules, SSM processing and FLM publishing, IATA date derivation, and load checks. The SSM integration tests use H2 and mocked Rabbit templates. The test profile initializes H2 from the same schema-creation script, which Gradle includes as a test resource. Docker is unnecessary for these tests:

```powershell
.\gradlew.bat test
.\gradlew.bat build
```

On Linux/macOS, use `sh ./gradlew test` or `sh ./gradlew build`. The build writes the runnable JAR to `build/libs/`.

For live HTTP checks, start the services and backend above, open [src/test/http/](src/test/http) in IntelliJ and select the indicated environment:

1. Run [authentication.http](src/test/http/authentication.http) to obtain a bearer token. Repeat after switching between `planner` and `loader`, or when the token expires.
2. As `planner`, run [flights.http](src/test/http/flights.http) for a flight query, delay changes, departure and arrival.
3. Follow [simulation.http](src/test/http/simulation.http): submit the schedule as `planner`, wait until its load can be read, then authenticate as `loader` and submit cargo.
4. Wait for both ULDs, then run [loads.http](src/test/http/loads.http) as `loader` for placement, checks and finalisation. Repeat its final request until CPM processing is visible in Flight Operations.

These four HTTP files contain 17 requests for the main successful workflows. Separate policy and error suites and additional search/placement examples have been removed to keep testing within the requested minimum scope.

A simulation response of `202` contains message IDs; it does not mean the flights or bookings have finished processing. Flight departure/arrival fixtures and finalisation are one-time actions; restarting preserves those changes. Use fresh test data to repeat the whole workflow.


Those results do not close the deferred partner-outage guarantee or live retention-expiry verification. Remaining work is recorded in [TODO.md](TODO.md).

## Events and RabbitMQ

```mermaid
flowchart LR
    Simulation -->|SSM / ULD| Feeds[RabbitMQ incoming feeds]
    Feeds -->|SSM| Flights[Flight Operations]
    Feeds -->|ULD| Loads[Load Planning]
    Flights -->|Spring events| Loads
    Flights -->|Spring events| Messages[Partner Messaging]
    Loads -->|Spring events| Messages
    Loads -->|FlightOperationsApi| Flights
    Messages -->|CPM processing through API| Flights
    Messages -->|FLM / MVT / CPM| Partners[RabbitMQ partner queue]
```

| Exchange | Routing keys | Queues |
| --- | --- | --- |
| `airfreight.feeds` | `ssm`, `uld` | `airfreight.ssm`, `airfreight.uld` |
| `airfreight.feeds.dlx` | `ssm`, `uld` | `airfreight.ssm.dlq`, `airfreight.uld.dlq` |
| `partner-exchange` | `flm`, `cpm`, `mvt.ed`, `mvt.ea`, `mvt.ad`, `mvt.aa` | `airfreight.partners` |

Message contracts live in `common/messages`: `SsmMessage`, `UldMessage`, `FlmMessage`, `CpmMessage`, `MvtTelegram` and their `MessageKind` classification. Formatters, converters and Rabbit publishers remain in their owning adapters. The simulator and feed listeners share the SSM/ULD records; listeners translate them into module-owned commands. Each consumer stores successful message IDs in the same transaction as its changes; duplicates are logged and ignored. Both feed listeners start automatically during normal operation.

`common/events/PartnerMessageCreatedEvent` carries the message ID, production time, format version, kind and body directly. The storage port accepts this event together with the source-event ID for duplicate prevention and the flight ID for retention cleanup. Its data is saved before publication, and the after-commit Rabbit listener sends the same payload and metadata. There is no separate `PartnerMessage` domain record.

Incoming failures retry three times, then are rejected into the appropriate dead-letter queue. Our simulator sets the RabbitMQ message ID; Spring's exhausted-retry warning includes it and the failure. Malformed and rule-breaking messages were verified in the live checks. The exact external SSM/ULD JSON schema still needs confirmation against an authoritative lecturer schema.

Spring Modulith records transactional event publications. Failed publications are resubmitted every 30 seconds, and outstanding publications are republished on restart. Partner messages are stored before publication; retries reuse the stored body, ID and format metadata. Creation is deduplicated by source event and message kind. The current publisher has no broker-confirmation handling, so a successful template call is not proof of broker acceptance or once-only delivery after an outage.

## Delay event sourcing and snapshots

Flight Operations stores successful delay registrations, corrections and removals in `flightoperations.fo_delay_event`. Description-only corrections are included. One sequence per flight orders both departure and arrival changes; timestamps are metadata rather than the replay order. This follows Piggybank's event history and B06's sequence-ordering example.

`DelayEvent` lives in `common/events` and carries the delay ID, action, phase, code, description and minutes as independent fields. Flight Operations converts these values to its own `Delay` objects and enums when restoring history.

When loading a flight, its delays are reconstructed from the latest `fo_delay_snapshot` and events after that snapshot's sequence. The initial snapshot is sequence zero. Another snapshot is saved after every ten delay changes, as allowed by B06's every-N-events strategy; the interval is the named `DELAY_SNAPSHOT_INTERVAL` constant in `FlightPersistenceAdapter`. Events are retained after a snapshot, and both history and snapshots are removed when the flight expires.

Existing delay rows become the initial checkpoint on the flight's first update. Earlier changes cannot be recovered and are not invented. The existing `fo_delay` rows remain a current-state projection; once a checkpoint exists, reconstruction uses the checkpoint and event history. Replaying history creates no new events or partner messages. Scheduled/actual flight times and load state still use their existing persistence: this is event sourcing of delays, not of the whole flight.

The updated initialization SQL creates the two additional tables without dropping existing data. Docker runs initialization only for an empty database directory. For an existing local database, apply the updated SQL once before starting the backend:

```powershell
Get-Content .\init-scripts\sql\schema-creation.sql -Raw | docker compose exec -T app_postgres psql -U user -d postgres -v ON_ERROR_STOP=1
```

## Extending the backend

See [docs/EXTENSION.md](docs/EXTENSION.md) for adding load checks, floor plans, position kinds and MVT types with their own validation. It also identifies the remaining main-deck adapter assumptions and the current single-timestamp MVT contract. [COURSE_ALIGNMENT.md](COURSE_ALIGNMENT.md) explains the course patterns and project-specific adaptations.
