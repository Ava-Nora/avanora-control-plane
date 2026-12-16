# avanora-control-plane

Tenant, entitlement, agent registry, admin APIs

## Architecture

This repository is a **deployment unit** of the Ava-Nora Platform.

- Blueprint: **ACCEPTED** 2026-12-16 — see `avanora-docs`
- Encryption product: **NoraSeal** (not legacy hop crypto)
- Control loop: LLM proposes → OPA decides → Execution Gateway enforces → Guardrails inspect

Deployment unit key: `control-plane`

## Status

| Item | Value |
|------|--------|
| Phase | See docs roadmap Phase 1–8 |
| Confidential plaintext | Never in this service unless it is the confidential-runtime TEE path |
| Tenancy | Org → user env / org-shared env per blueprint |

## Related repos

- `avanora-docs` — authoritative architecture package
- Sibling services under `Ava-Nora/avanora-*`

## Local

```bash
git clone git@github.com-avanora:Ava-Nora/avanora-control-plane.git
```

## Developer session

Start here: [SESSION.md](SESSION.md) · [AGENTS.md](AGENTS.md)
