# Architecture and decisions

Agent OS turns a bounded job into isolated processes and verifiable observations. The external runtime decides what to attempt. The machine controller decides where to run it. The guest decides whether each requested operation is possible and permitted inside its current lease.

**Design status.** The decisions below are recommended baselines for a future implementation. “Must” denotes an acceptance requirement. Default numbers are proposed starting profiles to validate before release.

## A complete run

1. An application chooses the catalog entry for `agent-os`, a resource profile and a workload digest. It obtains authority for an agent to run a particular task. Authorization can be entirely machine-driven under previously approved policy.
2. The machine controller checks capacity, admission policy and release metadata, reserves the device, prepares a fresh disk and boots it. It verifies a boot-bound service identity before sending job data.
3. The controller delivers a constrained grant. The guest intersects that grant with its image policy and measured capabilities. It reports the effective limits and denied optional features.
4. The agent receives a small operation catalog through the runtime. It requests a workspace, pins tools, starts isolated services, runs tests and retrieves selected evidence. All operations arrive through the controller.
5. The guest accounts for local resources. The controller records machine use. The runtime accounts for model use. Each reports its own measurements against a shared run ID. A consumer must avoid charging twice for a guest metric already covered by a VM reservation.
6. The guest seals the result. The controller acknowledges transferred evidence, terminates the lease, destroys mutable state and records disposal. The runtime reconciles outstanding operations and determines the business outcome.

## Ownership and trust

| Authority | Owns | Boundary |
| --- | --- | --- |
| Agent OS release publisher | Source inputs, image assembly, signed release metadata, profile definitions, revocation notices | Cannot grant a machine, select a tenant or start a job |
| Host controller | OS catalog, local engines, host hardware, placement, capacity, machine identity, occupancy, lease and monotonic fence, eventual disposal | Cannot silently expand a consumer's grant or substitute another image |
| Orchestrator and agent runtime | Business and agent identity, run purpose, permissions, policy review, provider selection, models, context, billing and result retention | Cannot bypass the controller or direct the guest supervisor through user text |
| Guest supervisor | Boot identity, effective capability catalog, workload isolation, local operation journal, result assembly and cleanup | No provider session, host management, business credentials or cross-run memory |
| Job and child processes | Files and services explicitly assigned to this run | Untrusted even after a successful test or signed build |

The [controller interface](PORTABILITY.md) can be supplied by a desktop engine, remote scheduler, CI runner or other independent host. A host may maintain a local service with an optional outbound connector to a customer-controlled endpoint. The guest requires no inbound network route, internet listener or access to the management API. The upper scheduling and model interfaces belong to each integration. The [guest protocol](PROTOCOL.md) belongs here. Do not tunnel an arbitrary guest command through a machine lifecycle operation.

A conforming controller provides authenticated boot, exclusive leases, durable fencing, grant reduction, evidence storage and disposal proof. It must pass the controller conformance cases. No dependency on a particular cloud, database, UI, MCP implementation or identity vendor enters the image.

## Design decisions

| Decision | Recommendation and reason | Consequence and reconsideration trigger |
| --- | --- | --- |
| AOS-D01 · Operating system | Use a maintained Linux LTS kernel, minimal distribution userspace from a pinned Debian stable snapshot and a verified read-only root. This supplies established drivers and package tooling. | Track kernel and distribution security independently. Revisit the base if reproducibility, licensing review or necessary device support fails. |
| AOS-D02 · Execution boundary | One fresh VM per exclusive agent run. Use rootless OCI containers for build, services and test steps within it. | The VM separates unrelated workloads. Containers share the guest kernel. Reuse only immutable verified content. Measure boot cost before considering clean, never-assigned warm capacity. |
| AOS-D03 · Agent interface | Use bounded typed operations, stable result codes and lazy evidence reads. Keep model inference and tool presentation in the consumer. | No natural-language parser or model dependency in the control path. MCP or a provider adapter can expose the same catalog without becoming a guest privilege. |
| AOS-D04 · Supervision | Prefer a small Rust supervisor, a distribution-supported init and a maintained OCI runtime such as rootless runc. Separate privileged setup from unprivileged request parsing and workload control. | Review dependencies, syscall profiles, process boundaries, minimum kernel features and licenses before pinning. No guest-wide container daemon socket for jobs. |
| AOS-D05 · State | Keep a bounded transactional journal on an encrypted run disk, with durable controller receipts outside the guest. Evaluate SQLite for a single-writer local journal. | A lost VM may leave an unknown operation. No automatic action replay from snapshots. The controller retains the cross-boot decision. |
| AOS-D06 · Delivery | Distribute an independently signed disk and metadata. Import by digest using an engine adapter. Pin interfaces and test compatibility at both boundaries. | No source vendoring, copied host drivers or bundled guest binary in a client SDK. Changing a host engine alone still needs compatibility evidence. |
| AOS-D07 · Headless lifecycle | No user accounts for interactive access, desktop, login shell, recovery console, manual package prompt or human approval inside the OS. | A test may create an isolated display for an application under automation. It conveys no desktop ownership or takeover right. Debug by reproducing with scoped diagnostics in a fresh guest. |

