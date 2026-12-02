# Session plan

How the implementation layer is split into coding sessions. Each session is one module (or
one slice), ends with passing tests and a commit, and can be explained on its own.
Status: proposed, revisable. Date: 2026-11-22. Revised: 2026-12-02 (core first: generator, detector,
benchmark and fail-safe before the scaffolding; TRN removed).

Rule for every session: the controllers are stubs today, so a session is done only when its
real behaviour is covered by a test, not when the generated BDD is green.

## Order

The hard core comes first: the detector and the fail-safe are what the project is judged on, and
the login, tenant and gateway scaffolding already exists. The first ~8 hours (sessions 1 to 4)
build only the core. See [success-bar.md](success-bar.md).

| # | Session | Delivers | Needs |
|---|---|---|---|
| 1 | SYN | Synthetic face-video generator with ground truth | -- |
| 2 | DET | Hand-written detector ([detection-algorithm.md](detection-algorithm.md)) | SYN |
| 3 | BENCH | Benchmark: detection rate, false alarms per hour, latency, `CANNOT_SEE` | SYN, DET |
| 4 | SAFE | Heartbeat, watchdog in EDGE, fault-injection suite ([fail-safe.md](fail-safe.md)) | DET |
| 5 | ACS | Login, tokens, JWKS, permissions on the existing scaffolding | Fixes INT-GWY-001/002 (issuer and JWKS) |
| 6 | PAT | Patients, commands, caregiver links | ACS |
| 7 | EDGE | Station pairing | ACS, SAFE |
| 8 | GEST | Gesture and detector-version registry | EDGE |
| 9 | EVNT | `HELP_REQUESTED` and `SYSTEM_FAULT` alarms, confirm, lapse notice, outbox | GEST, PAT |
| 10 | HIST | Audit trail (`AlarmConfirmed` and others) | EVNT |
| 11 | GWY | One entry point, JWT check, tenant strip | ACS, EDGE JWKS |
| 12 | DASH | Caregiver screen, polling every 3 s, `BEDSIDE OFFLINE` check | EVNT, HIST |
| 13 | E2E | Playwright scenario and the one success-bar command | Sessions 1 to 12 |
| 14 | CONV | Caregiver-written conversation tree, text and prerecorded audio | PAT |

Sessions 1 to 13 are the minimum for the success bar. Session 14 is extra and can be cut without
breaking it. TRN (AI-assisted authoring) is out of scope (see
[offline-providers.md](offline-providers.md)).

Sessions 1 to 4 run without the backend: the fault-injection suite drives the detector and the
watchdog directly and asserts `SYSTEM_FAULT` is raised in time. Session 13 reruns it through the
full alarm path to the dashboard.

SYN, DET and BENCH are frontend/tooling work outside the backend modules, so they are tracked here
rather than as `<MODULE>-NNN` issues until their issues are written.

## Before session 1

- Regenerate the V1 migrations into their Flyway blocks (INT-MIG-001..004).
- Decide the Patient-Mode host (G1).
- Replace Kafka with a PostgreSQL outbox, drop Elasticsearch and add the embedded PostgreSQL
  launcher ([desktop-runtime.md](desktop-runtime.md)). Needed from session 5; sessions 1 to 4 do
  not touch the backend.
- Rewrite EVNT-018 and EVNT-021 for the recording notification fake ([caregiver-alerts.md](caregiver-alerts.md)).
- Install the frontend dependencies so the Angular and Playwright gates can run.

## Each session

1. Read the module's issues in `docs/architecture/backend/issues/`.
2. Replace the controller stubs with real logic, one issue at a time.
3. Run the service's architecture and integration tests (see the README for running them without Docker).
4. Commit and push when green.
