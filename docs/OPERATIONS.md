# Reliability, performance and operations

The guest has no on-call console or interactive repair mode. The controller observes a small set of authenticated signals, stops unsafe work and rebuilds from an approved image. Operators use external systems for policy, incident review and support.

Follow the [qualification plan](QUALIFICATION.md) for profile-specific operating trials, fault positions, comparison rules and the evidence needed after a component changes.

## Lifecycle and health

| Phase | Entry and expected signal | Failure response |
| --- | --- | --- |
| Reserved | Controller owns a machine reservation and boot identity | Release unused capacity only after proving no machine exists |
| Booting | Firmware and root checks progress within the startup deadline | Quarantine integrity failures. Stop unresponsive machines |
| Ready | Verified channel, self-checks, capabilities and unassigned state | Refuse admission on mismatch. Destroy an idle guest at its hold limit |
| Bound | Exactly one authorized run, current fence and effective limits | Refuse any second owner. Fence on uncertain continuity |
| Running | Workload progress, journal sequence, lease freshness, resource headroom and observed device state | Suspend admissions on degraded controls. Stop the affected workload when required |
| Draining | No new mutations. Stop descendants, finalize measurements and settle evidence | Enforce bounded cleanup even if export fails |
| Terminated | Host confirms power-off and revoked authority | Keep unresolved external effects visible |
| Disposed | Verified deletion or authorized retention of every mutable asset and release of devices | Withhold capacity and alert the host if evidence is missing |

Quarantine is an external hold that can apply at any phase. It prevents admission and resource reuse pending resolution. It does not keep a compromised workload running. An unexpected reboot or restored image cannot transition directly to running.

## Observability

Record clock quality, release and profile, controller version, transition sequence, operation counts and reasons, lease age, control queue depth, CPU, memory, block I/O, disk pressure, package-cache state, network bytes, device reset results, evidence backlog and cleanup latency. Separate coarse aggregate metrics from scoped audit records. Keep labels low-cardinality. Run IDs belong in protected traces. Emit no raw arguments, tokens, source blocks or customer filenames to shared metrics.

The controller durably records intent before dispatch and observes acceptance, effects, evidence disposition and destruction separately. An independent watchdog uses host time and engine state to detect guest loss. An event gap prompts an authoritative read. A healthy heartbeat cannot establish that tests passed or cleanup succeeded.

## Proposed performance objectives

These targets are hypotheses for the first release profile. No values have been measured. Reference a named x86_64 accelerated host with SSD storage, the [small workload profile](WORKLOADS.md), a locally verified disk and a pinned offline fixture. Record host CPU class, firmware, engine, kernel, memory, contention and storage. Report cached and uncached behavior separately.

| Measurement | Initial goal | Measurement boundary |
| --- | --- | --- |
| Local cold boot | p95 at most 10 seconds | Engine start to authenticated readiness, including integrity and capability checks, excluding disk download |
| Control responsiveness | p95 at most 50 ms idle and 250 ms under rated load | Controller dispatch to authenticated read receipt for a small local observation, excluding model transport |
| Idle guest memory | At most 512 MiB resident in the reference guest before work | Report guest and host overhead separately, with reclaimable page cache identified |
| Warm workload launch | p95 at most 2 seconds | Accepted start to first process observation with all verified layers already local |
| Revocation | Deny new effects immediately on receipt. Target confirmed local workload stop within 5 seconds | Measure signal delivery separately from actual stop and from disposal. A missed bound triggers host enforcement |
| Routine disposal | p95 at most 30 seconds | Fence to verified disposal on the reference ephemeral backend. Never infer success from elapsed time |

Collect at least 100 cold boots and 1,000 bounded reads across three independent sessions per tested profile. Report sample size, median, p95, p99, maximum, errors, cold misses and timeouts. Test single and concurrent guests until the declared capacity limit. Include output floods, saturated storage, network interruption and device loss. Set a capacity ceiling below the first observed control-path degradation and retest the stated headroom. Publish resource cost per completed workload alongside [token cost](CONTEXT.md).

Prefer lazy workload retrieval, digest deduplication, bounded streaming, immutable layer reuse, batched reads and deterministic summaries. Avoid live snapshots or warm reuse of assigned machines. A performance improvement cannot weaken authentication, verification, isolation, cancellation or data deletion.

## Recovery playbooks

| Signal | Immediate containment | Reconciliation and exit |
| --- | --- | --- |
| Invalid signature, revoked disk or root integrity fault | Block new boots and isolate affected machines | Match digests against release records, replace with a permitted release and repeat integrity cases |
| Lost channel or untrusted time | Stop new effects and transfers, enforce earliest deadline from host and guest | Reauthenticate the same live boot and fence or terminate. Resolve outstanding operation IDs from authoritative evidence |
| Missing completion after dispatch | Hold duplicate attempts and mark unknown | Match guest journal, external receipts and fixture state. Append a verified resolution or preserve unknown |
| Full disk, memory pressure or runaway output | Stop the consuming group, preserve control capacity and record truncation | Verify termination, check journal continuity and retire the guest. Reprofile only with a new grant |
| Credential or data exposure | Cut transfers, revoke affected identities and restrict evidence access | Identify recipients and derivatives, rotate credentials, document disposition and verify closure through the controller |
| Device reset or storage cleanup failure | Quarantine the affected device, media or host allocation | Obtain a verified reset or approved sanitization receipt before returning capacity |
| Controller restart or split ownership | Freeze scheduling on uncertain machines, consult the durable lease authority | Restore the current fence, compare real host state, stop orphaned machines and reconcile before placement |
| Missing or corrupt evidence | Deny a passing result where proof is required | Retry a permitted read of the same sealed bytes or record evidence loss. A fresh run remains distinct |

### Shutdown sequence

For normal completion, stop new effects, reap process groups, close service edges, flush bounded journal state, seal results, transfer authorized artifacts and record acknowledgments before the deadline. Then fence, stop the VM, revoke keys, dispose of scratch and private content, reset devices and release capacity. For emergency revocation, fence first, block transfer, force stop if required and accept only controller-side observations or specifically authorized incident evidence. Never delay containment for a diagnostic export.

A disposal receipt identifies machine, boot, run, final fence, termination evidence, storage objects, device resets, disposition of each retained artifact, timestamp, verifier and unresolved items. A guest self-report cannot close this phase. Lost cleanup evidence triggers a hold. The host decides which sanitization method is suitable for each storage backend and records its verification.

## Release and rollback

Promote a signed digest from isolated qualification to a small opt-in canary group, then wider cohorts. Compare boot failures, unknown effects, revocation latency, cleanup success, workload regressions and cost against the previous allowed digest. Stop promotion on any authority, integrity, isolation, leakage or disposal failure. Hold performance regressions for profile review. Publish unresolved compatibility issues.

Rollback changes new reservations to a previously qualified, still trusted image. Drain active runs only if safe. Otherwise revoke and terminate. Record both digests and preserve operation IDs for reconciliation. A withdrawn digest is never a recovery path. For end of support, publish retirement dates, block new bindings after the cutoff, settle active runs, retire release metadata according to trust policy and verify that required historical evidence remains readable.
