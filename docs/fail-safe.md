# Fail-safe

Status: design, not yet built. Date: 2026-12-02.

How the system proves it still raises an alarm when the camera freezes, a process dies or the
speaker fails. Targets: [success-bar.md](success-bar.md).

## Principle: dead man's switch

The system raises an alarm when a sign of life **stops**, not when an error message arrives. A
crashed component sends no error, so error messages alone cannot be trusted.

## Layers

| Layer | Watches | Raises | Within |
|---|---|---|---|
| Detector (station Web Worker) | its own frames and image quality | `CANNOT_SEE` | ≤ 2 s |
| Watchdog (`edge-service`, a separate process) | detector heartbeat | `SYSTEM_FAULT` | ≤ 3 s |
| Caregiver dashboard (its own check, in the browser) | last heartbeat seen by the backend | `BEDSIDE OFFLINE` | ≤ 10 s |

### Heartbeat

Every 500 ms the detector sends to `edge-service`: a sequence number, the frame counter, a
hash of the last frame and the audio self-test result.

### Watchdog rules

- No heartbeat for 2 s → the detector or station page died → `SYSTEM_FAULT`.
- Frame counter advancing but the hash unchanged for 2 s → the camera froze → `SYSTEM_FAULT`.
- Frame counter not advancing → the frame source stopped → `SYSTEM_FAULT`.
- Audio self-test failing → `SYSTEM_FAULT`.

`SYSTEM_FAULT` goes through the same alarm path as `HELP_REQUESTED`, so the caregiver must
confirm it.

### Dashboard rule

The dashboard shows the time of the last heartbeat for each bed. If it is older than 10 s, or
the dashboard cannot reach the backend, the bed turns red with `BEDSIDE OFFLINE`. This covers the
case where the watchdog itself is dead.

## Alarm channels

An alarm is never carried by one channel only: bedside screen (full-screen flash), caregiver
dashboard, and sound. A sound failure is therefore itself visible. Audio goes through a port
whose test adapter is a fake sink that can be told to fail, so tests need no sound device.

## Proof: fault-injection suite

Automated tests, run by the success-bar command, inject each fault during the scenario and
assert the alarm appears within its target:

1. Kill the detector worker or station page process.
2. Freeze the frame source (repeat the last frame).
3. Stop the frame source.
4. Make the fake audio sink fail.
5. Kill the `edge-service` process (expects `BEDSIDE OFFLINE` on the dashboard).

Each test prints the measured time to alarm next to its target.
