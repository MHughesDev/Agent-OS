# Offline verification of a duplicate submission

**AOS-07 · proposed reference fixture.** This specifies the [invoicing journey](TESTING.md#worked-acceptance-scenario) and its [conformance cases](CONFORMANCE.md) TST-01–03, with supporting checks for API-02–04, ISO-03, CTX-01 and OPS-01. No fixture, executable, machine or result exists here.

Two submissions should create one invoice. A worker is interrupted after it records completion but before the queue receives an acknowledgement. When the queue delivers the same message again, the receiver must still have observed only one notification. A success response from the application cannot establish that last fact. An independent local receiver can.

## 1. Freeze the fixture

Use fictional account `A17`, one empty invoice list, one allowed currency label `USD`, an amount of 12,500 minor units, one logical submission key `S9` and two distinct request attempts. Pin the display locale to the fixture's US English convention and require the accessible amount `$125.00`. The labels have meaning only within a fresh fixture. No money, external message or live account is involved.

Keep four independent identities throughout the test.

| Identity | Expected relationship | Observation owner |
| --- | --- | --- |
| Submission | Two application requests with the same logical key and identical business values | Browser harness and bounded HTTP capture |
| Invoice | One committed invoice reference returned for both attempts | Database observer with an independent read-only projection |
| Notification | One logical notification tied to that invoice, enqueued once | Transaction record and queue observer |
| Delivery | Two queue delivery attempts, one acknowledgement and one receiver acceptance | Queue observer and append-only test sink |

The application stores invoice state and the notification intent together. Its fixture publisher exposes one logical item to the queue. Suppress unrelated background traffic. The receiver records each accepted invocation separately, including repeated logical notification identities. A receiver that automatically removes duplicates would hide the deliberate fault. Reject that receiver profile for this test.

The healthy worker checks the durable completion entry on redelivery. The defective variant deliberately ignores that existing completion and issues a second delivery to the test sink. It must leave the invoice, notification identity, queue acknowledgement and successful process status otherwise unchanged. Both variants exercise the same test plan and expected values. Record the exact changed worker artifact in each input manifest.

**Limit of the claim.** The interruption happens after a confirmed completion record. A failure between a receiver's acceptance and that durable record is a different uncertainty window. This exercise cannot establish universal exactly-once delivery or the behavior of an external provider.

## 2. Admit an environment that can actually run it

Pin guest release, platform, runtime, language and browser profiles, prepared dependency view, application and harness revisions, service images, schema migrations, locale, time zone, random seed, fixture revision, plan and evidence rules. Use a fixed synthetic business date for display. The real lease and operation clocks remain independent.

The [small workload profile](WORKLOADS.md#isolation-and-resources) permits four concurrent steps. The full journey uses a separately negotiated profile. Count six resident or active workload roles at peak plus an independent checker and a bounded probe or fault coordinator. A startup migration must finish before the test takes its slot. Include display and browser descendants in the browser's resource group. Any additional separately supervised role raises the required peak.

| Role | Permitted interaction | Required readiness |
| --- | --- | --- |
| Database | Application and worker access limited to their fixture tables. Checker reads the pinned projection | Schema revision, migration completion and exact seed visible |
| Queue | Application may publish. Worker may receive and acknowledge. Checker observes | Empty queue, active recovery policy and one controlled redelivery available |
| HTTP service | Browser requests, fixture database and queue only | Read returns the seeded account through the actual service |
| Worker | Queue, completion table and sink only | Consumer instance is identified and can pause at the declared checkpoint |
| Sink | Accept a bounded run-local notification. Checker reads a separate append-only view | Empty capture, repeat preservation and no forwarding |
| Browser | Private service endpoint and isolated synthetic display | Exact browser revision, expected form and accessible amount control |
| Checker | Read-only observation interfaces for browser, service, database, queue and sink | All observation sources scoped to the same fresh fixture |
| Coordinator | Pinned test barriers, bounded probes and authorized stop of the nominated worker instance | Can recognize the required barrier without reading arbitrary application memory |

**Sizing hypothesis.** For a future integrated trial, request 4 vCPUs, 8 GiB RAM, 24 GiB writable storage and at most eight active steps. Reserve at least 1 vCPU, 2 GiB RAM and 4 GiB storage outside the workload for control and cleanup. Within the remaining 3 vCPUs, 6 GiB and 20 GiB include all role reservations, temporary copies, evidence and restart overlap. Retain the small profile's time, process, stream and evidence ceilings as upper bounds. Validate each peak against [environment admission](ENVIRONMENTS.md). These are candidate limits, with no measured minimum implied. If any effective ceiling is insufficient, block the profile. Never relax an active grant.

One possible allocation for the eight-role phase follows. CPU values are thousandths of one virtual CPU. Count all descendants under the enforcing profile, including browser subprocesses and helpers.

| Role | CPU | Memory in MiB | Writable storage in MiB | Process slots |
| --- | --- | --- | --- | --- |
| Database | 550 | 1,024 | 4,096 | 64 |
| Queue | 200 | 384 | 1,024 | 32 |
| HTTP service | 350 | 512 | 1,024 | 48 |
| Worker | 300 | 512 | 1,024 | 48 |
| Sink | 100 | 128 | 256 | 16 |
| Browser | 950 | 2,304 | 3,072 | 192 |
| Checker | 250 | 384 | 512 | 32 |
| Coordinator | 100 | 128 | 256 | 16 |
| Total assigned | 2,800 | 5,376 | 11,264 | 448 |
| Remaining within the workload ceiling | 200 | 768 | 9,216 | 64 |

Charge persistent build outputs, package copies, shared temporary storage and up to 64 MiB of authorized evidence against the remaining storage. Admit build and migration phases separately against the same overall limits. Stop the old worker before launching its replacement so neither its process group nor its step slot is counted as free prematurely. Extra process slots are headroom within roles and confer no ninth step. Bound the entire service phase by the earliest resident service deadline, including readiness and final collection. Lease renewal cannot renew a step.

Keep the network private to the fixture. Permit only the declared run-local edges. Use the controller for supervised lifecycle observations, including independent confirmation of worker exit. Keep the expected answers, checker output and fault schedule outside application-writable storage. Untrusted application-provided test reports can help diagnosis only.

## 3. Execute under reproducible barriers

The controller receives one logical `test.start`. Internal step identities identify the plan node and attempt. A repeated transport request for that operation must never be used to induce the application duplicate. Send the two application requests deliberately within the admitted graph.

1. **Prepare.** Verify the offline graph, build once, freeze the output and start storage and the sink. Apply migrations to an empty volume, seed the account and verify all initial counts. Start the HTTP service and register the worker with delivery gated. Establish browser and checker readiness.
2. **Submit.** Enter the amount through the browser. Send the first request and observe its committed response. Repeat the same logical request through the fixture's browser retry path using a distinct request attempt. Verify the captures before releasing delivery. A disabled second button with no second HTTP request leaves this test incomplete.
3. **Confirm initial state.** Read the invoice and the durable notification intent after the application commits. Verify one queue publication. Establish a read boundary that excludes pending writes. Open the first delivery gate only after the relevant observers are ready.
4. **Interrupt.** Observe the first receiver acceptance and the worker's committed completion entry. Hold the acknowledgement at the test barrier. Confirm the queue still considers that delivery unacknowledged. Terminate the nominated worker through the plan's permitted interruption. Wait for independent process-tree exit. A missed barrier invalidates the intended fault trial.
5. **Recover.** Start a fresh worker instance with the same approved service inputs and fixture volumes. Make the unacknowledged notification eligible once under the declared queue recovery rule. Require a new delivery attempt for the same logical item. Record the completion lookup, any sink invocation and the queue's final acknowledgement.
6. **Check persistence.** Once publication and delivery have settled, quiesce writers. Restart the HTTP service against the original run-local database and reload through a fresh browser view. Check the database, queue and sink at a consistent observation boundary. This checks application restart against retained storage. A power-loss durability claim would require a separate trial.
7. **Close.** Disable new work, collect the final authorized observations, stop dependents before storage and dispose of the VM through the controller. Distinguish a complete application verdict from a missing stop, export or destruction receipt.

Use observed milestones instead of arbitrary sleep durations. Bound every barrier by its plan timeout and all shorter active deadlines. A queue redelivery that races ahead of the controlled interruption cannot count as the intended recovery test. Do not extend a lease or create an extra delivery to repair a missed barrier.

## 4. Evaluate eight required assertions

Use these ordered fixture assertions for the [compact observation](CONTEXT.md#example-observation). The numbers are local case labels inside this plan. Every assertion requires its own observation, evidence revision and result. Verifying one never grants credit for another.

| Case | Predicate after the required boundary | Independent evidence |
| --- | --- | --- |
| 1 | Two captured requests, distinct attempt identities, same submission key, account, amount and currency | Browser action timeline plus redacted service ingress |
| 2 | Both responses resolve to the same nonempty invoice identity | Matched response references |
| 3 | Exactly one committed invoice for the key, account `A17`, amount 12,500, currency `USD`, still present after restart | Before and after database projections |
| 4 | Fresh browser view lists one invoice with the expected identity and accessible amount `$125.00` | Selected semantic elements and the post-restart service read |
| 5 | Exactly one durable notification intent for that invoice and one logical queue publication | Committed intent reference and queue publication history |
| 6 | First acceptance and completion precede interruption, the first acknowledgement is absent, the replacement instance receives the same item exactly once | Sink receipt, completion revision, observed exit and ordered delivery references |
| 7 | Final queue has zero pending and in-flight items, one acknowledgement, no dead letters and no outstanding publisher work | Queue and publisher snapshots after quiescence |
| 8 | Exactly one sink acceptance for the notification across both worker instances | Complete append-only receiver projection at the final boundary |

A required observation can be unavailable, contradictory or present. Missing rows in an unverified capture cannot establish zero invocations. A conclusive failed assertion stays visible even when another is unobserved. Apply [verdict semantics](TESTING.md#verdict-semantics). Preserve actual attempts, omissions and uncertainty separately from the test verdict.

### Six-event diagnostic page

The following synthetic span illustrates the permitted trace for case 8, events 14–19 at trace revision 3. These ordinals belong to a bounded diagnostic projection. Preserve each source's original operation and sequence independently. Establish cross-source order through the barriers and correlated receipts, never by comparing unsynchronized clocks.

| Event | Healthy observation | Defective observation |
| --- | --- | --- |
| 14 | First sink acceptance confirmed | Same |
| 15 | Completion committed, acknowledgement held | Same |
| 16 | First worker terminated, queue delivery outstanding | Same |
| 17 | Replacement receives the same notification | Same |
| 18 | Existing completion observed, delivery suppressed | Second sink acceptance confirmed |
| 19 | One acknowledgement, one total sink acceptance | One acknowledgement, two total sink acceptances |

An agent can identify the first divergence at event 18. The evidence supports a duplicate after redelivery. It does not by itself identify the exact line of source or establish the cause of an unrelated production incident. Further detail requires an authorized, revision-bound read.

## 5. Vary one condition at a time

| Variation | Expected observation | Disallowed conclusion |
| --- | --- | --- |
| Healthy worker | Eight executed and passed with all required evidence | A provider or real delivery service was tested |
| Defective worker exits successfully | Eight executed, seven passed, case 8 failed with observed count two. The test operation may succeed | The successful exit clears the failed assertion |
| Empty discovery or one omitted assertion | Zero collected or a named gap against eight required. Mark incomplete absent another proven failure | A reduced plan passed |
| Stale seed, altered lock or missing artifact | Refuse before affected execution. Identify the invalid prerequisite | Replace inputs from the network |
| Startup aborted or workload memory exhausted before capture | Show the failed stage, unobserved cases, control availability and disposition of descendants | Missing evidence proves a negative count |
| Dropped completion reply | Resolve the original operation. If reliable proof is gone, retain uncertainty | A second launch is an acknowledgement check |
| Worker stops before the completion barrier | Preserve actual receiver evidence and classify the intended interruption as unobserved | A different ordering reproduced the required fault |
| First run fails and a subsequent isolated repeat passes | Keep both verdicts, changed inputs, reproducibility status and combined consumption | The latest attempt supersedes the failure |
| Lease revoked during collection | Stop access and effects, block late exports and track controller disposal independently | Continue to fetch the missing assertion after revocation |
| Failure deleting scratch after complete healthy observations | Preserve the test result, quarantine unresolved capacity and track the disposal owner | The full qualification passed |

## 6. Reproduce and compare

Replay the same variant on a fresh authorized guest using the recorded immutable manifest. Compare semantic identities by their relationships, exact monetary values, assertion results, coverage, event ordering at barriers and observed side-effect counts. Allow only predeclared substitutions for opaque IDs, absolute timestamps and host-specific measurements. Preserve the mapping within each run. Two distinct requests or deliveries must never collapse into a single normalized event.

Compare a repaired worker in a separately identified run against the defective control and the original expected predicates. A changed application artifact is a new treatment. Keep the old failure, exact change and fresh conclusion linked. If an input has expired, access is withdrawn or the controller cannot confirm required disposal, record the unresolved condition. No recovery from a live guest snapshot.

Report a separate result for TST-01, TST-02 and TST-03. Supply a reviewer with the permitted environment manifest, barrier trace, eight assertion dispositions, missing observations, authorized evidence receipts and independent disposal evidence. Repeating this exercise through a second controller can support interoperability review only after the independent integration gates also pass.
