# NeuroAssist NIV

NeuroAssist NIV is a bedside communication and alarm system for people on NIV masks who can no longer speak or use their hands (for example, MND). A webcam watches one eye; a double blink, recognised by a hand-written algorithm with no trained or pretrained model, selects a caregiver-written phrase or raises a help alarm. It runs on one desktop with no internet, using synthetic data only.

## Success bar

The single end-to-end scenario that defines "working" is in [docs/success-bar.md](docs/success-bar.md).
No language model or cloud voice service is used; camera, audio and search run as local adapters: see [docs/offline-providers.md](docs/offline-providers.md).
Gesture detection is a hand-written algorithm on pixels, with no model: see [docs/gesture-detection-scope.md](docs/gesture-detection-scope.md) and [docs/detection-algorithm.md](docs/detection-algorithm.md).
The fail-safe (dead man's switch, fault-injection proof) is in [docs/fail-safe.md](docs/fail-safe.md).
What runs on the desktop (no Kafka, no Elasticsearch, no Docker): [docs/desktop-runtime.md](docs/desktop-runtime.md).
Caregiver alerts and the phone-push fake: [docs/caregiver-alerts.md](docs/caregiver-alerts.md).
Implementation order, one module per session: [docs/session-plan.md](docs/session-plan.md).

## Out of scope

The documents under `docs/architecture/**/trn*` (AI-assisted authoring) and the parts of the EVNT,
CONV and registry specs that mention a language model, ElevenLabs, Elasticsearch, Kafka, Web Push,
SMS or voice calls are history. Where they conflict with the decisions in `docs/*.md` and the
rewritten ADRs in `_inbox/adr/` (002, 006, 015, 016, 017), the decisions win.

## Getting started

This project was bootstrapped by `techlab-architecture /new-project`.

- See `CLAUDE.md` for the full project guide (architecture, modules, conventions).
- See `project-checklist.md` for the development progress.
- Run `/next-phase` to navigate the current state.

## Running integration tests without Docker

Each service's `BaseIntegrationTest` uses Testcontainers by default. On a machine without Docker,
point the tests at a local PostgreSQL instead (use a dedicated, empty database: the test profile
runs with `ddl-auto: create-drop`):

```bash
export TEST_DB_URL=jdbc:postgresql://localhost:5432/neuroassist_test
export TEST_DB_USER=<user> TEST_DB_PASSWORD=<password>
cd backend/services/<service> && gradle integrationTest --offline
```