## Composition inside the guest

**Boot verifier and init** establish root integrity and volatile identity. **Control transport** authenticates only the assigned broker, bounds decoding and applies backpressure. **Policy evaluator** resolves the immutable grant against supported profiles. **Supervisor** records operations, fences stale requests and owns termination. **Sandbox launcher** receives a reduced launch description and returns opaque process handles. **Package resolver** mounts verified content into disposable workspaces. **Evidence collector** normalizes observations, masks sensitive fields, applies size limits and exports authorized artifacts. Components can share a process only after a review proves the shared privileges are necessary.

The privileged helper accepts a small set of predefined operations on already resolved handles. It never interprets repository text, model output, user-supplied host paths or arbitrary launch flags. Loss of the policy evaluator, journal or launcher stops new work. A reserved control path remains available for revocation and cleanup.

## Configuration contract

The effective profile is derived once at admission and rechecked on renewal, revocation and each effect. No downward layer can broaden an upstream limit.

| Layer, strongest first | Typical settings | Rule |
| --- | --- | --- |
| Image and protocol | Mandatory isolation, absence of human login, supported encodings, maximum frame size | Cannot be relaxed by runtime configuration |
| Controller and host | Eligible image digests, engine capabilities, placement, time source, CPU, memory, storage and permitted devices | Actual availability caps advertised settings |
| Consumer and binding | Tenant scope, data class, package provenance, network allowlist, retention, enterprise controls, spend | Intersect with host constraints. A missing required policy denies admission |
| Run and agent | Workload digest, test matrix, deadlines, evidence detail, resource reservation and optional devices | Request a subset. Reject unmet requirements before launch |
| Step | Working directory handle, executable arguments, fixture references, time and byte limits | May narrow a run. A repository file cannot become policy |

For ceilings use the smallest value. For required assurance use the strongest requirement. For allowed sets take their intersection. Denial always wins. If a lower bound exceeds a ceiling, a required feature is absent or a security-relevant field is unknown, return a typed refusal. Show the constraining layer and safe reason without other tenants' settings. Keep a digest of every input policy version and the effective profile in receipts. Tightening can revoke active work. Relaxation requires fresh authorization and a new run.

**Example.** A host with 8 CPUs permits 4 for the binding. The run asks for 2 and requires a GPU. If no eligible GPU is present, reject the run before staging project files. A separately authorized CPU-only profile may run later. Its result cannot be reported as hardware validation.

## Selecting a test environment

Preserve the [small offline environment](ENVIRONMENTS.md) for constrained work. The [full reference journey](OFFLINE_JOURNEY.md) needs a separately selected profile because its concurrent services, browser, independent checker and coordinator exceed the four-step limit. Serializing those roles would remove the concurrency being tested. Raising every guest’s default would reserve unused resources. Instead, advertise the larger option independently and refuse it before staging input on smaller hosts. Qualify both using the [controller](CONTROLLER_CONTRACT.md) and [operating trials](QUALIFICATION.md). Withdraw either profile independently without rewriting prior receipts.

## Compatibility and change

Version the disk release, guest protocol, profile schema and evidence format independently. A change to lease semantics, privilege, required fields, result interpretation or defaults that expands access requires a new protocol major or a negotiated new profile with explicit admission. A capability absent from the negotiated set is unavailable. For migration, publish the compatibility matrix first, qualify the controller against both generations, canary the new digest and retire the old one only after draining in-flight runs. Roll back by selecting an allowed earlier release for new machines. Revoked images stay revoked.

See [image admission](IMAGE.md), [security boundaries](SECURITY.md) and [release procedures](OPERATIONS.md).
