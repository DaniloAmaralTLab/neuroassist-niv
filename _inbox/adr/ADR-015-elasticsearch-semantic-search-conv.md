# ADR-015 — CONV navigates a caregiver-written tree; no search engine

> **Date:** 2026-08-31. **Rewritten:** 2026-12-02.
> **Status:** accepted (rewritten). The earlier decision (Elasticsearch with vector search) is
> withdrawn.

## Context

The earlier version used Elasticsearch kNN search over embeddings to find the tree node closest
to a captured intent. Embeddings come from a model, and Elasticsearch cannot run on the desktop
without Docker. Neither is needed: the patient navigates the tree by scanning, not by free intent.

## Decision

The speech tree is plain data in PostgreSQL: categories and phrases written by the caregiver.
The patient station scans the options and a double blink selects one. Lookups are plain SQL.
No embeddings, no semantic search, no Elasticsearch.

## Consequences

- CONV has no outside dependency.
- Tree quality depends on the caregiver; that is intended, the caregiver knows the patient.
