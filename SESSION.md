# SESSION — avanora-control-plane

**Active phase:** Phase 1 — SaaS Control Plane Foundation  
**Repo:** `avanora-control-plane`  
**Deployment unit:** `control-plane`  
**Canonical plan:** `avanora-docs` → `docs/sessions/PHASE-1.md`

## Mission (this repo)

Tenant hierarchy, entitlements, and admin APIs over Postgres — configuration/metadata only, never customer plaintext.

## Phase 1 deliverables

- Org → BU → Team → User models + Flyway migrations, PostgreSQL RLS
- Tenant/admin CRUD APIs with JWT roles + OPA checks
- Entitlement / subscription feature flags (deny when missing)
- Platform admin APIs under `/api/v1/platform/`
- Agent registry **metadata** stubs only (no execute)

## APIs / contracts to stub first

- `/tenants`, `/teams`, `/users`
- Entitlements / licensing stubs
- Admin org overview APIs consumed by admin panel later

## Do not build here in Phase 1

- UserEnvironment operator / K8s (Phase 2)
- Agent execute, RAG chunks, MCP tool invoke, TEE/key-release
- Storing prompt or document plaintext

## Platform constraints

- Blueprint ACCEPTED 2026-12-16 — follow `avanora-docs`, not legacy hop/Veil.
- Encryption product: **NoraSeal** (Phase 6). This control-plane service must not store/decrypt prompt plaintext.
- Control loop: LLM proposes → OPA decides → gateway enforces → guardrails inspect.
- Tenancy: Organization → Business Unit → Team → User. Verify JWT claims; never trust client-only tenant IDs.
- Stack: ADR-005 — Java 21, Spring Boot, Spring Security OAuth2 Resource Server, Spring Data JPA, PostgreSQL 16+, Flyway, RLS, Redis, OpenAPI. Do not extend FastAPI control-plane stubs as production.

## Sibling Phase 1 repos

| Repo | Role |
|------|------|
| avanora-docs | Architecture + session source of truth |
| avanora-gateway | APISIX edge |
| avanora-identity-service | Keycloak / SCIM |
| avanora-control-plane | Tenant / entitlement / admin APIs |
| avanora-security-service | OPA / audit |
| avanora-packages | Shared libraries (when created) |

## Before you write code

1. Read `AGENTS.md` in this repo.
2. Skim `avanora-docs/docs/sessions/PHASE-1.md`.
3. Keep PRs scoped to Phase 1 acceptance for `control-plane` only.
