# Build plan

**Planning baseline.** Every package below is proposed and unstarted. This repository currently provides the [architecture](docs/ARCHITECTURE.md), contracts and acceptance criteria. No source implementation, runnable image, integration, benchmark or release is implied.

Start with a single independently bootable guest and one meaningful offline test. Widen the host, language and hardware matrix only after the authority and cleanup behavior of that path can be observed. Track acceptance against the [conformance register](docs/CONFORMANCE.md).

## Sequence and dependencies

| Package | Prerequisites | Future outcome and exit evidence |
| --- | --- | --- |
| AOS-01 · Contract review | None | Independent review of trust assumptions, profile schema, wire vocabulary, enrollment, receipts, refusal codes and data retention. Close open design choices below |
| AOS-02 · Release inputs | AOS-01 | Reproducible minimal Linux disk, component inventory, signed release metadata, license review and offline verification. IMG-01 through IMG-03 |
| AOS-03 · Boot and shutdown | AOS-02 | Actual host boots a verified headless guest, establishes unique identity and destroys it without a workload. IMG-04, ID-01 and disposal portion of OPS-01 |
| AOS-04 · Controller and protocol | AOS-01, integrated after AOS-03 | Independent identity and fencing authority, protocol fixtures, bounded dispatcher, journal, expiry and reconciliation. ID-02 through ID-04 and API-01 through API-04 |
| AOS-05 · Workload boundary | AOS-03 and AOS-04 | One restricted process, workspace, quotas, host-enforced egress and guaranteed stop path. ISO-01 through ISO-03 and DEV-01 |
| AOS-06 · Package profiles | AOS-05 | Pinned offline dependency graph, one compiled and one interpreted profile, isolated services and scoped immutable cache. PKG-01 and PKG-02 |
| AOS-07 · End-to-end journey | AOS-06 | Browser, API, database and queue exercise with fault injection, scoped evidence, replay and verified cleanup. TST-01 through TST-03 and OPS-01 |
| AOS-08 · Agent observations | AOS-04 for format review, AOS-07 for measurements | Typed operation cards, compact outcomes, failure grouping, deltas, selective retrieval and paired token evaluation. CTX-01 through CTX-03 |
| AOS-09 · Host and runtime interoperability | AOS-07 and stable observation semantics from AOS-08 | Independent controller, alternative agent runtime, offline deployment and public compatibility evidence. INT-01 |
| AOS-10 · Operational qualification | AOS-07 through AOS-09 | Withdrawal, rotation, controller recovery, disposal, retention, load and capacity trials. OPS-01 through OPS-04 |
| AOS-11 · Additional platforms | AOS-09 and AOS-10 for each new profile | Alternate host, architecture or device class under a separate claim. DEV-01, DEV-02 where relevant and INT-02, with mandatory cases repeated |
| AOS-12 · Release review | AOS-10 plus AOS-11 for any optional profiles included | Independent trust, supply-chain, licensing, performance, documentation and rollback review. Publish support limits and unresolved risks for the release decision |

An optional hardware profile never blocks the CPU-only reference release if that hardware is absent from its claims and safely refused. A token-saving claim requires its own evidence. If savings are unproven, publish the measured limits and withhold the claim. Never waive a false-success, data leak, isolation, stale-authority or disposal failure to reach a milestone.

## Design packages and review order

Read the [qualification steps](docs/QUALIFICATION.md#acceptance-by-package) alongside the prerequisites above. The following reviews refine existing packages. They leave every implementation gate open.

| Review | Required decision before an implementation proposal |
| --- | --- |
| [Release inputs](docs/IMAGE_BUILD.md) | Pin independent builder inputs, comparison scope, provenance, withdrawal and permitted differences |
| [Controller contract](docs/CONTROLLER_CONTRACT.md) | Resolve negotiation, coverage of semantic identity, authority loss, delivery uncertainty and independent shutdown |
| [Execution profiles](docs/ENVIRONMENTS.md) | Separate package resolution from preparation and define what services, files and devices may share |
| [Integrated journey](docs/OFFLINE_JOURNEY.md) | Qualify a separate eight-step profile for the complete test. Keep the four-step profile for small tasks. A missing mandatory assertion cannot produce a pass |
| [Observation trials](docs/OBSERVATION_TRIALS.md) | Preserve correct outcomes, omissions and access limits before claiming savings for the measured population |
| [Independent qualification](docs/QUALIFICATION.md) | Check each profile, failure and recovery with separately observable evidence. Publish limitations with each claim |

## Milestone demonstrations

These demonstrations group several work packages. Their numbers indicate presentation order and are independent of the AOS package identifiers.

**1 · First boot.** A host author can obtain the declared inputs, independently verify a disk, start it without interactive configuration, receive a capability report and destroy it. A changed release must fail before an agent obtains access.

**2 · One safe job.** A deterministic client requests an offline build. A repeated operation does not launch a duplicate. A revoked lease stops work even under resource pressure. Reassignment of the same used boot fails. Confirm destruction through the host.

**3 · A useful agent session.** The client runs the [reference journey](docs/TESTING.md), diagnoses an injected failure from a compact observation, retrieves scoped supporting evidence and confirms the fix in a fresh run. The test author must also demonstrate an inconclusive result.

**4 · Independent adoption.** A contributor using the public documents alone qualifies a second controller and runtime. Record ambiguities, unsupported combinations, performance and integration cost. Fix contract gaps before adding privileged extensions.

**5 · Release candidate.** Rehearse a withdrawn image, lost controller, incomplete effect, expired grant, failed deletion and protected artifact expiry. The proposed release includes evidence references, known limitations, supported configurations and recovery instructions.

## Design questions to settle before implementation

| Decision | Recommended starting point | Evidence needed to finalize |
| --- | --- | --- |
| Minimum hardware | Accelerated x86_64 host, UEFI, reliable virtual serial or vsock and [small resource profile](docs/WORKLOADS.md) | Confirm boot and revocation on the chosen reference engine, then measure practical minimums |
| Image toolchain | Maintained LTS kernel, minimal pinned Debian userspace, raw disk, Unified Kernel Image and verified root | Reproducible build comparison, component notices, patch responsibility and offline update drill |
| Enrollment | Private per-boot material, mutual TLS, one-use challenge and host-owned fence | Review threat model, clock quality, key custody, rotation and reconnect behavior |
| Sandbox primitives | Rootless OCI execution, cgroup v2, scoped mounts and independent host controls | Compatibility and failure evidence under the proposed resource ceiling |
| Local journal | Bounded single-writer transactional storage and independent controller ledger | Power-loss, full-disk and dropped-reply evidence. Quantify write latency and retention cost |
| Agent economics | Deterministic observations, selective reads and measured cost per completed task | Paired corpus across multiple runtimes, including unsafe and incomplete outcomes |
| Platform expansion | Qualify an independent backend before physical accelerators or embedded profiles | Documented capability gaps, isolation evidence, user demand and maintenance cost |

## Delivery discipline

For every future package, record owner, prerequisite evidence, affected contracts, intended changes, excluded scope, acceptance cases, actual measurements, unresolved risks and recovery plan. Link a change to its proof. A review of Markdown closes documentation work only. The [contributor guide](AGENTS.md) governs repository changes.
