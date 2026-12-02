# Decision: caregiver alerts stay on the local network; phone push runs as a local fake

Status: accepted, revisable. Date: 2026-12-02.

## Context

The EVNT design escalates an unconfirmed alarm through tiers: Web Push to the caregiver's phone
(VAPID, via a browser vendor's push service), then SMS, then a voice call. All three need the
internet, which the desktop does not have.

## Decision

- **Primary channel:** the caregiver dashboard, served by the desktop on the local network and
  open in a browser on the caregiver's phone or computer. It polls every 3 s, plays an alarm
  sound in the page, and shows `BEDSIDE OFFLINE` when it hears nothing for 10 s
  (see [fail-safe.md](fail-safe.md)).
- **Bedside channel:** full-screen flash and sound on the patient station.
- **Escalation tiers are kept as logic** (who is due, when, idempotency), but the Web Push, SMS
  and voice adapters are replaced by `RecordingNotificationAdapter`, a local fake that records
  each attempt and can be told to fail or time out. Tests assert the right tier is attempted at
  the right time and that failures are recorded.
- No VAPID keys, no push service, no SMS or voice vendor.

## Consequences

- EVNT issues about `WebPushAdapter` and VAPID configuration (EVNT-018, EVNT-021) are rewritten
  to target the recording fake before the EVNT session.
- A real push adapter could be added later behind `EmergencyNotificationPort` without changing
  the domain.
