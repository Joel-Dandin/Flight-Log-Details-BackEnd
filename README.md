# Flight Log Details Backend

Spring Boot REST API for managing aircraft and their flight logs. It is a small Java 17 / Spring Boot 3.1 service backed by Spring Data JPA, exposing CRUD-style endpoints to add and query aircraft and flight-log records.

## Features

- Add aircraft and list all aircraft or fetch one by ID.
- Add flight-log entries and list all entries or filter them by aircraft ID.
- Spring Data JPA persistence with auto-generated primary keys.
- CORS enabled for all origins (`@CrossOrigin(origins = "*")`) so a frontend on another origin can call the API.
- Maven Wrapper included for reproducible builds.

## Tech Stack

- Java 17
- Spring Boot 3.1.3 (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-test`)
- Jakarta Persistence (JPA) / Hibernate
- Maven (via `./mvnw`)
- JDBC datasource (the checked-in configuration targets Oracle Database; see [Configuration](#configuration))

## Project Structure

```
.
├── pom.xml
├── mvnw / mvnw.cmd
├── .mvn/wrapper/                 Maven Wrapper files
└── src/
    ├── main/
    │   ├── java/com/joel/aviation/
    │   │   ├── AviationBackendApplication.java   Spring Boot entry point
    │   │   ├── controller/
    │   │   │   ├── AircraftController.java       /Aircraft endpoints
    │   │   │   └── FlightLogController.java      /FlightLog endpoints
    │   │   ├── service/
    │   │   │   ├── AircraftService.java
    │   │   │   └── FlightLogService.java
    │   │   └── model/
    │   │       ├── Aircraft.java                 JPA entity
    │   │       ├── FlightLog.java                JPA entity
    │   │       ├── AircraftRepository.java       Spring Data repository
    │   │       └── FlightLogRepository.java
    │   └── resources/application.properties      Datasource / JPA config
    └── test/java/com/joel/aviation/AviationBackendApplicationTests.java
```

## Architecture

```mermaid
flowchart LR
    Client[HTTP client / frontend] -->|JSON over HTTP :8080| Controllers

    subgraph SpringBoot["Spring Boot application"]
        Controllers[AircraftController<br/>FlightLogController]
        Services[AircraftService<br/>FlightLogService]
        Repos[AircraftRepository<br/>FlightLogRepository]
        Controllers --> Services --> Repos
    end

    Repos -->|Spring Data JPA / Hibernate| DB[(JDBC database<br/>Oracle by default)]
```

Request flow: controller → service → Spring Data JPA repository → database. The controllers return JSON directly and the services catch exceptions and return `false` (for writes) or `null` (for reads) instead of propagating error responses.

## Data Model

```mermaid
erDiagram
    AIRCRAFT {
        long id PK "generated identity"
        string name
        string description
        int serial_number
    }
    FLIGHT_LOG {
        long id PK "generated identity"
        long aircraft_id FK "references Aircraft.id (application-level, no DB constraint)"
        string date__ "exposed in JSON as intdate"
        string departure
        string destination
    }
    AIRCRAFT ||--o{ FLIGHT_LOG : "aircraft_id"
```

- **Aircraft** (`aircraft` table): `id`, `name`, `description`, `serial_number`.
- **FlightLog** (`flight_log` table): `id`, `aircraftid` (JSON field `aircraft_id`), `date__` (JSON field `intdate`), `departure`, `destination`.
- The link between `FlightLog` and `Aircraft` is a plain numeric field (`aircraftid`) looked up with `FlightLogRepository.findByAircraftid`; the JPA `@ManyToOne` association is commented out, so there is no database foreign-key constraint.

## Prerequisites

- **JDK 17** (configured as `java.version` in `pom.xml`)
- **Maven 3.9+** (or use the included `./mvnw`)
- A reachable **JDBC database**. The checked-in `application.properties` is configured for **Oracle Database** (`oracle.jdbc.driver.OracleDriver`, thin JDBC URL on localhost:1521), so an Oracle instance must be available or the datasource properties must be changed to another database.

> **Note:** `pom.xml` does not declare a JDBC driver dependency. To start the application against Oracle you must add the Oracle JDBC driver (`com.oracle.database.jdbc:ojdbc11`) to `pom.xml` or otherwise put it on the runtime classpath; it is also not included in the repository. For a different database, add the matching driver and adjust the datasource properties.

## Configuration

Configuration lives in `src/main/resources/application.properties`:

| Property | Purpose |
| --- | --- |
| `spring.datasource.driver-class-name` (or `driver-class` as used in the file) | JDBC driver class |
| `spring.datasource.url` | JDBC connection URL |
| `spring.datasource.username` | Database user |
| `spring.datasource.password` | Database password |
| `spring.jpa.show-sql` | Log generated SQL |
| `spring.jpa.hibernate.ddl-auto` | Schema generation strategy |
| `spring.jpa.properties.hibernate.format_sql` | Pretty-print logged SQL |

The repository's `application.properties` contains a real local connection URL and credentials; do not publish or reuse those values. Override them locally or through environment variables, for example:

```properties
spring.datasource.url=jdbc:oracle:thin:@//localhost:1521/XEPDB1
spring.datasource.username=<db-user>
spring.datasource.password=<db-password>
```

Spring Boot relaxed binding also lets you supply the same settings as environment variables:

```sh
export SPRING_DATASOURCE_URL='jdbc:oracle:thin:@//localhost:1521/XEPDB1'
export SPRING_DATASOURCE_USERNAME='<db-user>'
export SPRING_DATASOURCE_PASSWORD='<db-password>'
```

The server listens on port `8080` by default; override it with `SERVER_PORT` or `server.port`.

## Build, Run and Test

From the repository root:

```sh
# Build the jar (runs tests as part of the build)
./mvnw clean package

# Run the application on http://localhost:8080
./mvnw spring-boot:run

# Or run the packaged jar
java -jar target/aviation-0.0.1-SNAPSHOT.jar

# Run tests only
./mvnw test
```

On Windows use `mvnw.cmd` instead of `./mvnw`.

The single test (`AviationBackendApplicationTests.contextLoads`) boots the full Spring context, so it needs a reachable database with the configured datasource; use `./mvnw -DskipTests package` if you only want to compile without a database.

## API Reference

Base URL: `http://localhost:8080`. All request and response bodies are JSON. All endpoints allow any origin (`Access-Control-Allow-Origin: *`).

### Aircraft

| Method | Path | Body | Response | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/Aircraft/add` | `Aircraft` JSON | `true` / `false` | Persist a new aircraft; returns `false` on error |
| `GET` | `/Aircraft/allaircraft` | – | `Aircraft[]` | List all aircraft |
| `GET` | `/Aircraft/aircraftdetail/{aircraft_id}` | – | `Aircraft` | Fetch one aircraft by ID via `getById` |

Example:

```sh
curl -X POST http://localhost:8080/Aircraft/add \
  -H 'Content-Type: application/json' \
  -d '{"name":"Cessna 172","description":"Single-engine trainer","serial_number":12345}'

curl http://localhost:8080/Aircraft/allaircraft
curl http://localhost:8080/Aircraft/aircraftdetail/1
```

### Flight Logs

| Method | Path | Body | Response | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/FlightLog/add` | `FlightLog` JSON | `true` / `false` | Persist a new flight log; returns `false` on error |
| `GET` | `/FlightLog/allflightLog` | – | `FlightLog[]` | List all flight-log entries |
| `GET` | `/FlightLog/flightLog/{id}` | – | `FlightLog[]` | List entries whose `aircraft_id` equals `{id}` |

Example:

```sh
curl -X POST http://localhost:8080/FlightLog/add \
  -H 'Content-Type: application/json' \
  -d '{"aircraft_id":1,"intdate":"2026-01-15","departure":"LPPT","destination":"LPPR"}'

curl http://localhost:8080/FlightLog/allflightLog
curl http://localhost:8080/FlightLog/flightLog/1
```

### Notes and Limitations

- `GET /FlightLog/flightLog/{id}` filters by the aircraft ID, not the flight-log primary key, even though the path variable is named `flightLog_id`.
- The flight-log date is a free-form `String` field exposed in JSON as `intdate` (not a SQL `DATE`).
- There is no update or delete endpoint for either entity.
- Reads return `null` (and writes return `false`) when an exception occurs; failures are printed to the server log rather than returned as HTTP error statuses.
- Entities are returned directly, including generated IDs.

## License

No license file is included in this repository.
