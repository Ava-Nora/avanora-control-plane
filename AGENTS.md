# AGENTS.md — avanora-control-plane

You are contributing to **Ava-Nora**, a confidential multi-tenant enterprise agent platform.

## Current focus: Phase 1 only

Implement **SaaS Control Plane Foundation** work for deployment unit `control-plane`.

Authoritative session: clone/read `Ava-Nora/avanora-docs` → `docs/sessions/PHASE-1.md`.

### This repository

- **Name:** `avanora-control-plane`
- **Unit:** `control-plane`
- **Mission:** Tenant hierarchy, entitlements, and admin APIs over Postgres — configuration/metadata only, never customer plaintext.

### Build

- Org → BU → Team → User models + Flyway migrations, PostgreSQL RLS
- Tenant/admin CRUD APIs with JWT roles + OPA checks
- Entitlement / subscription feature flags (deny when missing)
- Platform admin APIs under `/api/v1/platform/`
- Agent registry **metadata** stubs only (no execute)

### Stub / expose

- `/tenants`, `/teams`, `/users`
- Entitlements / licensing stubs
- Admin org overview APIs consumed by admin panel later

### Explicitly out of scope (refuse / defer)

- UserEnvironment operator / K8s (Phase 2)
- Agent execute, RAG chunks, MCP tool invoke, TEE/key-release
- Storing prompt or document plaintext

### Hard rules

1. Deny-by-default authorization via OPA (security-service) and JWT validation (gateway + services).
2. Never log secrets, tokens, or prompt/attachment plaintext.
3. Do not decrypt NoraSeal payloads in gateway or control-plane services.
4. Do not rename NoraSeal to Veil; do not port legacy hop crypto as E2EE.
5. Production control plane is Java 21 Spring Boot, Spring Security, JPA, Flyway, PostgreSQL RLS, Redis, and OpenAPI (ADR-005). Do not implement this unit as FastAPI.
6. OpenAPI + Problem+JSON errors + Idempotency-Key on creates.
7. If a request requires Phase 2+ features, document as Planned and stop.

### Definition of done (Phase 1 for this unit)

- Code + tests for listed deliverables
- README/SESSION still accurate
- No plaintext customer content paths introduced
