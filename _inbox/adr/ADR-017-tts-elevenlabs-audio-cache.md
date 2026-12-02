# ADR-017 — Phrases are shown as text and can play a prerecorded audio file; no TTS service

> **Date:** 2026-08-31. **Rewritten:** 2026-12-02.
> **Status:** accepted (rewritten). The earlier decision (voice synthesis via ElevenLabs) is
> withdrawn.

## Context

The earlier version synthesized each phrase in the patient's voice with ElevenLabs, a cloud
service the desktop cannot reach.

## Decision

A selected phrase is shown in large text on the bedside screen and, if the caregiver attached
one, plays a prerecorded audio file stored on the desktop's file system. The caregiver can record
or upload that file. No speech synthesis service, cloud or local, is used.

## Consequences

- Audio goes through an output port; tests use a fake sink that can be told to fail, so the
  fail-safe covers a broken speaker (see [docs/fail-safe.md](../../docs/fail-safe.md)).
- The part of ADR-013 that this ADR superseded stays superseded: CONV stores a reference to the
  audio file, not the binary.
