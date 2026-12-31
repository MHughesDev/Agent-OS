# Integration and portability

The image must remain useful to an independent host author who has no access to the original deployment. No proprietary management plane, centralized account, model vendor, internet service, enterprise directory or mandatory telemetry endpoint is required. A local offline controller can implement all required roles. A fleet can distribute them across services.

## Replaceable roles

| Role | Inputs | Outputs | Replaceability test |
| --- | --- | --- | --- |
| Publisher | Reviewed image inputs and profile definitions | Signed release statements, disks, notices and evidence | An independent build can be verified against declared inputs using a separately configured trust root |
| Host controller | Placement request, image constraints, agent authorization and resource ceiling | Durable identity, exclusive lease, authenticated guest channel, fencing, usage and disposal receipt | An independent controller can run the same disk with no guest changes |
| Orchestrator | Authorized work, budget and desired execution target | Run ID, grant constraints, evidence policy, task verdict | A local scheduler and remote fleet can submit equivalent work without changes to the protocol |
| Agent runtime | Capability descriptors, observations and remaining budget | Bounded operations, continuation reads, stop or handoff request | A deterministic driver and two different model adapters can use the same operation descriptions |
| Artifact store | Immutable bytes, scope, retention and access policy | Digest, opaque reference, integrity and deletion receipts | Local encrypted storage and remote object storage yield equivalent authorization behavior |
| Backend provider | Hardware or hypervisor capabilities and evidence of isolation | Device handles, compatible launch profile, liveness and reset status | A missing optional backend produces a clear capability refusal |

A single implementation can fill multiple roles. It must still authenticate the actor, isolate process privileges, preserve separate records for authorization and execution, and demonstrate where durable fencing survives guest loss.

## Integration sequence

1. **Discover.** Read the [release statement](IMAGE.md), check the trust policy, enumerate supported architectures and ask the backend for real capabilities. Resolve one digest. Keep display labels separate from stable IDs.
2. **Plan.** Select an allowed workload profile with explicit fixture, network, device, resource, evidence and retention limits. Validate combinations and return an explainable eligibility result before reservation.
3. **Allocate.** Reserve a fresh machine, persist the run mapping and prepare boot identity material. Keep the control path separate from workload networking.
4. **Negotiate.** Complete boot, authenticate both endpoints, intersect protocol versions and requested capabilities, then bind the exclusive lease. The [protocol](PROTOCOL.md) defines refusals and replay behavior.
5. **Operate.** Present only negotiated, authorized operations to the agent. Translate tool calls to typed requests. Record the request digest and operation ID before dispatch. Reconcile dropped responses before considering another attempt.
6. **Collect.** Retrieve a compact verdict, selectively fetch supporting evidence and verify artifact digests. Treat every workload-controlled byte as untrusted content.
7. **Close.** Stop workloads, record evidence disposition, revoke the lease, destroy mutable state and verify the cleanup receipt. Keep a bounded reconciliation record if any step remains unknown.

### Example deployments

**Local, offline CI.** A workstation controller reads a disk from an approved mirror, uses a local machine identity and serves preverified packages. A deterministic test agent consumes compact results. An offline clock and update process must still satisfy freshness checks. No model or remote collector is needed.

**Shared fleet.** The orchestrator issues a scoped placement request. A host broker validates the binding, owns the machine, makes an outbound connection if required and supplies the guest channel. The artifact store checks every read. Independent hosts never share writable layers, lease authorities or guest keys.

**Remote reasoning, local execution.** The agent runtime can operate on another machine and use its own model provider. It asks for a named test profile and receives only authorized summaries. Neither a repository, full transcript nor raw screenshot automatically leaves the execution environment. A policy denial ends that transfer without inventing a passing verdict.

## Backend contract

An adapter reports backend ID and version, CPU architecture and features, firmware class, disk and network models, transport, clock behavior, resource enforcement, identity bootstrap, supported isolation level, reset semantics, supported device classes and evidence of host cleanup. Treat declared capabilities as candidates until verified on the actual machine.

| Target profile | Design intent | Required qualification |
| --- | --- | --- |
| Linux x86_64 accelerated VM | Initial reference using QEMU/KVM, UEFI and virtio | Secure boot policy, virtual serial or vsock, block integrity, CPU and memory limits, host-level network restriction, revocation, destruction |
| Other x86_64 hypervisors | Native virtualization APIs through independent adapters | Virtual device equivalents, authenticated control transport, disk conversion identity, pause and clock behavior, firmware trust and isolation parity |
| AArch64 virtual machine | Separately built and signed native disk | Firmware, page size, CPU feature profile, native tools, driver and runtime compatibility, same negative suite |
| Software emulation | Compatibility investigation on uncommon hosts | Label emulated architecture, qualify isolation and timing separately. Never claim native performance or device fidelity |
| Hardware accelerator | Optional, explicit GPU or compute profile | Supported driver/runtime pairing, assignment isolation, memory cleanup and reset verification between runs |
| Physical or embedded target | Future adapter behind an external controller | Verified boot, provisioning, hard stop, exclusive tenancy, secret erasure and reimage evidence equivalent to a disposable VM |

A backend may implement a subset. If it cannot enforce a required control, report unsupported. Prefer healthy failure over silent emulation or automatic migration to another architecture. A different guest OS, a process sandbox on the host or an OCI image alone cannot be labeled an Agent OS boot.

## Certification and evolution

A support statement identifies the publisher, disk digest, architecture, firmware, engine and driver versions, host class, profile, transport, protocol, isolation assumptions, conformance revision and date. Publish exclusions, known limits, measured [performance](OPERATIONS.md) and evidence of at least one negative case for each privileged feature. Support is scoped to that combination. Invalidate or requalify affected rows when a controlling component changes.

Publish protocol and evidence specifications before relying on a private adapter. Keep an implementation-neutral corpus of valid and invalid transcripts, workload fixtures, expected decisions and failure traces in future releases. Require two independently developed controllers to agree on authority decisions, terminal outcomes, paging and cleanup before claiming interoperability. Permitted differences include opaque IDs, timestamps and host-specific dimensions. A divergent permission or action count blocks the claim.

Adapters may add namespaced, optional operations only after explicit negotiation and capability review. An extension declares owner, version, effects, schema, required privilege, limits, failure semantics and fallback when absent. It cannot replace a mandatory operation, relax fencing, make a human login available or reinterpret existing receipts. Upstream broadly useful semantics before making them essential to an application.
