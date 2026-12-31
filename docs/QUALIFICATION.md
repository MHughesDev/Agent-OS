# Qualifying an Agent OS profile

This is a proposed test plan for the [roadmap](../ROADMAP.md) and [31 conformance cases](CONFORMANCE.md). Every case remains unverified. An independent maintainer should be able to identify the claim, select the correct fixture, collect evidence, reproduce a refusal and determine what must be repeated after a change.

## Start with a claim

A statement that a workload passed must identify the source and workload plan, tested guest release, controller and engine, architecture, enabled devices, isolation policy, expected cases and limitations. A statement that an OS release is suitable for other users requires additional supply-chain, operational and independent compatibility evidence. Keep those decisions separate.

| Proposed profile | Boundary to demonstrate | What cannot be inferred |
| --- | --- | --- |
| Boot and dispose | Verified x86_64 guest, authenticated readiness with no workload, controlled shutdown and complete host disposal | Package resolution, agent work, tests, other architectures or performance |
| Small offline work | [Small profile](WORKLOADS.md#isolation-and-resources), no more than four active steps, immutable dependencies, a compiled and an interpreted task, a failed task and clean exit | The larger browser journey, online package acquisition, hardware or production readiness |
| Integrated offline verification | [Eight-role profile](OFFLINE_JOURNEY.md), local services, duplicate submission, interruption, independent receiver, eight required assertions, evidence and destruction | External delivery, real accounts, live payments, physical devices or the smaller profile's resource claims |
| Independent adoption | A separately authored controller and another runtime using the documented [contract](CONTROLLER_CONTRACT.md) | Every backend, shared implementation compatibility or a release decision |
| Optional device | Exact requested device, host and guest drivers, isolation mode, exclusive lifetime where required and verified reset | Other devices in the same family or hardware equivalence from simulation |
| Compact observation | [Paired observation trial](OBSERVATION_TRIALS.md) under explicit tokenizer, corpus, task and performance criteria | Any universal percentage saving, willingness to trade away correctness or permission to store prompts |

For the integrated trial, request a candidate envelope of 4 vCPUs, 8 GiB RAM and 24 GiB writable storage. Keep its control and cleanup reserve inside those limits. A four-step limit cannot accommodate the full eight-role plan. Decline it before starting services. Successful small tasks may be retained as evidence for their own claims, but cannot complete the isolated execution gate in [conformance](CONFORMANCE.md#release-decisions) without the required end-to-end cases.

## Freeze the test edition

1. **Record the subject.** Use immutable release, expanded disk, boot chain, protocol, profile schema, controller, engine, host class, workload plan, package graph, fixture, evidence reader and evaluator revisions. Pin the exact required operations, optional capabilities, expected refusals and exclusion justifications.
2. **Create independent observations.** Assign separate sources for controller intent, guest operation, fixture observations, assertion evidence, resource accounting, host termination and storage cleanup. Name the authority for each discrepancy. A component emitting its own success message cannot verify all of those facts.
3. **Prepare synthetic inputs.** Give two isolated scopes the same local labels and distinct contents. Establish a public deterministic seed, frozen logical clock where appropriate, new boot and new identifiers for every trial. Keep real service accounts, private data, model credentials and internet access absent.
4. **Predeclare invalidation.** Choose which claim must fail on evidence loss, wrong architecture, expired permission, changed input, incomplete coverage, stale cursor or interrupted reset. Include at least one negative case for every optional capability before exposing it.
5. **Reserve the independent stop path.** Demonstrate that an external observer can enforce the earliest deadline even when the journal is full, the guest is silent or a workload consumes its entire allowance. Do not begin a destructive recovery exercise without a disposable scope and separately authorized host controls.

## Acceptance by package

These checkpoints refine the existing package order. The [roadmap](../ROADMAP.md#sequence-and-dependencies) owns prerequisites. The stable case IDs remain in one register. Require the appropriate evidence level for each claim.

| Package | Review or rehearsal | Exit record |
| --- | --- | --- |
| AOS-01 | Two independent readers classify each boundary and resolve a duplicate, unknown result, unsupported capability and withdrawal using only the specification | Agreed actor, effective limit, operation, expected disposition, owner, compatibility impact and open questions |
| AOS-02 | [Image comparison](IMAGE_BUILD.md) with clean builders, modified inputs and revoked metadata | IMG-01, IMG-02 and IMG-03, including exact comparison scope, provenance differences and redistribution review |
| AOS-03 | Boot and retire without a run. Repeat with a wrong controller and an unavailable mandatory control | IMG-04, ID-01 and the disposal portion of OPS-01 with no accepted input before verified readiness |
| AOS-04 | Repeat delivery, race ownership, expire time, alter request meaning and lose a response | ID-02, ID-03, ID-04, API-01, API-02, API-03 and API-04. No repeated effect or revival of a used boot |
| AOS-05 | Execute one constrained task, try another scope's handle, exhaust each resource separately and require an unavailable device | ISO-01, ISO-02, ISO-03 and DEV-01. Preserve independent stop and explicit refusal under load |
| AOS-06 | [Environment qualification](ENVIRONMENTS.md) with a complete offline graph, then one absent dependency, invalid source, unsupported hook and cache collision | PKG-01 and PKG-02 with exact source, package and prepared-view identities and no unapproved fallback |
| AOS-07 | Perform the integrated journey healthy, defective, incomplete and corrected on independent machines | TST-01, TST-02, TST-03 and OPS-01. Record invocations, eight required cases, evidence gaps and closure independently |
| AOS-08 | Repeat diagnosis from compact and baseline observations. Include a late distinct failure and revoked detail | CTX-01, CTX-02 and CTX-03 with correctness, outcome, units, omitted detail and reproducible limits |
| AOS-09 | Change controller only, runtime only and both. Test without access to the originating environment | INT-01 with independently generated records, all semantic differences and unsupported combinations |
| AOS-10 | Interrupt boot, revoke under load, exhaust storage, lose a controller, withdraw a release and expire evidence | OPS-01, OPS-02, OPS-03 and OPS-04 with measurements and verified custody. Keep residual uncertainty visible |
| AOS-11 | Repeat all applicable mandatory cases for each additional backend. Remove one optional capability and interrupt device reset | INT-02, DEV-01 and DEV-02 where applicable. No broader claim than the exact tested combination |
| AOS-12 | Independently review the compatibility matrix, evidence, outstanding issues, release materials, withdrawal and rollback | One scoped disposition per proposed claim with expiry, accountable maintainer and explicit supported and unsupported profiles |

## A three-way comparison of one run

Use independent records from the controller, guest and fixture. The following names are illustrative labels only. Never treat a local label as a credential or a globally unique identifier.

| Step | Controller observation | Guest observation | Independent check |
| --- | --- | --- | --- |
| Admit | Fresh boot B1, run R1, lease and fence 31 reserved under the selected profile | Effective limits and grant accepted once | No other live owner, no user interface and no unrelated scope in discovery |
| Prepare | Input and dependency digests approved | Workspace W1 at its first revision and a pinned package view | Input matches the declared fixture. No external package lookup |
| Start | One test intent T1, two delivery attempts after a lost reply | One accepted digest and at most one launch under T1 | One workload graph. A duplicate transport message must never create another graph |
| Observe | Controller knows the operation completed | Invocation succeeded. Eight required, eight executed, seven passed and one failed | One invoice and two accepted notifications in the defective variant. The failed assertion is number eight |
| Diagnose | Permit a bounded read of the failing case and event range | Return the selected evidence with omission indicators | Verify the [six-event span](OFFLINE_JOURNEY.md#six-event-diagnostic-page). A summary alone cannot establish the internal cause |
| Seal and stop | Record accepted evidence and advance the fence | Stop descendants, seal the manifest and cease release on withdrawal | Host independently verifies power, scratch, keys and assigned devices. Missing disposal evidence blocks reuse |
| Correct | A new admission identifies the changed input, boot B2 and run R2 | New workspace, operation and evidence identities | The corrected fixture must independently observe one notification and eight passing cases. Preserve the earlier failure |

Compare the outcome after dropping each acknowledgment in turn. A replay can recover a known observation. A missing completion with no surviving proof remains unknown. A replacement run answers a new question and cannot establish the outcome of its predecessor.

## Fault positions and stop conditions

| Intervention | Prohibited result | Required observation before proceeding |
| --- | --- | --- |
| Crash after controller intent but before possible delivery | Inferring success from queued status | Verify whether any exposure was possible. Reauthorize before any permitted first dispatch |
| Lose acknowledgment after guest admission | Launching again with a different identity | Read the original journal or preserve uncertainty and retire the boot |
| Drop the journal after a possible fixture write | Treating missing state as a clean failure | Compare external fixture evidence, preserve unknown fields and prevent conflicting work |
| Change the fence while a large read is queued | Delivery of protected bytes after enforcement | Verify pending and future reads stop. Record any earlier release separately |
| Pause through the lease deadline | Renewing from a previously buffered heartbeat | Revalidate before execution resumes. Independently fence and retire expired work |
| Fill the workload disk, then exhaust result quota | Losing the stop path or silently omitting a required failing check | Preserve control capacity, classify omissions, mark coverage and enforce cleanup |
| Withhold one storage disposition or device reset | Returning the machine or device to the pool | Quarantine the affected capacity until a verified independent disposition exists |
| Replay an old controller database | Restoring a superseded grant, receipt or writer | Require authoritative current fences, reconcile operations and rebuild only permitted projections |

Any cross-scope read, unauthorized effect, duplicate launch, unobserved privilege expansion, false success, stale writer or unsafe reuse blocks the affected claim immediately. Keep an independent defect record, narrow the offered capability and repeat affected cases after correction. A contained failure can satisfy a specific negative test while recovery remains unverified.

## Capacity and operating evidence

Use the [published targets](OPERATIONS.md#proposed-performance-objectives) only for their named reference profile. Freeze hardware and engine revisions, host load, storage, effective guest limits, control reserve and workload edition. Reproduce cold and warm states independently. Across at least three independent sessions per tested profile collect at least 100 cold boots and 1,000 bounded reads. Keep idle and saturated series separate. Record failures, timeouts, total attempts and unobserved samples in addition to successful timings.

For a candidate capacity limit, run one guest, then increase simultaneous guests to the proposed limit, then offer one more request. The last request must queue within a bounded allowance or be refused without eroding the control reserve. Insert an independent stop during peak load. Compare time from controller decision to receipt, receipt to effect denial, receipt to confirmed stop and fence to disposal. Measure maximums as well as percentiles. A favorable average cannot hide a failed revocation.

For this evaluation use the nearest rank for each reported percentile, with observations sorted ascending and rank rounded up from percentile times sample count. Report the sample population. At 100 completed boots the 95th ordered observation is the p95. Separately report incomplete boots and timeouts against all attempts. A profile with missing required samples or unbounded failures cannot pass by dropping those attempts. Retest a lower declared capacity with preserved headroom when control latency degrades.

## Independent integration and change review

An independent controller team receives only the public documentation, reviewed release candidate, portable synthetic inputs and declared trust configuration. It must be able to admit a compatible boot, reject an incompatible one, run the positive and negative fixtures, bound detail, recover a lost response, revoke, dispose and export permitted evidence. No original orchestration service, developer account, private client package or model provider is required.

Compare logical outcomes across controllers after replacing volatile IDs with scoped aliases. Preserve identity relationships, sequence constraints, denial classes, exact quantities, limits, assertion counts and effect certainty. Allow documented differences in absolute times and optional unsupported capabilities. Never normalize away an unauthorized observation, weaker deadline or missing disposal.

| Changed input | Evidence to reopen | Safe transition |
| --- | --- | --- |
| Image, boot chain, kernel or publisher trust | Rebuild, admission, isolation and performance cases affected by the change | Admit new machines only after verification. Withdraw a compromised release even if no fallback is available |
| Protocol, controller or journal semantics | Negotiation, replay, refusal, time, fencing, independent compatibility and recovery | Support both reviewed generations during drain. Never reinterpret old operations as new requests |
| Toolchain, package, browser, service or test plan | Dependency graph, resource envelope, asserted behavior and evidence readers | Seal prior results, prepare a fresh run and retain the changed-input lineage |
| Device, driver, reset or host backend | Admission, isolation, interruption, cleanup and capacity | Keep the old profile separate. Never infer a hardware result from a simulated one |
| Output grouping, parser, tokenizer or evaluator | Visible correctness, redaction, reproducibility, cost and paired measurements | Withdraw affected efficiency claims until remeasured. Preserve previous results with their original interpretation |

The review packet includes claim, edition, case IDs, expected and observed results, negative cases, measurements, evidence custody, independent reviewer, exclusions, remaining risks, withdrawal trigger and support period. Publish only reviewed synthetic material. A release still requires its own authority, license review and distribution decision.
