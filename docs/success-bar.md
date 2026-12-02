# Success bar

The project works only if every figure below is measured by one command and meets its target.
Everything runs on a single desktop with no internet, no GPU and no Docker, using only synthetic
data. No real patients and no real health data are used at any point.

Revised: 2026-12-02, after reviewer feedback (hand-written detection, measurable targets,
provable fail-safe).

## The scenario

1. A synthetic video clip (procedurally generated face, see
   [detection-algorithm.md](detection-algorithm.md#synthetic-test-video)) is fed to the patient
   station in place of a live webcam.
2. The station's own detector (hand-written, no model) recognises a double blink.
3. The bedside screen shows the alarm, and the event service raises `HELP_REQUESTED`.
4. The caregiver dashboard, polling every 3 seconds, shows the alarm.
5. The caregiver confirms it, and the history service records `AlarmConfirmed`.

## Targets

### Detection and latency (benchmark over the synthetic set)

| Metric | Target |
|---|---|
| End of gesture to bedside alarm | p95 ≤ 1.5 s |
| End of gesture to caregiver dashboard | p95 ≤ 5 s |
| False alarms | ≤ 0.1 per hour, over ≥ 10 h of negative clips |
| Detection rate, normal light | ≥ 95% of positive clips |
| Detection rate, −60% brightness plus sensor noise | ≥ 85% of positive clips |
| Head drift | detects with up to 40 px displacement at 20 px/s (320×240 frames) |
| Light too poor to see | `CANNOT_SEE` shown within ≤ 2 s; the station never stays silent |

### Fail-safe (fault-injection suite, see [fail-safe.md](fail-safe.md))

| Injected fault | Target |
|---|---|
| Detector process killed | `SYSTEM_FAULT` alarm within ≤ 3 s |
| Frame source frozen (same frame repeated) | `SYSTEM_FAULT` alarm within ≤ 3 s |
| Audio device removed or failing | `SYSTEM_FAULT` visible on bedside and dashboard within ≤ 3 s |
| Watchdog process killed | dashboard shows `BEDSIDE OFFLINE` within ≤ 10 s |

### Functional

- Confirming the alarm twice produces one audit record and two `200` responses.
- A token without the right permission is refused with 401 or 403 at every step.

## How it is checked

One command runs the detection benchmark, the fault-injection suite and the Playwright scenario
against the local web app, prints every measured figure next to its target, and exits non-zero
if any target is missed. Green unit and BDD tests alone are not proof that the product works.

## Status

| Piece | State |
|---|---|
| Per-service architecture and integration tests (8 services) | passing, no Docker needed |
| Backend controllers behind the scenario | stubs, not yet implemented |
| Synthetic video generator | not yet built |
| Detector and benchmark | not yet built |
| Watchdog and fault-injection suite | not yet built |
| Local web app and the Playwright scenario | not yet built |

## Not covered

Real patients, real health data, any trained or pretrained model, any language model or
cloud voice service. Accuracy on real faces is not claimed: the figures hold for the synthetic
set, whose parameters are published with the results.
