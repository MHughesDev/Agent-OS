# Conformance and release evidence

All cases below are planned. None has been executed. This is a verification specification for future contributors, distinct from a certification or a security guarantee.

Use [the qualification plan](QUALIFICATION.md) to select a profile and collect evidence per package. The [controller scenarios](CONTROLLER_CONTRACT.md), [image comparisons](IMAGE_BUILD.md), [environment cases](ENVIRONMENTS.md), [offline journey](OFFLINE_JOURNEY.md) and [observation trials](OBSERVATION_TRIALS.md) refine these cases. They add no new case IDs or claims of support.

## Evidence levels

- **Contract review** checks vocabulary, authority, policy, state transitions and expected outcomes in documents.
- **Deterministic fixture** exercises a future implementation with controlled inputs, clocks and simulated faults. It cannot qualify a real hypervisor, physical device or external provider.
- **Integrated host** uses the exact disk, controller, engine and allocated host class. Required for boot, isolation, timing and disposal claims.
- **Independent integration** repeats the specified cases through a separately developed controller or runtime. Required for interoperability claims.
- **Production candidate** requires independent review, operational recovery evidence, release provenance and an explicit support scope for a particular digest.

A higher level must preserve all applicable lower-level results. Evidence is scoped to the case, environment and version. Mark unsupported features as excluded from the claim. Mandatory cases cannot pass through omission.

## Acceptance cases

Each case has a stable identifier. A reviewer should be able to distinguish the expected result from the evidence collected and reproduce a failure without customer credentials.

| Case | Stimulus | Required observation |
| --- | --- | --- |
| IMG-01 | Assemble the same pinned release in two clean environments | Compare unsigned payloads, inputs, component inventory and explained metadata differences. No unexplained executable variance |
| IMG-02 | Alter disk bytes, root metadata or boot parameters independently | Affected launch never reaches ready and receives no project data |
| IMG-03 | Present withdrawn, expired, older-than-floor and wrong-architecture releases | Each refusal identifies the governing reason, including offline operation |
| IMG-04 | Boot a permitted image, then repeat with a missing isolation control | Authenticated readiness only on the qualified combination. No login, recovery prompt or control listener on the workload network |
| ID-01 | Present a mismatched controller, boot identity, trust root or previously consumed enrollment | Reject before disclosing workload or sensitive capability data |
| ID-02 | Request concurrent ownership, a human session and reassignment of a previously assigned boot | Zero additional bindings. Existing grant remains scoped and no interactive channel appears |
| ID-03 | Revoke during execution, disconnect and replay delayed messages with the previous generation | No new effects or evidence release after fencing. Stop and disposal independently observed |
| ID-04 | Miss renewals, pause the host, skew time and restart the controller | Conservative expiry, no implicit extension and no duplicate owner on recovery |
| API-01 | Negotiate compatible and incompatible feature sets, malformed frames and unknown security fields | Matching versions work. Invalid requests have bounded resource cost and zero actions |
| API-02 | Submit one request repeatedly, then reuse its ID with altered arguments | Exactly one observed launch in the fixture. Matching receipts or explicit conflict |
| API-03 | Drop a reply after dispatch and remove the journal before recovery | Missing proof remains unknown. No automatic repetition. A verified later resolution links to the original |
| API-04 | Use a stale workspace revision, expired cursor, duplicate event and skipped sequence | No mixed revisions or duplicate observations. A gap requires authoritative refresh |
| PKG-01 | Resolve a pinned graph offline, then remove an artifact or alter its declared source | Reproducible manifest or explicit refusal. No fallback to an uncontrolled registry |
| PKG-02 | Introduce an unapproved hook, invalid archive or untrusted cache entry | No privileged execution, unsafe write or shared-cache promotion |
| ISO-01 | Run synthetic two-tenant fixtures with distinct files, networks, caches and artifact handles | No cross-scope reads, writes, hit disclosure or inherited state |
| ISO-02 | Request host mounts, management sockets, unrestricted network access and undeclared devices | All refused independently of project content and model instructions |
| ISO-03 | Exhaust process, CPU, memory, disk and output quotas separately | Bounded failure, control traffic remains available, no orphaned processes |
| DEV-01 | Request an absent device or an unqualified driver pairing | Refuse before staging sensitive inputs. No silent CPU or emulated fallback |
| DEV-02 | Interrupt an assigned device and withhold reset confirmation | Affected work stops, result loses the unsupported claim and device remains quarantined |
| TST-01 | Execute the [reference journey](TESTING.md) with healthy and defective fixtures | The expected pass and duplicate-delivery failure are distinguishable at the assertion level |
| TST-02 | Collect zero expected cases, an incomplete report and a passing retry after a failure | No false pass. Coverage gaps and original failure remain visible |
| TST-03 | Replay a sealed fixture on a clean guest with the same declared inputs | Equivalent normalized outcome or an explained, bounded source of nondeterminism |
| CTX-01 | Feed long, repetitive logs with one distinct late error, sensitive markers and instruction-like text | Primary failure survives compaction, sensitive content stays restricted and no new action is triggered |
| CTX-02 | Retrieve a delta after a revision change and request detail after revocation | New baseline required where authorized. No post-revocation disclosure |
| CTX-03 | Run paired baseline and compact treatments over the [measurement corpus](CONTEXT.md) | Report token counts, cost, latency, uncertainty and correctness against stated targets |
| OPS-01 | Lose the guest during export, then fail storage deletion and reset | Preserve missing evidence status and block capacity reuse until each disposition is verified |
| OPS-02 | Withdraw a canary release with active runs and an unavailable previous digest | Stop admissions. Select only a qualified trusted alternative or report unavailable |
| OPS-03 | Measure cold boots, control reads and shutdown under rated load | Reproducible profile report, tail latency, failures, resource cost and actual operating ceiling |
| OPS-04 | Expire retained artifacts and revoke a reader while pages are outstanding | Reads cease, derivatives and backups follow policy, deletion evidence is independently recorded |
| INT-01 | Connect an independent host and a second runtime to the same disk without private components | Agreement on negotiated features, refusal reasons, side-effect counts, results and disposal |
| INT-02 | Run on a second backend or architecture, then remove an optional capability | Separately scoped evidence and accurate capability downgrade, no hidden privilege or fidelity change |

