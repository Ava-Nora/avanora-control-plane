# avanora-control-plane

Tenant, entitlement, agent registry, admin APIs

## Architecture

This repository is a **deployment unit** of the Ava-Nora Platform.

- Blueprint: **ACCEPTED** 2026-12-16 — see `avanora-docs`
- Encryption product: **NoraSeal**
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

## GitHub Actions (self-hosted runner)

Ava-Nora on GitHub is a **user account**, so runners are registered per repository. There is no organization runner pool.

Workflows use:

```yaml
runs-on: [self-hosted, avanora]
```

A self-hosted runner must be installed on the custom machine with labels `self-hosted` and `avanora`. Do not put runner registration tokens in this repository.

### Register a custom runner

1. Open `https://github.com/Ava-Nora/avanora-control-plane/settings/actions/runners/new`
2. Download the runner package for the machine OS.
3. Configure with the extra label `avanora` (GitHub already adds `self-hosted`):

```bash
./config.sh --url https://github.com/Ava-Nora/avanora-control-plane --token <REGISTRATION_TOKEN> --labels avanora
./run.sh
```

4. Repeat for each repository that should run these workflows.


### CI

Pushes and pull requests run `.github/workflows/ci.yml` on a runner labeled `self-hosted` and `avanora`. If no matching runner is online, the job stays queued.

### Deploy

`.github/workflows/deploy.yml` runs on `workflow_dispatch` and on push to `main`. It uses GitHub Environment `dev`.

This repository has no Helm chart yet. After credential checks, the deploy job fails closed with a clear placeholder message.

Create these GitHub secret **names** on the repository or `dev` environment. Never commit values:

- `KUBECONFIG` — kubeconfig for the target cluster
- `HELM_VALUES` — optional extra Helm values YAML

If runner labels, kubeconfig, kubectl, or Helm are missing, deploy fails closed.

`workflow_dispatch` appears in the Actions UI after this workflow exists on the default branch (`main`). Do not treat a queued job as a successful deploy.
