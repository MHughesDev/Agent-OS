# Building the same guest twice

**Proposed release engineering design for AOS-02 and AOS-03.** Apply the [image contract](IMAGE.md), [architecture decisions](ARCHITECTURE.md#design-decisions) and [conformance register](CONFORMANCE.md) IMG-01–04. This is a verification plan. No builder, disk, key, trust root, distribution right or platform support is supplied here.

A controller needs to know which exact bytes it was asked to boot. An independent maintainer needs to know whether those bytes follow from reviewed inputs. Preserve a comparison before signing and an exact inventory after signing. The publisher can then account for authorization metadata without excusing an unexplained change to the booted software.

## 1. Freeze a complete input edition

Use one immutable set of build inputs for each architecture and release profile. Resolve the full set before building. An offline rebuild uses the retained edition and the applicable trust policy. Missing material blocks reproduction. Substituting a currently available package with the same display name produces a different candidate.

| Input group | Required identity and review | Invalidation example |
| --- | --- | --- |
| Platform | Architecture, minimum CPU features, firmware class, block geometry, storage and transport assumptions | A new required instruction set or extra boot device |
| Base system | Selected Linux LTS source or exact packaged kernel, configuration, modules, firmware, pinned minimal Debian snapshot and package records | A package revision, dependency closure or enabled module changes |
| Guest programs | Exact source revisions, reviewed changes, dependency inventory, compiler and linker inputs, enabled features and target options | A changed build feature changes the available supervisor operations |
| Runtime policy | Init units, service relationships, workload isolation policies, resource floors, device rules and control transport | A previously absent listener, recovery console or driver appears |
| Assembly | Builder image and tools, build recipe, reference epoch, locale, ordering, filesystem formats, partition layout, padding, verification settings and compression | A new packing tool changes partition bytes |
| Release evidence | Input provenance, notices, applicable source obligations, scan scope, expected comparison rules and reviewer responsibilities | A component lacks redistribution evidence or its source can no longer be identified |

Record the producer and retrieval authority for every external object. Preserve the immutable inputs needed for a second builder, their verified digests, and the review dispositions separately from the bytes. Keep trust decisions time-aware. Archived metadata may explain a historical build while being too old to authorize a new deployment.

Prefer a minimal root containing only the software necessary to boot, authenticate, supervise bounded work and collect evidence. Workload toolchains, browsers, test fixtures, optional model-related software and consumer configuration stay outside the base disk. A workload upgrade should ordinarily require a new workload profile alone. A new kernel feature, privileged helper or release trust change requires a disk review.

## 2. Declare the comparison boundaries before assembly

The proposed first format is a raw GPT disk with a read-only EFI partition containing a signed Unified Kernel Image, a read-only root and its integrity metadata. Keep boot identity, writable firmware state and encrypted run media separate. Refer to [image layout](IMAGE.md#layout-and-privilege) for the privilege boundaries.

| Checkpoint | Compare across independent builds | Allowed variation |
| --- | --- | --- |
| Input closure | Ordered source and package records, architecture, features, recipe and tools | Builder identity and evidence collection time stay outside the closure |
| Installed tree | Paths, file kinds, contents, modes, numeric owners, links, security attributes, capabilities and service configuration | No unexplained installed-file difference |
| Root image | Exact expanded bytes, filesystem identity, block layout and authenticated integrity material | Require byte identity for the proposed reproducible profile |
| Unsigned boot payload | Boot stub, kernel, early userspace, fixed boot parameters, root identity, section layout and other embedded inputs | Require byte identity. Any pre-existing vendor signature is part of its pinned input |
| Unsigned disk layout | Partition order, offsets, extents, identity values, reserved signing space and deterministic padding | Require the same unsigned assembly under the chosen profile |
| Signed boot artifact | Verified association with the reviewed unsigned payload and permitted publisher role | Isolate signature and signing metadata differences through the reviewed signing-format verifier |
| Final disk | Reassemble independently from the same approved signed boot artifact and compared root inputs | Exact expanded disk length and digest must match the release record |
| Transport | Compression configuration, transfer bytes, expanded bytes and ceilings | A new transport encoding needs its own transfer identity. It must reconstruct the approved expanded disk |

Record failed comparisons at the earliest diverging boundary. Two matching file inventories do not prove that permissions or early boot parameters match. Two valid signatures do not prove a common unsigned payload. Never hide a difference by excluding an entire boot partition or executable section from comparison.

## 3. Assemble the unsigned candidate

1. **Prepare clean builders.** Use two independently provisioned environments with the same declared build inputs. Give each an empty output tree and independently verified copies of the source material. Neither builder receives release signing authority, enrollment material or project data. Vary incidental builder properties such as workspace path and host identity and record the variation.
2. **Constrain inputs.** Assemble from the approved local snapshot without undeclared network retrieval. Pin the toolchain and target features. Control locale, time zone, ordering, reference epoch and build paths. Require the same explicit package choices and configuration answers. A package requiring an unplanned interactive choice blocks the build.
3. **Populate the root.** Install the minimal approved closure into staging. Reconcile all resulting files against package records and an explicit inventory of generated files. Review install-time transformations. Capture service startup configuration, loaded drivers, privileged executables, sensitive permissions and capability assignments. An unexpected file or service stops promotion.
4. **Remove builder state.** Require no populated per-machine identity, host keys, agent credentials, random seed copied from the builder, network history, private cache, logs, temporary paths or assigned run state. Define the expected empty or absent representation for each mutable location and its per-boot initialization owner.
5. **Freeze storage.** Normalize build-time filesystem metadata, stable partition identities, file order and unused bytes according to the declared format. Build the root before its integrity metadata. Record the verified root identity and all parameters necessary to reproduce that identity. Keep volatile and writable content off this disk.
6. **Assemble early boot.** Pin the boot stub, kernel, approved early modules and initramfs. Embed the fixed root verification material and boot arguments. Check that the early environment resolves the intended root and offers no interactive fallback. Review the complete unsigned boot payload and the partition map with room for the approved signed artifact.
7. **Compare independently.** Each builder produces its own component inventory, intermediate digests, unsigned assembly and provenance. A reviewer compares the declared checkpoints, resolves any variance and records acceptance or rejection before the signing boundary.

A reproducible failure is useful evidence. If an unpinned timestamp changes a filesystem, record the affected layer and revise the recipe for both clean rebuilds. If only one builder includes an extra executable, preserve its protected evidence and halt the candidate. Never choose the output that happens to boot.

## 4. Bind signing and distribution to reviewed bytes

Use the [release trust model](IMAGE.md#supply-chain-and-updates) and established signing tooling. Require a distinct authorized signing decision covering the reviewed boot payload and its input closure. Verify the resulting signed artifact against that reviewed payload. The final assembler receives the signed artifact by digest. It cannot modify the root, rebuild the boot payload or supply different command-line parameters.

Build the final raw disk twice with the same signed input. Check the declared offset and maximum size of every partition, the signed boot artifact and the exact expanded disk identity. If the signed artifact cannot fit the approved layout, return to layout review and repeat the affected comparisons. Do not resize the approved disk during publication.

Keep these outputs separately identifiable.

- **Bootable media.** Exact expanded disk identity and size, transfer representations, platform requirements, immutable root and boot identities.
- **Trust metadata.** Publisher and release sequence, eligible channels, expiry, withdrawal policy, rollback floor, trust role and required verification policy.
- **Provenance and inventory.** Input edition, both build records, comparison disposition, component identities, generated content, permitted source references, notices and unresolved obligations.
- **Qualification.** Image-specific boot, refusal, controller, isolation, shutdown and recovery observations for each claimed platform combination.

The release statement references the completed disk. Keep its final signature and the disk's own digest outside the disk to avoid a circular dependency. A re-signing that changes the boot artifact produces a new disk identity even when the unsigned comparison remains valid. A fresh verification decision and affected integration checks are required.

An offline transfer package must carry enough material for a separately configured controller to verify the artifact, permitted release sequence and current eligibility without contacting a service. Trust roots are provisioned independently. A bundled root cannot authorize itself. A disconnected site without a reliable freshness decision must deny new admission. Do not reset the site's withdrawal history when importing an older archive.

## 5. Verify first boot and repeat boot

Use the same approved immutable disk for two separate clean launches on the exact claimed [backend](PORTABILITY.md). Do not attach a project, start a workload or reuse mutable media for this initial check.

| Observe | Must agree between launches | Must be independent |
| --- | --- | --- |
| Controller selection | Approved expanded disk, firmware class, required features and version compatibility | Reservation and boot identities, authorized launch material |
| Verified boot | Boot artifact, intended root, approved drivers and fixed arguments | Fresh volatile environment, boot-bound proof and enrollment challenge |
| Readiness | Mandatory isolation, control path, effective profile rules, cleanup capability and absence of interactive access | Current capacity observation, private session and per-boot secrets |
| Mutable state | Required empty starting inventory and no previous evidence | Writable media, runtime identity, protected journal and storage keys as applicable |
| Shutdown | Same required termination, revocation and disposal predicates | Independent host observations, storage dispositions and receipt identities |

Record when the controller first has enough evidence to declare readiness. Verify no work is accepted before the matching exclusive grant. An authenticated readiness claim is distinct from a delivered workload. A test intended only to qualify boot and disposal finishes without staging private inputs.

### Negative controls

- **IMG-01.** Compare both clean builds. Change one declared configuration input in a separate negative fixture. Demonstrate that the affected comparison detects the difference even if both builds report success.
- **IMG-02.** Vary the disk, authenticated root metadata and fixed boot parameters in separate controlled fixtures. Record which trust boundary rejected each variant. A transfer rejection alone does not demonstrate that the boot and root checks were exercised. Require separate evidence for each claimed boundary and no release of project data.
- **IMG-03.** Present withdrawn, expired, below-floor and wrong-architecture editions while connected and disconnected. Preserve the reason and current trust observation. Verify an older offline transfer cannot restore a denied digest.
- **IMG-04.** Boot the approved combination, then withhold one required isolation control. Require an authenticated ready observation only for the complete combination. Inspect the declared service surface for unplanned listeners, login paths and recovery prompts. Confirm disposal for every allocated launch, including failed boots.

These checks contribute to [conformance](CONFORMANCE.md) alongside ID-01 and the relevant OPS-01 evidence. Independent builders establish a comparison for the declared inputs. They cannot establish that a shared upstream input is safe. Retain separate provenance, component, isolation and release reviews.

## 6. Change or retire the edition

A changed recipe, dependency, partition layout or verification policy starts a new candidate with explicit compatibility consequences. Identify which comparisons, controller imports and boot observations must be repeated. Qualify old and new supported combinations before changing a catalog entry. If a new format is unsupported, report that exclusion instead of silently converting it.

Rollback selects an allowed earlier digest for a new machine after current trust checks. A revoked release stays unavailable. Terminate or drain old instances according to [operational policy](OPERATIONS.md). Never reuse a run disk to move work between image generations. Keep the permitted comparison records and outstanding source or notice obligations separately from retired executable media.
