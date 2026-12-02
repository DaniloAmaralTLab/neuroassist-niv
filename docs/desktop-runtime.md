# Decision: what runs on the desktop

Status: accepted, revisable. Date: 2026-12-02.

## Context

The project must run on one desktop with no internet, no GPU and no Docker (see
[success-bar.md](success-bar.md)). The generated scaffolding pulls in infrastructure that the
desktop cannot run under those rules: Kafka (`spring-kafka` in every service), Elasticsearch
(search and semantic search) and Docker (Testcontainers, `docker-compose.dev.yml`).

## Decision

| Piece | Runs as | Notes |
|---|---|---|
| PostgreSQL 15+ | **embedded**, started by the launcher from bundled binaries | The only data store. No install, no Docker, no internet. A native install can be used instead by pointing `DB_URL` at it. |
| Backend services, gateway, registry | plain JVM processes, one start script | Eureka runs locally; services can also use fixed `localhost` URLs. |
| Patient station and caregiver web app | static files served by the gateway | Opened in a browser on the desktop or on the local network. |
| Events between services | **transactional outbox in PostgreSQL** | Replaces Kafka. A producer writes the event in the same transaction as its change; consumers poll the outbox table. |
| Search | plain SQL | Replaces Elasticsearch. |
| Integration tests | embedded PostgreSQL, or a local one via `TEST_DB_URL` | Local PostgreSQL is already supported without Docker (see README); the embedded one is added with the launcher. |

Removed: Kafka, Elasticsearch, Docker as a requirement, any cloud service.

## Embedded PostgreSQL

The launcher starts a real PostgreSQL server from binaries packaged as a Java dependency
(`io.zonky.test:embedded-postgres`), on a fixed local port and a data folder on disk, then runs
the Flyway migrations and starts the services against it.

- **Why not H2:** H2 has a different SQL dialect. The Flyway migrations, the schema-per-tenant
  layout and the outbox queries are PostgreSQL; with H2 they would need a second version and the
  tests would no longer prove the real database.
- **Offline:** the binaries come from Maven. The dependency is fetched into the Gradle cache once,
  while online, and every later build runs with `--offline`. The success-bar command checks the
  cache is present and fails with a clear message if not.
- **Data:** the data folder survives restarts, so alarms and the audit trail persist. Tests use a
  fresh folder per run.
- **Platform:** the binaries match the desktop's operating system and CPU (Windows x86-64 here);
  the dependency for that platform is declared explicitly.

## Consequences

- `spring-kafka` and Kafka configuration are removed from the services, and event publishing
  moves behind an outbound port with an outbox adapter. That is code work, done through the
  implementation pipeline, before the EVNT session.
- Outbox polling adds latency. The poll interval is set so the alarm still meets the dashboard
  target (p95 ≤ 5 s); the bedside alarm does not go through the outbox.
- One start script launches the embedded PostgreSQL, the migrations and then the services; the
  success-bar command uses it.

## Revisit when

Volume needs a broker or a search index. Then an adapter is added behind the same ports.
