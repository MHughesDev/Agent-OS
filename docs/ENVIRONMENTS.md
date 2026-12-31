# Reproducible workload environments

**Proposed profiles for AOS-05, AOS-06 and AOS-11.** These extend [workloads](WORKLOADS.md) under the [configuration contract](ARCHITECTURE.md#configuration-contract). No ecosystem, device or container profile is qualified. The [conformance register](CONFORMANCE.md) owns PKG-01–02, ISO-01–03 and DEV-01–02.

The first useful environment can compile one locked project and exercise it with an independently pinned test client while disconnected. Resolve from a declared inventory of verified objects. This gives an agent a way to explain what is missing before running any project code. A machine that happens to have the requested compiler installed cannot satisfy this requirement without the same recorded inputs.

## 1. Select a profile

An environment profile is a versioned agreement between the publisher of its inputs, the controller admitting it and the supervisor enforcing it. A project's suggested tool versions and service list are untrusted requirements. Match them against one permitted profile, pin the selection for the run and return any mismatch before materialization. Never construct a more permissive profile by combining the privileges of several candidates.

| Bound input | Minimum distinction | Change requiring a new decision |
| --- | --- | --- |
| Execution platform | Guest architecture, instruction set, ABI, runtime and available isolation controls | A native executable would instead require emulation |
| Build and target platforms | Tools that execute during the build, output format, target architecture and intended runner | A cross-build now claims the artifact ran on the target |
| Package universe | Resolver revision, source policy, frozen catalog, artifact inventories, trust and expiry evidence | A same-name object appears under another authority |
| Container roles | Per-role image identity, permitted process, inputs, writes, dependencies and outputs | A service now needs a writable dependency tree |
| Service graph | Directed edges, storage lifetime, health criteria, allowed restarts, invalidation and shutdown order | A client now needs a previously unlisted endpoint |
| Workload limits | Peak reservations, per-step ceilings, deadlines, permitted evidence and disposal policy | A new mandatory service exceeds the peak |
| Hardware | Required and optional classes, fidelity, features, driver pairing and reset obligations | The controller offers an alternate device or lower assurance |

Record the selected profile digest separately from the actual materialized environment digest. The latter names the selected artifacts, resolved graph, observed platform, device fidelity and applicable launch specifications. Scope mutable workspace revisions and run-specific handles separately so that two independent runs can compare their immutable inputs without sharing authority.

## 2. Resolve the entire dependency graph

Use the existing [package operations](PROTOCOL.md#operation-catalog). For the first offline profile, the controller provides an authorized snapshot of metadata and a list of available content digests. Its expiry and revocations must be checkable offline. No registry search, project code, network fetch or package installation occurs during `package.plan`.

1. **Identify roots.** Parse a bounded set of manifest and lock editions with the declared adapter. Bind workspace members, feature choices, build mode, extras, test dependencies, target selectors and any local package paths to the exact workspace revision. Reject conflicting locks, unknown mandatory options, ambiguous names and mutable references.
2. **Resolve per use.** Compute dependency closure separately for build tools, native extensions, application runtime and tests. Distinguish build-host and target conditions. Preserve required parallel versions and their consumers. Each edge identifies why it exists and which platform and feature decision selected it. Record omitted optional edges with reasons. Reaching an already visited node never silently satisfies a new constraint.
3. **Check provenance.** Resolve normalized names against the approved source mapping before matching bytes. Require the selected version, source, platform, digest and available artifact to agree. Record a digest for local tree dependencies. A missing private package cannot fall back to a public artifact with matching name and version.
4. **Bound the work.** Apply ceilings on decoded metadata, graph size, edge count, depth, file count, expansion, resolution time, native builds and total scratch demand. Deduplicate immutable payload bytes by authorized identity while reserving each writable copy. Reject an unsatisfiable build order or unsupported cycle. Any ecosystem-specific grouping must have a qualified deterministic order.
5. **Compare.** Return the selected graph digest and bounded differences from the requested lock, including changed sources, platform omissions, missing artifacts, hooks and resource shortfalls. Prioritize blockers. Page only the authorized inventory. A partial page never implies a complete closure. A proposed replacement lock is a review artifact and cannot be prepared until independently admitted.

### First two adapters to qualify

| Candidate | Required inputs | Refusal and validation cases |
| --- | --- | --- |
| Compiled Cargo workspace | Exact lock and workspace membership, toolchain, target, selected features, dependency source mapping, vendored artifacts and approved native inputs | Include build dependencies, build scripts and procedural macros in the execution review. Exercise a changed workspace member, feature-dependent crate, unpinned source and unavailable native library. Compare selected features and produced artifact identity |
| Interpreted Python client | Exact interpreter, ABI, target tags, permitted extras and markers, complete transitive lock, one approved wheel selection per required package and target | Begin with wheels only. Refuse a source distribution, ambiguous wheel choice, changed artifact or absent target. Verify the installed file inventory and imports inside the restricted test process |

Both adapters must build from a cold approved inventory and a warm verified inventory with the same selection. Other adapters can reuse this decision structure while supplying their own lock semantics. A profile that only runs an existing OCI image qualifies neither resolver.

**Worked selection.** A compiler helper runs on x86_64 while the selected output targets another architecture. The interpreter used by the tests also runs on x86_64. A mirror containing the target build of the helper and the host interpreter still lacks the host helper. Report the missing host artifact. Once supplied under a fresh approved plan, a successful cross-build can satisfy compilation only. Execution requires a qualified target.

## 3. Prepare and publish a package view

Treat `package.prepare` as an effect. Bind it to the exact workspace revision, lock, resolver, profile, selected graph, source policy and current grant. A changed lock or withdrawn source invalidates the prepared decision. Reconcile a lost acknowledgement under the original operation before asking for further work.

| Stage | Required behavior | Failure disposition |
| --- | --- | --- |
| Reserve | Check the approved inventory and peak demands for compressed objects, expanded content, staging, generated files and final views | No import on a shortfall. Report the constrained dimension |
| Verify | Import authorized objects into private staging. Verify size, digest, provenance, freshness and platform before use | Isolate invalid bytes. An invalid cache entry cannot satisfy another request |
| Expand | Enforce limits while decoding. Check final paths, ownership and file types, conflicting names, link targets and every layer replacement | Discard staging on ambiguity or quota exhaustion. Preserve the previous view |
| Build | Run allowed hooks, compilers, macros and package tests under a separate constrained role with listed inputs and outputs | Stop descendants on failure. Reject undeclared outputs. Retain only authorized diagnostics |
| Publish | Verify final inventory, graph identity, permissions and source validity. Commit the immutable view and result together | Before commitment an abandoned stage stays inaccessible. After commitment resolve the existing receipt |
| Retire | Revoke views, close mounts and dispose of private staging and outputs after all permitted consumers exit | Hold unresolved assets for controller reconciliation |

Prefer separately reviewed, immutable toolchain layers to installing tools during every run. A newly generated file stays run-local even when two builds produce identical bytes. Only an independent publication process can qualify it for future use. Cache partitioning, revalidation and withdrawal follow [cache and disposal](WORKLOADS.md#cache-and-disposal). Compare cold and warm failures as well as successes. Neither timing labels nor error detail may reveal another scope's inventory.

## 4. Construct the container and service graph

Resolve each OCI index to the permitted platform manifest, configuration and ordered layer digests. Verify the final root view, including deletions across layers. Inspect image defaults as requests. Resolve the actual executable, argument vector, working directory, user, environment names, limits and mounts from the admitted role. No inherited host environment, arbitrary image-defined hooks, interactive terminal, implicit volume, published port or shared daemon socket.

Mount immutable inputs read-only. Give each role its own scratch, process limits and scoped run-local endpoints. Transfer artifacts between roles by sealed inventory or an explicit volume with one writer. Freeze a writer before granting a consistent reader view. A writer crash before publication leaves dependent readers blocked. A test or service restart can reopen only its specifically declared run-local data.

### Service lifecycle

1. Validate an acyclic startup order and a separate allowlist for communication. Two started services may exchange requests in both directions when authorized. Neither may require the other to be ready first if that would deadlock startup.
2. Reserve the maximum simultaneous roles, including probes, retry overlap, helpers and evidence capture. Count a running service until its entire process group has exited. Reserve control capacity independently. A job waiting on an unavailable service does not gain a larger time budget.
3. Start in dependency order. Assign opaque run-local names and a fresh instance identity per launch. Check a bounded behavioral probe against the intended instance and fixture. Log the first success and the final failure reason. A listening socket alone cannot satisfy a database migration check.
4. On loss of readiness, stop admitting dependent work. Determine which already started actions are confirmed, partial or unknown. Allow only declared restart points within the attempt and time ceilings. Invalidate old endpoints and recheck persisted volumes, schema and fixture identity before restoring dependent access.
5. Stop consumers before providers. Preserve required evidence within the deadline. Confirm process-tree exit, release endpoint bindings and revoke mounts. A surviving descendant retains its resource reservation and blocks clean shutdown.

**Admission example.** The small profile permits four concurrent steps. Three resident services plus one test consume all four even when CPU is idle. A parallel verifier would exceed the limit. Serialize it only if its required observations remain valid. Otherwise require a separately approved profile. The [offline journey](OFFLINE_JOURNEY.md) names its larger peak explicitly.

### A first offline job for the small profile

Start with a fictional command-line program that groups package weights by destination and an independently authored client that checks its output. One synthetic input contains two rows for location A weighing 250 and 750 grams and one for B weighing 500 grams. The expected ordered result is A with 1,000 grams and B with 500 grams. Freeze that answer outside the compiled program's writable view. Use integer units throughout.

1. Prepare the locked compiled workspace and the pinned interpreted client from the same offline inventory under separate dependency views. Each includes at least one transitive dependency. Verify that a clean preparation and a verified cache hit select exactly the same graph.
2. Build the executable in a dedicated role. Record the toolchain, target and artifact digest. End the builder before mounting the sealed artifact in a fresh test role. Carry over no compiler cache, source write access or service credentials.
3. Exercise the binary with the fixed input and no network. Have the checker compare the exact set of locations, units, order and totals from the captured output. Include exit status and any unauthorized file changes in the verdict. A number printed by the program about its own success is irrelevant.
4. Repeat on a fresh guest with a faulty fixture that keeps only the last weight for each location. Require a precise failure for A, expected 1,000 and observed 750, even on a normal exit. Separately remove a transitive dependency and require a package refusal before launch.
5. Drop one execution reply and resolve the original operation. In another fresh run withdraw the lease during execution and verify stop and disposal independently. Do not combine those interventions with the arithmetic fault when identifying its cause.

This exercises offline resolution, role separation, evidence and failure reporting without resident services. It cannot establish browser, database or queue behavior.

## 5. Confirm hardware before making claims

Use `device.inspect` to compare the controller's assigned class with observed guest support. It grants no device access. Bind permitted use to the role, operation, lease, driver contract, measured features and limits. A job sees the smallest logical capability. The host controls physical mapping, reset and reuse.

| Requested property | Observation needed | Counterexample to reject |
| --- | --- | --- |
| Native CPU execution | Architecture and required feature agreement, declared execution mode and evidence the target executable ran | A compatible file format or successful cross-build |
| Storage durability across service restart | Same authorized volume edition, confirmed write boundary and a read from a new service instance | A cached response from the old process |
| Accelerated computation | Eligible driver and device pairing, process association, device-use observation, completed computation and tolerance check | Device present while a runtime silently computes on the CPU |
| Display or sensor behavior | Selected synthetic or physical input identity, capture permission, coordinate or sample conventions and fidelity | A virtual frame presented as physical-device evidence |

A required mismatch blocks staging where known. An optional capability may be omitted only when its claims are excluded and the admitted criteria still hold. A device lost during use stops affected work, invalidates unproven observations and requires independent reset evidence. No replacement under the old handle. Physical devices and new fidelity claims require separate AOS-11 qualification.

## 6. Prove the boundary

- **PKG-01 and PKG-02.** Change one transitive source, delete a host-only artifact, alter a cache entry, interrupt preparation before publication and repeat after publication. Check exact inventory or refusal, zero uncontrolled retrieval, one committed view at most and no shared promotion of generated content.
- **ISO-01 through ISO-03.** Give two fresh guests identical logical names and distinct fixture bytes. Verify separation through caches, service discovery, mounts, evidence and disposal. Exhaust each resource separately during startup and teardown. Confirm denial of host access and continued control responsiveness.
- **DEV-01 and DEV-02.** Omit a mandatory feature, then interrupt an independently qualified optional device in use. Observe refusal before staging in the first case and interrupted dependent claims plus a reset hold in the second.

A resolver, role, service or driver change gets a new profile revision. Compare selections and denials before use. Drain old work on its original profile while permitted. Withdraw unsafe profiles and select a previously qualified revision only for fresh runs with valid sources. No migration of writable package state.
