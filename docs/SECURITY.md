# Security model

The guest executes untrusted software on behalf of a machine identity. Assume model output, source files, dependencies, test fixtures, tool descriptions from projects, network responses and application logs may be misleading. No input becomes trusted through formatting, compression or successful execution.

## Trust assumptions

The first profile trusts the configured publisher roots, the host controller, its hypervisor and the controller's protected identity and clock. A malicious or fully compromised host is outside that profile. Do not claim confidentiality against host administrators or isolation from all hardware side channels. A workload requiring stronger protection needs an independently qualified platform and attestation policy. Self-reported guest measurements do not provide that assurance.

The host may treat even an enrolled guest as compromised. Enforce resource ceilings, egress restrictions, device assignment, evidence validation, terminal deadlines and disposal outside the VM. The controller stores authoritative lease and cleanup state. Treat guest reports of success as observations to verify against independent evidence.

## Identity lifecycle

| Principal | Authentication and authority | Revocation |
| --- | --- | --- |
| Publisher | Pinned release trust roots, role-scoped signing, independent review and current metadata | Withdraw affected digests, distribute signed revocation metadata, rotate compromised authority |
| Controller | Provisioned identity on a private mutually authenticated channel | Block the binding, rotate credentials and stop affected machines independently |
| Guest | Unique boot identity, one-use enrollment and proof of possession bound to the reserved machine and release | End enrollment after binding. Terminate on identity mismatch or uncertain boot continuity |
| Agent runtime | Authenticated workload identity delegated by the orchestrator, externally verified before controller admission | Revoke run and fence its active lease. No autonomous extension |
| Sandbox process | Ephemeral local identity and reduced device, file and service handles | Kill its process group, unmount views, revoke handles and destroy writable storage |
| Evidence reader | Separate scoped authorization to permitted fields and artifacts | Reevaluate every read and invalidate outstanding references on policy change |