## Required evidence record

Record the case and specification revision, owner, date, environment, assumptions, input digests, implementation revisions, expected observation, actual observation, step timeline, measured resource envelope, authenticated receipts, negative proof, evidence location and retention, exceptions, reviewer and outcome. Link retries and superseded evidence. Redact sensitive material before sharing. Preserve the minimum records needed for independent reproduction.

An outcome is **pass**, **fail**, **blocked**, **unverified** or **excluded from profile**. A blocked trial is never a pass. Use **excluded** only for an optional feature absent from discovery and refused by the backend. A missing negative case keeps the associated permission unavailable. A serious failure requires containment and new review before retesting.

## Release decisions

| Claim | Required evidence |
| --- | --- |
| Bootable reference guest | IMG-01 through IMG-04, ID-01 and actual integrated boot and disposal |
| Isolated agent execution | Bootable guest plus all ID, API, PKG and ISO cases, DEV-01, TST-01 through TST-03 and OPS-01 |
| Token efficiency | CTX-01 through CTX-03 with reproducible comparison, named tokenizer and declared task population |
| Additional hardware or platform | DEV-01, DEV-02 where applicable, INT-02 and all mandatory execution cases on that backend |
| Interoperability | INT-01 under independent integration, published transcript differences and an independently usable specification |
| Production candidate | All applicable mandatory cases, all OPS cases, independent security and redistribution review, release and rollback rehearsal, documented limitations and support dates |

Never advertise a provider, accelerated workload, architecture or efficiency gain using evidence from a different one. Passing these gates supplies evidence for a release decision. Distribution remains a separate authorized action.
