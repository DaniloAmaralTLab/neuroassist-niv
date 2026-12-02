# ADR-006 — Everything runs on one desktop and its local network

> **Date:** 2026-07-27. **Rewritten:** 2026-12-02.
> **Status:** accepted (rewritten). The earlier "hybrid edge + cloud / multi-tenant SaaS" decision
> is withdrawn.

## Context

The earlier version chose a hybrid edge + cloud architecture. The project must run on one
desktop with no internet, no GPU and no Docker.

## Decision

The patient station, all backend services and PostgreSQL run on one desktop. The caregiver
dashboard is a web page served by that desktop and opened in a browser on the same machine or on
a device on the same local network. Nothing reaches the internet. Runtime details:
[docs/desktop-runtime.md](../../docs/desktop-runtime.md).

## Consequences

- No cloud deployment, no cloud service and no internet push channel is part of the project.
- Multi-tenancy (ADR-003) stays in the data model but is exercised with synthetic tenants only.
