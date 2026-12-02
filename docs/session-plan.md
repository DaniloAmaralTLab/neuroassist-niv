# Session plan

How the implementation layer is split into coding sessions. Each session is one module (or
one slice), ends with passing tests and a commit, and can be explained on its own.
Status: proposed, revisable. Date: 2026-11-22. Revised: 2026-12-02 (detector, synthetic video and
fail-safe added; TRN removed).

Rule for every session: the controllers are stubs today, so a session is done only when its
real behaviour is covered by a test, not when the generated BDD is green.

## Order

The hard core (detection and fail-safe) and the alarm path come first, because the success bar
(see [success-bar.md](success-bar.md)) needs them and they matter most to the patient.

| # | Session | Delivers | Needs |
|---|---|---|---|
| 1 | SYN | Synthetic video generator with ground truth | -- |
| 2 | DET | Hand-written detector and its benchmark ([detection-algorithm.md](detection-algorithm.md)) | SYN |
| 3 | ACS | Login, tokens, JWKS, permissions | Fixes INT-GWY-001/002 (issuer and JWKS) |
| 4 | PAT | Patients, commands, caregiver links | ACS |
| 5 | EDGE | Station pairing, heartbeat intake, watchdog ([fail-safe.md](fail-safe.md)) | ACS, DET |
| 6 | GEST | Gesture and detector-version registry | EDGE |
| 7 | EVNT | `HELP_REQUESTED` and `SYSTEM_FAULT` alarms, confirm, lapse notice | GEST, PAT |
| 8 | HIST | Audit trail (`AlarmConfirmed` and others) | EVNT |
| 9 | GWY | One entry point, JWT check, tenant strip | ACS, EDGE JWKS |
| 10 | DASH | Caregiver screen, polling every 3 s, `BEDSIDE OFFLINE` check | EVNT, HIST |
| 11 | E2E | Playwright scenario, fault-injection suite, one success-bar command | Sessions 1 to 10 |
| 12 | CONV | Caregiver-written conversation tree, text and prerecorded audio | PAT |

Sessions 1 to 11 are the minimum for the success bar. Session 12 is extra and can be cut without
breaking it. TRN (AI-assisted authoring) is out of scope (see
[offline-providers.md](offline-providers.md)).

SYN and DET are frontend/tooling work outside the backend modules, so they are tracked here
rather than as `<MODULE>-NNN` issues until their issues are written.

## Before session 1

- Regenerate the V1 migrations into their Flyway blocks (INT-MIG-001..004).
- Decide the Patient-Mode host (G1).
- Replace Kafka with a PostgreSQL outbox and drop Elasticsearch ([desktop-runtime.md](desktop-runtime.md)).
- Rewrite EVNT-018 and EVNT-021 for the recording notification fake ([caregiver-alerts.md](caregiver-alerts.md)).
- Install the frontend dependencies so the Angular and Playwright gates can run.

## Each session

1. Read the module's issues in `docs/architecture/backend/issues/`.
2. Replace the controller stubs with real logic, one issue at a time.
3. Run the service's architecture and integration tests (see the README for running them without Docker).
4. Commit and push when green.