Use established TLS implementations following [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html). Bind enrollment to the measured release, expected machine, boot identity, fresh controller challenge and authenticated channel. Do not embed reusable keys in the image or rely on a common default password. The baseline trusts a private per-boot provisioning path controlled by the host. If that path is absent, the host cannot qualify. Where a controller uses OAuth upstream, follow [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) and use audience restrictions and sender-constrained access such as [RFC 8705](https://www.rfc-editor.org/rfc/rfc8705.html). No external identity provider is required for an offline installation.

Credentials expire independently of a run. Rotate them with a bounded overlap and proof of current binding. Verify time and trust chain on reconnect. A new key cannot extend an old grant. If status, clock or authority is uncertain, refuse new actions. A controller-side retry cannot authenticate as a human or another agent.

## Authorization procedure

For every effect and sensitive read, establish the authenticated actor, current binding, target boot, lease generation, run, policy version, operation family, object identity, data class, destination, required isolation, effect class and budget. Check all applicable layers using the [configuration contract](ARCHITECTURE.md). Resolve immutable references before authorizing the actual resource. Recheck the grant immediately before use. A changed resource revision requires a new decision.

- Agent-visible operations can read scoped observations and request bounded workload actions. Discovery itself is authorized.
- Controller-only operations manage grants, termination, sealed results and disposal. The agent cannot change publisher roots, grant itself privileges, choose a new tenant, alter policy, approve itself or obtain management credentials.
- Workload files, environment variables, package metadata and model-generated strings cannot add an operation to the catalog.
- A denial produces a stable reason and safe next action. Hide existence and identifiers of resources outside the authorized scope.
- Human authorization, when required by a consuming application, happens outside the guest. An unresolved request returns a refusal. The OS never waits for keyboard input or opens a temporary login route.

## Threat and control register

| Hazard | Required controls | Observable proof |
| --- | --- | --- |
| Altered or stale image | Signed release, rollback floor, verified root and boot checks | Altered, withdrawn and expired artifacts never become ready |
| Replayed action or concurrent owner | Authenticated binding, nonreusable boot IDs, durable fence and idempotent operation journal | Stale and conflicting requests result in zero new launches |
| Instruction injection through results | Data provenance, escaped bounded fields, typed requests and independent policy checks | Instructions embedded in a log never initiate a tool operation |
| Host or tenant exposure | Separate VM, no host mounts or management sockets, host-enforced networking and reduced guest privileges | Synthetic host and second-tenant fixtures remain inaccessible |
| Untrusted package or contaminated cache | Source mapping, immutable digests, scoped caches, isolated scripts and revocation checks | Unexpected dependency fails admission and no poisoned layer is promoted |
| Resource starvation | Pre-reservation, cgroups, control headroom, I/O and stream quotas, host watchdog | Revocation remains effective while a workload hits its limits |
| Data escaping through logs or files | Field classification, destination policy, scrubbed excerpts, separate artifact authorization and export limits | Seeded canaries absent from unauthorized output, telemetry and caches |
| Stale state after restore or pause | Prohibit assigned snapshots and suspend-to-disk, require live authority revalidation, external fence and fresh boot for recovery | A prior machine identity cannot resume effects after revocation |
| Device residue | Exclusive assignment, driver qualification, verified reset and quarantine on uncertainty | Device cannot return to the pool until reset proof is complete |
| False success or missing audit | Independent expected cases, external journal, sequence checks, evidence integrity and explicit unknown state | Incomplete or contradictory evidence cannot satisfy a release gate |

Use the [NIST application container security guide](https://csrc.nist.gov/pubs/sp/800/190/final) as a review input alongside engine-specific guidance. These controls are design requirements. A compliance claim needs separate evidence.

## Data and secrets

The baseline runs against synthetic fixtures. Use workload-scoped broker handles for authorized services. Keep provider credentials, long-lived package credentials, cloud administrator keys and release signing keys outside the guest. If an application genuinely requires a temporary credential, use a dedicated qualified profile with a short-lived test-only identity restricted to that service, bounded memory delivery, rotation, revocation and explicit leakage tests. Never pass credentials as process arguments or model-visible outputs.

| Class | Default handling | End of run |
| --- | --- | --- |
| Public verified packages | Read-only cache, digest and publisher verification | Evict on expiry, withdrawal or cache policy |
| Private source, fixtures and intermediate files | Run-local encrypted storage and scoped handles | Destroy with the run unless a separate export is authorized |
| Diagnostics, screenshots and reports | Restricted until classified. Redact before any derived index, preview or export | Export only approved evidence under a specified retention policy. Discard remaining bytes |
| Secrets and enrollment data | Protected ephemeral delivery, no job access to control credentials and no logging | Revoke and discard immediately at end of purpose |
| Receipts and counters | Minimal opaque identifiers, decision codes, policy versions and integrity references | Controller retains according to declared reconciliation and deletion rules |

Assume arbitrary code can encode information into output. Redaction is insufficient on its own. Prevent access to unnecessary secrets, restrict recipients and disable export when information flow cannot be justified. Enforce byte and rate limits even on denied or diagnostic paths. Do not emit source, free-form exception messages or identifiers with personal meaning to shared telemetry.

Agree on retention, location, deletion and authorized readers before admitting sensitive data. Missing policy blocks export. A consumer may retain an already authorized artifact outside the guest, but guest cleanup does not delete that copy. Verify store-side expiry, backup treatment, derivative removal and access revocation separately. Never promise verified destruction without evidence from the storage and device owners.

## Security review before release

Require independent review of boot enrollment, image provenance, authorization, guest isolation, host restrictions, artifact handling, forced-stop behavior, hardware reset and recovery after controller failure. Record residual risks and unsupported threat models. A failed critical case blocks that profile. For an incident, follow [operations](OPERATIONS.md) and report privately through a verified maintainer channel without attaching customer materials.
