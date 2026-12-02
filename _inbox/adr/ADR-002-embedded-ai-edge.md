# ADR-002 — Gesture detection runs on the patient station, as a hand-written algorithm

> **Date:** 2026-07-27. **Rewritten:** 2026-12-02.
> **Status:** accepted (rewritten). The earlier text ("AI embedded on the edge") is withdrawn.

## Context

Gesture detection must run on the patient's own computer, with no call to any server for
recognition. The earlier version of this ADR framed it as "AI on the edge". The project rules
exclude trained or pretrained models, so that framing no longer holds.

## Decision

Detection runs on the patient station as an algorithm written in this project, on pixels:
normalized cross-correlation tracking, an edge-energy and frame-difference closure signal, and a
timing state machine. No trained or pretrained model and no pretrained vision library is used.
Design: [docs/detection-algorithm.md](../../docs/detection-algorithm.md). Scope:
[docs/gesture-detection-scope.md](../../docs/gesture-detection-scope.md).

## Consequences

- The backend never sees video; GEST is only a registry of gesture types and detector versions.
- Detection quality is measured on synthetic video, not claimed for real faces.
