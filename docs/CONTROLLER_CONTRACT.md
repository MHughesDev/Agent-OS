# Integrating an independent machine controller

**Design for AOS-01, AOS-04 and AOS-09.** A controller author should be able to predict the result of every exchange below using only this project. The [protocol](PROTOCOL.md) defines the proposed operation names and states. This document gives a candidate interpretation for a first interoperability review. There is no implemented client, registered wire minor, image download or measured guarantee.

## Two planes of responsibility

A host scheduler can replace its agent runtime while preserving the guest contract. A runtime can change its inference service without changing the host. The guest sees neither relationship as permission. It accepts one authenticated controller for one authorized boot and verifies each requested operation against local limits. The controller can further restrict every proposal. No human session, interactive repair, model API or commerce service is required inside the machine.

| Durable controller responsibility | Corresponding guest responsibility | Evidence after the guest is gone |
| --- | --- | --- |
| Reserve an eligible machine and pin the release, engine, firmware and isolation profile | Report the actual boot identity and measured capabilities before receiving workload input | Admission decision, measured tuple, rejection or verified selection |
| Establish the authorized actor, grant, scope and lifetime | Bind exactly one run, independently narrow limits, reject grants for other boots | Grant reference, policy digest, effective limits and fence history without credentials |
| Register intent and its stable operation identity before sending | Check all semantic inputs, durably admit once, track execution and evidence | Accepted digest, ordered observations, result, certainty and unresolved references |
| Limit storage, devices and network outside the guest | Enforce the smaller declared limits inside the workload and account for use | Resource interval, units, enforcement actions and explicit measurement gaps |
| Own lease revocation, physical termination and disposal | Deny further work, stop descendants, invalidate handles and cooperate in shutdown | Final fence, termination, storage disposition, device reset and capacity decision |

The guest journal is disposable. Any evidence the controller needs after shutdown must have a permitted external record before destruction or be reported as lost. Uncertainty about evidence cannot extend authorization.

## Admission record

Record the following groups under one controller reservation. Avoid embedding user names, paths, host addresses, tenant names or secret material in opaque identifiers. A single-user, offline integration still needs distinct identifiers for scope, machine, boot, run, actor and operation.

| Input group | Required values and check | If absent or inconsistent |
| --- | --- | --- |
| Release | OS identity, publisher, sequence and allowed floor, release digest, disk digest, architecture, firmware, kernel and root integrity evidence, revocation freshness | Decline boot. A valid signature alone cannot override a withdrawn release |
| Host | Controller identity, engine and revision, boot reservation, capability evidence, isolation policy, time quality, transport and host-enforced stop path | Decline reservation or safely retire the unbound boot. No workload bytes |
| Profile | Required protocol major, candidate minors, workload, device and evidence profiles, operation capabilities, maximum frame and transfer sizes | Refuse unmet required capabilities. Optional omissions appear in the effective contract |
| Work | Workload manifest, permitted source and fixture digests, package and toolchain profiles, test plan, expected observations, resource envelope and egress policy | Do not substitute mutable inputs or a more permissive network |
| Grant | Binding, tenant, actor, machine, boot, run, lease, fence, grant, allowed operations and objects, effective policy digest and expiry | Refuse cross-scope or stale authority without revealing whether another object exists |
| Result | Permitted recipients, field masks, output ceiling, reserved terminal space, evidence rules, retention, sealing and cleanup deadlines | Refuse when the minimum required result or disposal record cannot be retained safely |

