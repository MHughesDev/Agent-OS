# End-to-end software testing

A test claim must identify exactly what ran, the environment it ran in, the assertions observed and the parts that were skipped or simulated. The guest should accommodate new ecosystems through profiles. It cannot prove the behavior of a platform, provider or piece of hardware that was absent.

## Plan contract

An admitted test plan names a source digest and workspace revision, tool and service digests, target platform, resource profile, fixture set, permitted effects, ordered dependencies, expected cases, success predicates, timeout and retry rules, evidence settings and disposal requirements. Record the plan digest before starting. Source code and test output cannot change the expected assertions after failure.

Use a directed acyclic graph of preparation, build, service startup, readiness, migration, seed, exercise, assertion, collection and cleanup steps. Reject cycles, missing prerequisites and impossible concurrent resource demand. Parallelism is allowed only when mutable inputs are isolated or explicitly serialized. A readiness probe checks the actual required service behavior before starting dependents. A time delay alone cannot establish readiness.

Each step receives a dedicated work area, bounded environment and explicit inputs. Record its identity, attempt, start and end, declared effects, exit status, signal or reason, resource counters, fixture revision, evidence handles and coverage gaps. A control process observes lifecycle and artifact integrity independently from the test framework's self-reported values.

## Qualification matrix

These are requested capabilities for future profiles. No row indicates a passing implementation.

| Workload | Representative exercise | Evidence and limitation |
| --- | --- | --- |
| Compiled or interpreted CLI | Build against a pinned dependency graph, pass fixed input, compare output and filesystem changes | Exit state, expected versus observed digest, normalized diff and platform |
| Web UI | Start app and API, exercise a user journey with a headless browser, verify accessibility tree and backend state | Browser version, assertions, selected trace or masked screenshot. A virtual display does not prove physical rendering |
| API and database | Migrate an empty disposable database, seed fixtures, submit one logical write twice, verify one effect and persistence after restart | Migration digest, request IDs, scoped row counts, persistence and cleanup |
| Queue and background workers | Introduce duplicate delivery, delayed acknowledgement, reordering and worker interruption | Attempt trace, deduplication outcome, terminal jobs and unresolved messages |
| Multi-service application | Isolate services on named run-local endpoints, interrupt one dependency and recover | Timeline, health transitions, consistency assertions and bounded recovery |
| Desktop or graphical app | Automate an isolated synthetic display through semantic controls, validate application state | Selected accessibility elements and authorized crops. No agent control of a host desktop |
| Packages and installers | Produce artifact, install in a fresh matching sandbox, exercise startup, upgrade and uninstall | Package identity, file manifests, observed startup, rollback and residual files |
| Performance-sensitive code | Pin hardware and thermal assumptions, warm up separately, collect repeated samples under defined load | Distribution, variance, saturation and resource counters. Keep emulated results separate |
| Accelerator workload | Validate expected device assignment and compare numerical output with a named tolerance | Runtime, driver, device class, limits, result comparison and reset receipt |
| Other OS, mobile, peripheral or physical hardware | Request an independently authorized target through an external orchestrator | Separate target identity, platform-specific proof and release receipt. A guest-only simulation stays labeled simulated |

A profile may explicitly restrict network, installation, native compilation or device access. Where a task needs a missing feature, return an unsupported requirement before consuming project data where possible. An external target must have its own controller and authorization. There is no implicit permission to create another VM.

## Worked acceptance scenario

A fictional invoicing application includes a browser, HTTP service, queue worker and database. The plan expects exactly one invoice and one queued notification after a duplicate submission. All parties use synthetic identities. The notification destination is a run-local test sink.

The [offline verification plan](OFFLINE_JOURNEY.md) fixes the application identities, eight required assertions, interruption boundary, healthy and defective variants, evidence owners and replay rules. The full trial needs a separately admitted service profile. A smaller run can demonstrate an individual step only within its declared scope.

1. Mount the approved source and offline dependencies, build the application and record the output digest.
2. Start the database and queue, apply migrations and seed a fixed account. Verify readiness by reading the fixture through the service.
3. Launch the browser against a private virtual display. Submit the invoice twice using the same test business key. Interrupt the worker after it records completion but before acknowledgement.
4. Restart the worker and query the database, sink and browser. Check the invoice count, visible amount, delivery count, remaining jobs and duplicate handling. Record separate assertions.
5. With a deliberately faulty fixture, demonstrate that a second delivery fails the test even if the process exits successfully. The compact result identifies the exact failed count and a trace handle.
6. Stop all processes, release volumes and verify no external notification, host mutation or surviving service. A missing cleanup receipt leaves the run operationally unresolved.

This example qualifies a synthetic application journey. It provides no evidence about a real payment provider or delivery service.

## Verdict semantics

| Test result | Meaning |
| --- | --- |
| `pass` | All required cases ran against the declared target and passed with complete required evidence |
| `fail` | At least one required assertion failed. Preserve the first failure and list incomplete coverage |
| `incomplete` | Missing required tests, evidence, target fidelity or trustworthy observation prevents a pass |
| `blocked` | Authorization, capacity, package availability or required feature prevented execution |
| `cancelled` | Confirmed interruption with executed, skipped and unknown observations separated |

Track operation status, test verdict, effect certainty and cleanup status independently. For a missing application exit code or contradictory evidence, require reconciliation. A successful process with no discovered tests cannot pass a plan expecting cases. A flaky result remains visible when a retry passes. Never erase the first observation.

Only retry a step after proving its effects are absent, safely repeatable within a disposable fixture, or isolated in a fresh environment under a new operation ID. Record why the retry is allowed, cap attempts and include all attempts in time and cost. A lost reply uses [operation reconciliation](PROTOCOL.md) first. An automatic retry cannot write to a live external system.

## Evidence and reproducibility

Record the release, profile, source, dependencies, fixture and plan digests, platform, locale, time zone, random seed when controlled, clock mode, resource allocation, test selection and known sources of nondeterminism. Preserve compact case-level results, limited diagnostic excerpts and a signed or authenticated manifest of exported artifacts. Imported test reports remain untrusted data. A digest establishes byte identity only.

A replay creates a fresh isolated run with the recorded inputs and compares normalized assertions and declared tolerances. Mask volatile identifiers only through a versioned rule. Differences outside those rules fail reproducibility review. Retention limits take precedence over replay convenience. If a required artifact is no longer available, report the missing input.

The first implementation milestone requires a deliberate fault, an empty-test plan, stale fixtures, aborted startup, resource exhaustion, dropped completion, repeated delivery and failed cleanup. See [conformance cases](CONFORMANCE.md).
