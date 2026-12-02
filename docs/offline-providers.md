# Decision: no cloud providers; local inputs run as fakes

Status: accepted, revisable. Date: 2026-11-22. Revised: 2026-12-02.

## Context

The project must run on one desktop with no internet, no GPU and no Docker (see
[success-bar.md](success-bar.md)). The original architecture used a language model (TRN
proposed conversation content) and a cloud text-to-speech vendor (TRN synthesized audio). The
reviewer ruled both out: a language model doing the work is not eligible, and the desktop has no
internet. Faking them is not enough, because the design would still rely on them.

## Decision

- **Language model and cloud text-to-speech are removed**, not faked. The conversation tree
  (CONV) is written by the caregiver by hand. Phrases are shown as text on the bedside screen
  and can play a prerecorded audio file.
- The TRN module (AI-assisted authoring) is out of scope.
- The remaining outside inputs sit behind a port, with a local default adapter:

| Dependency | Port owner | Default adapter | What it does |
|---|---|---|---|
| Camera | station, EDGE | `SyntheticVideoAdapter` | Plays a procedurally generated clip (see [detection-algorithm.md](detection-algorithm.md#synthetic-test-video)). A live-webcam adapter exists for demos but is never needed to pass the success bar. |
| Audio output | station | `FakeAudioSink` in tests | Records what would play; can be told to fail so the fail-safe is tested (see [fail-safe.md](fail-safe.md)). |
| Search index | EVNT, HIST | PostgreSQL queries | Plain SQL on the local database. No Elasticsearch is started. |
| Phone push, SMS, voice call | EVNT | `RecordingNotificationAdapter` | Records each escalation attempt; can be told to fail or time out. No vendor, no internet (see [caregiver-alerts.md](caregiver-alerts.md)). |

## Rules

- No real patient data and no real keys are ever committed. All test data is synthetic.
- A fake must fail the same ways the real input does (frozen frames, stopped stream, device
  error), or tests would prove nothing about the failure paths.

## Revisit when

A search index is needed for volume. Switching means adding an adapter, not changing services.