Use the [configuration rules](ARCHITECTURE.md#configuration-contract) for intersections. Record the exact input revisions and effective profile before the first action. A setting from a workload, package, test output or agent response cannot become a grant. A grant narrowing applies before the next protected action. A relaxation requires a fresh authorized run.

## Negotiation and continuity

1. **Reserve.** The controller durably associates a fresh boot with the admitted machine, verified image, expected peer, private transport and single-use enrollment material. Separate image verification from a claim of runtime integrity. Identify the evidence the host can actually verify and reject a required assurance it cannot provide.
2. **Authenticate.** The guest initiates the dedicated private stream and authenticates the expected controller. Require mutual authentication, no early data and a new challenge for this boot. Bind the response to the authenticated session, identity, challenge, intended boot and image. Reject a reused challenge, wrong audience or changed launch record. Never expose proof material as a tool argument or diagnostic.
3. **Select.** From matching permitted majors choose the highest common allowed minor that meets all required capabilities. Intersect per-direction limits. Bind the selection, mandatory and omitted features, identities and policy revision to both peers' records. Refuse an incompatible selection before binding a run. Never downgrade automatically after authentication or integrity failure.
4. **Bind.** Consume the boot's unassigned state once. The controller persists the active lease and fence before granting use. The guest durably associates that exact run with its journal. Compare the acknowledgment with the proposed effective privileges and limits. Query a lost acknowledgment under the same reservation. Never grant a different run on an uncertain boot.
5. **Operate.** Release only the authorized operation catalog and masked details to the agent. The controller supplies trusted scope independently of agent arguments. Recalculate time, resource availability and permissions at each dispatch, effect and evidence page. A returned service handle is a scoped reference, never a credential.
6. **Reconnect.** Stop new effects and evidence release on lost continuity. Require a fresh authenticated connection and challenge to the same still-live boot, unexpired grant, current fence, journal and policy, with no competing owner. Resolve outstanding effects first. A successful reconnect cannot resurrect an expired run, reset usage or turn the boot into a reusable machine. Retire the machine when continuity is uncertain.
7. **Close.** Follow [shutdown](OPERATIONS.md#shutdown-sequence). Normal completion permits bounded transfer after quiescence and sealing. Emergency revocation cuts transfer first. The controller retains the final disposition even when the guest cannot speak.

**Version exercise.** Suppose a controller permits hypothetical minors 0, 1 and 2 within major 1. The guest offers 0 and 1. If both allow all required features at 1, select 1. If the request requires a device extension offered only at 2, refuse before loading input. A renamed display label does not change an operation. A changed default that expands access requires an explicitly negotiated new profile or major, migration evidence and a way to withdraw it.

## Framing and dispatch

Use [the proposed framing](PROTOCOL.md#channel-and-negotiation) as a ceiling. The sender counts the serialized payload in bytes. The receiver validates the four-byte length before reserving bounded memory. Fragmented reads are ordinary stream behavior. Process a complete record only after validation. A closed stream halfway through a record gives no permission to infer whether a previous record took effect.

| Check, in order | Required behavior |
| --- | --- |
| Channel and record boundary | Validate current session, allowed direction, nonzero length and negotiated maximum. Cap partial record lifetime, aggregate buffered bytes and concurrent incomplete transfers. Abandon the stream on loss of framing |
| Representation | Require valid UTF-8 JSON, one unambiguous value, exact known types, no duplicate keys at any depth and bounded nesting, arrays and strings. Validate mandatory discriminators before interpreting content |
| Authority | Match binding, scope, actor, run, machine, boot, lease, fence, grant and policy. Validate method permission before object existence or receipt disclosure. Refuse unrecognized security semantics |
| Meaning | Resolve the agreed schema and required defaults. Validate handles, revisions, units, limits and deadlines. Recompute the request digest under the [envelope rules](PROTOCOL.md#identity-and-envelope) with established libraries. Compare before admission |
| Replay | Resolve the logical operation under its owning scope. Matching digest returns an authorized existing state. Different meaning under the same identity conflicts. Denied lookup cannot expose the stored digest |
| Admission | Reserve journal, cleanup and result headroom before accepting an effect. Retain separate capacity for expiration, revocation and cancellation. No new effect may displace an unresolved record |
| Execution and return | Check authority again at the actual effect and at release of each result. Publish state, certainty, measured use, omissions and safe next action. Keep detailed evidence separate from the default summary |

The initial maxima are 65,536 bytes per control payload, 16 levels of nesting, 32 outstanding calls, eight concurrent evidence reads and 16,384 decoded bytes per chunk. Apply negotiated lower bounds on capacity as smaller ceilings. A full transfer window must leave an independent path for containment. A partial frame cannot postpone a host deadline. Test zero, one below, exactly at and one above each ceiling. Meeting a size limit never makes invalid content acceptable.

### Equality and conflict

In the candidate first profile, constrain opaque IDs to at most 128 UTF-8 bytes with a declared portable alphabet per identifier type. Preserve exact spelling. Reject surrounding whitespace or ambiguous aliases. Use canonical unsigned decimal strings without leading zeros except zero for large exact counters and fences. Use UTC timestamps with one agreed precision per negotiated profile and reject ambiguous precision. Keep ordered steps ordered. For an explicitly unordered set, require unique members and the specified canonical member order. Never treat omission as permission.

Compare these pairs using a fictional run that grants one test operation and two evidence reads. Each row starts from the same independent baseline. The controller owns the durable operation record. A delivery attempt has its own request identity.

| Second delivery | Expected result |
| --- | --- |
| New request ID, same operation and semantic digest, different order of object fields | One invocation. Return the current permitted receipt. No extra charge or test start |
| Same operation and changed fixture, expected revision, grant, deadline, argument order or result ceiling | Conflict if lookup is authorized. No second invocation. A new decision cannot conceal an outstanding effect |
| Same operation after access withdrawal | Deny disclosure. A restricted controller record may still settle an earlier obligation |
| Same local operation string under a different tenant or boot | No cross-scope match, access or cached response. A new valid run uses its own admitted identity |
| Completion observed before a delayed running event | Keep the terminal observation. Preserve the older event only as ordered history. Conflicting terminal facts require investigation |
| Missing guest journal after a possible dispatch | Unknown until resolved from independent evidence. No blind retry. Stop and dispose when continuity is lost |

## Resource and time example

At effective time zero the controller grants a run with 52 seconds left under its outer authority. The local maximum is 60 seconds. The guest deadline is at most second 52. A test accepted at second 4 with a deadline at second 24 cannot be extended by the renewal at second 15. A workload offering its own later deadline cannot change that. If time quality is insufficient to determine remaining duration, stop admissions and revalidate.

In a separate run with a full 60-second grant, miss renewal at seconds 15 and 30. Suspend new effects and evidence release by the second miss. A detected channel loss, earlier revocation or shorter deadline takes precedence immediately. The host enforces termination by the earliest valid lease deadline even under guest overload. Test a suspended host waking beyond expiry. It must validate the fence and time before workload execution can resume. A fresh heartbeat alone cannot restore authority.

For a 16,384-byte chunk and a remaining evidence allowance of 5,000 decoded bytes, permit at most 5,000 decoded bytes and any smaller object, range, policy or frame limit. Charge transmitted framing against the independent transport ceiling. A second reader cannot race to consume the same remaining allowance. An incomplete transfer records the verified range, unknown delivery and unresolved accounting without claiming a complete artifact.

## From operation receipt to test evidence

| Observation | What can be concluded | What remains open |
| --- | --- | --- |
| Accepted | The journal holds the exact request | Whether a process ran or a fixture changed |
| Successful test invocation, eight executed, seven passed, one failed | The harness completed and one required assertion failed | Cause, any missing supporting detail, cleanup and future correction |
| Stop accepted after commit to a local fixture | Cancellation is in progress. A partial or complete effect may exist | Termination, actual fixture state and remaining descendants |
| Denied evidence read | The current caller cannot receive the requested bytes | Original execution result, other authorized readers and prior disclosure |
| Guest sealed results | No further workload mutation is permitted | External receipt of evidence, physical termination, deletion and reset |
| Host confirms termination but one disk is unaccounted for | No active execution observed under the old boot | Final disposition. The capacity remains quarantined |

Distinguish operation state, effect certainty, assertion verdict, evidence completeness and disposal in every integration. An observation handle identifies the owning scope, boot, run, object revision and permitted range. Bind cursors to the same scope and active policy. If the journal reports a gap, obtain an authorized fresh state before continuing. A missing event cannot prove success or absence. After closure, only authorized external records remain readable.

For compatibility, exercise this contract through the [qualification plan](QUALIFICATION.md), [offline journey](OFFLINE_JOURNEY.md) and [conformance register](CONFORMANCE.md). Publish synthetic observations and limitations separately from any release decision.
