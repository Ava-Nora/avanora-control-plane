## Change and scope

Describe the change, current phase, linked issue or ADR, affected consumers and rollback plan.

## Review checklist

Check only verified items. Explain each N/A or deferred item with its phase. Use synthetic data only.

- [ ] Scope matches SESSION.md, AGENTS.md and accepted architecture. APIs, migrations and consumers remain compatible.
- [ ] Verified identity, membership, entitlements and deny-by-default OPA checks cover malformed inputs, spoofed headers, invalid tokens and stale roles.
- [ ] ABC and XYZ fixtures prove allowed access and cross-tenant denial without side effects. Same-organization users remain isolated across SQL/RLS, pools, caches, files, pods and vectors.
- [ ] No secrets or plaintext in logs, errors, traces or control plane. Encryption, attestation, tampered images, GPU downgrade and test-adapter rejection covered where applicable.
- [ ] Model routing, token limits, prompt injection, retrieval ACLs, streaming DLP and tool poisoning tested. MCP validates delegation, approvals, arguments and destinations including SSRF.
- [ ] Bounded retries, duplicate events, transactions, capacity, outages, restore and rollback covered. Dependencies and workflow permissions reviewed.

## Evidence

Link docs/reviews/<service-name>-review.md or equivalent evidence. List exact commands and outcomes for build, lint, unit, contract, integration and security checks. Record skipped tests, unavailable hardware, unresolved findings, owners and readiness. Never mark unexecuted checks as passed.

## Independent review

Resolve findings and request a fresh human review after changes. Record severity, location, impact, correction and regression test for defects. A checkbox or Copilot comment cannot approve this PR. Do not merge without independent approval of the latest changes.
