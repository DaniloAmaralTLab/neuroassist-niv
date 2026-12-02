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
| PostgreSQL 15+ | native install | The only data store. |
| Backend services, gateway, registry | plain JVM processes, one start script | Eureka runs locally; services can also use fixed `localhost` URLs. |
| Patient station and caregiver web app | static files served by the gateway | Opened in a browser on the desktop or on the local network. |
| Events between services | **transactional outbox in PostgreSQL** | Replaces Kafka. A producer writes the event in the same transaction as its change; consumers poll the outbox table. |
| Search | plain SQL | Replaces Elasticsearch. |
| Integration tests | local PostgreSQL | Already supported without Docker (see README). |

Removed: Kafka, Elasticsearch, Docker as a requirement, any cloud service.

## Consequences

- `spring-kafka` and Kafka configuration are removed from the services, and event publishing
  moves behind an outbound port with an outbox adapter. That is code work, done through the
  implementation pipeline, before the EVNT session.
- Outbox polling adds latency. The poll interval is set so the alarm still meets the dashboard
  target (p95 ≤ 5 s); the bedside alarm does not go through the outbox.
- One start script launches everything; the success-bar command uses it.

## Revisit when

Volume needs a broker or a search index. Then an adapter is added behind the same ports.
