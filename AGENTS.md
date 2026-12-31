# Contributor guide

Read [the overview](README.md), [architecture decisions](docs/ARCHITECTURE.md), [roadmap](ROADMAP.md) and [acceptance criteria](docs/CONFORMANCE.md) before changing this repository.

## Current scope

This is a documentation baseline. Planning changes stay in Markdown. A future request to implement a named work package must identify its dependencies and verification scope. Never count a design, mock or example as working support. Do not introduce source, manifests, lockfiles, workflows, downloads, release artifacts or service connections as side effects of documentation work.

## Ownership

- Agent OS defines the guest image, local supervision, workloads, execution protocol, evidence and compatibility requirements.
- The host controller owns operating system distribution through its catalog, machine engines, placement, lifecycle, ownership and fencing. Keep host-specific code there. Other controllers must independently satisfy the same contract.
- The orchestrator and agent runtime own agent identity, scheduling of reasoning, provider connections, prompts, approvals, business state, data release and cost policy. Keep model keys, provider SDKs and human interfaces outside the guest.
- Do not copy companion repositories, link their private implementation packages or require a vendor account.

## Before handoff

1. Identify the affected actor, trust boundary, stable identifiers, configuration precedence and failure behavior. Amend the owning document and its acceptance cases together.
2. For a changed boundary, record the decision, alternatives, compatibility, migration, rollback and evidence required. Coordinate changes to published contracts with consumers. Avoid claiming changes in another repository without verification.
3. Check local Markdown links and fragments, table column counts, heading hierarchy, stable case references and whitespace. Review the complete diff and confirm the change stays within the requested scope.
4. For future implementation, include actual test conditions, failures and unknowns. Use synthetic data and local fixtures first. A live provider, credential, paid run, externally accessible service, hardware assignment or destructive operation requires specific authorization.
5. Work on a dedicated branch, keep checks intact and describe the scope, validation and remaining risks in the review. Do not publish a release, change repository settings or imply a license grant through a documentation edit.

Report security issues privately through an authorized channel. Keep logs, personal data, credentials, customer projects and unreviewed binary evidence out of the repository.
