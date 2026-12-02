# ADR-016 — The speech tree is written by the caregiver; no language model

> **Date:** 2026-08-31. **Rewritten:** 2026-12-02.
> **Status:** accepted (rewritten). The earlier decision (an LLM proposing the tree in a
> TRAINING phase) is withdrawn, and the TRN module is out of scope.

## Context

The earlier version had a conversational language model propose categories and phrases. A
language model doing the work is not eligible for this project, and the desktop has no internet.
Replacing it with a fake would leave the design dependent on it.

## Decision

The caregiver creates and edits categories and phrases by hand in the caregiver app (CONV
authoring screens). There is no TRAINING phase and no generated content. The TRN service and the
TRN frontend module are out of scope; their documents are kept only as history.

## Consequences

- No language model, real or fake, is part of the project.
- Session plan: TRN removed (see [docs/session-plan.md](../../docs/session-plan.md)).
