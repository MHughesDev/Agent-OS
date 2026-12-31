# Workloads, packages and hardware

The workload manager gives an agent reproducible environments for arbitrary project code within explicit capabilities. System updates, workload dependencies and project files have different trust and lifetime rules. Keep them separate.

The [environment specification](ENVIRONMENTS.md) defines how a future supervisor selects an exact profile, resolves compiled and interpreted dependencies, publishes an immutable view, supervises service restarts and verifies hardware use. It includes refusal and recovery checks for PKG-01–02, ISO-01–03 and DEV-01–02.

## Three package layers

| Layer | Owner and inputs | Mutation and recovery |
| --- | --- | --- |
| Operating system | Publisher, signed kernel and verified userspace | Replace the disk through the controller. No in-place package installation |
| Toolchain and services | Approved OCI images, dependency mirror snapshots, language adapters and platform-specific lock records | Immutable by digest. Rebuild, rescan and republish a new profile for changes |
| Project workspace | Run-scoped source tree, dependency overlays, fixtures, generated data and proposed edits | Writable inside the sandbox. Export a reviewed diff or evidence by policy, then discard |

Use the [OCI image](https://specs.opencontainers.org/image-spec/) and [runtime](https://specs.opencontainers.org/runtime-spec/) specifications for portable workloads. A package identity includes ecosystem, normalized name, version, source authority, artifact digest, platform triple, dependency graph digest and profile policy. A version string alone cannot pin a build.

### Resolution and installation

1. Inspect the project manifest and lock inputs as untrusted data. Select a **declared** adapter. Do not execute discovery scripts. Treat registry overrides, plugins, remote references and install hooks as effects requiring policy.
2. Resolve only through the approved source mapping. Bind private names to their allowed source and reject ambiguous fallback to a public registry. Prefer a locked offline graph. Missing pins may yield a proposed resolution for review, never a silent lockfile mutation.
3. Return a bounded plan describing additions, removals, changed provenance, target platform, bytes, native builds, required scripts and blocked items. Compare against storage, compute, license and provenance policy before materializing.
4. Import immutable bytes through a scoped broker. Verify length, digest, signature policy, target platform and declared dependency graph. Refuse expired metadata, unsafe archive paths or excessive expansion. Promote content into a cache only after complete verification.
5. Build native components and allowed lifecycle scripts in a separate disposable sandbox with no host credentials, no uncontrolled internet and an explicit output manifest. A failed script invalidates its output. Never publish generated artifacts into a trusted shared cache automatically.
6. Mount the verified dependency view read-only. Keep package state writable only within a quota-bound overlay. Record every resolved digest and the active compiler, runtime, locale and architecture in the result.

Initial adapter candidates are Cargo, npm-compatible lockfiles, Python wheels, Go modules and generic OCI toolchains. Use established ecosystem resolvers under a common plan and evidence contract. Qualify each independently, including platform-specific artifacts, private mirrors, native extensions and an offline miss. A missing adapter returns unsupported. A new language should generally require a workload profile and resolver adapter only.

## Isolation and resources

Start a separate unprivileged sandbox for each build, service or test role. Give it private process, user, mount, network and IPC namespaces, a read-only root, explicit writable mounts, a minimal device list, no ambient capabilities, no privilege escalation, a reviewed syscall profile and a mandatory access policy where required. A test that needs privileged operations requires a distinct qualified profile or an external target. An agent cannot relax the sandbox to make a test pass.

Use [cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) plus filesystem quotas, bounded streams and host enforcement. [Seccomp](https://docs.kernel.org/userspace-api/seccomp_filter.html) is one layer. The guest kernel is shared by its containers. Unrelated trust domains require separate VMs.

| Proposed initial small profile | Starting ceiling or rule |
| --- | --- |
| VM capacity | 2 virtual CPUs, 4 GiB RAM, 16 GiB writable storage. Reserve at least 1 GiB RAM and 2 GiB storage for control, journal and cleanup |
| Workloads combined | Up to 1.5 CPUs, 3 GiB RAM, 14 GiB writable including caches and evidence, 512 processes and 4 concurrent steps |
| Evidence | 64 MiB per run, 8 MiB per stream, 64 KiB per control frame. Return omission counts and enforce any lower grant |
| Time | 15-minute run and 5-minute step, renewable lease subject to the shorter authority window |
| Networking | Isolated loopback and declared run-local service edges only |
| Hardware | Virtual CPU, bounded virtual block storage and workload-safe virtual devices. No physical passthrough |

Admission reserves peak concurrent demand plus control headroom. The scheduler checks sum of reservations before launching parallel steps. Meter CPU time, peak memory, writable bytes, I/O, task count, wall time, network and accelerator time separately. On exhaustion, stop the affected group and dependent steps, preserve a bounded diagnostic, release reservations and report the limiting resource. Continue to process revocation even when the workload is saturated.

Count resident services against the step ceiling until their process groups exit. The [full browser and queue trial](OFFLINE_JOURNEY.md#2-admit-an-environment-that-can-actually-run-it) needs eight available steps in a separately admitted profile. Keep the small profile for bounded jobs that fit its four slots.

### Files and networking

Expose opaque workspace handles. Resolve paths beneath the authorized root and verify the object actually opened. Reject traversal, unexpected hard links, out-of-scope symlinks, device nodes, uncontrolled mounts, archive expansion above limits and conflicting revisions. Bind changes to a base revision. A failed multi-file edit leaves the previous revision intact. Disposable volumes start empty or from verified fixtures. Do not mount a host checkout directly.

Service discovery uses opaque names on a private per-run network. Each declared edge identifies source, destination, protocol, port, byte ceiling and expiry. Deny access to the controller, host, metadata endpoints, unrelated private networks and public destinations by default. Enforce at the host as well as inside the guest. Where policy permits a remote dependency, use an authenticated broker with destination verification, controlled name resolution, redirect rechecks, request limits and scoped credentials held outside the job. Prefer recorded synthetic fixtures.

## Hardware mediation

The host assigns the hardware. The guest enumerates only the granted logical class, driver contract, memory and operation limits. The agent requests a named capability, never a raw host path, firmware operation, host bus address or arbitrary device mapping.

| Capability | Required evidence before exposure | End of use |
| --- | --- | --- |
| CPU features | Engine-reported architecture and instruction set confirmed inside the guest | Save the observed profile with performance evidence |
| Storage and high-throughput I/O | Explicit quota, isolation, throughput limits and safe disposal method | Flush permitted outputs, revoke handles and verify destruction |
| GPU or compute accelerator | Compatible driver and runtime, assignment isolation, bounded memory, host reset capability and isolation review | Drain outstanding work, revoke access, reset and verify memory handling before reuse |
| Virtual display, audio or sensors | Synthetic device, fixture provenance and bounded capture policy | Stop capture, retain only approved evidence and dispose of buffers |
| External device or specialized target | Independent exclusive lease, authorized bridge, timeout and emergency stop | Controller confirms release and required reset separately |

A lost device interrupts dependent steps. Report partial or unknown effects and stop the affected graph. A new device requires fresh negotiation. CPU fallback requires a separately admitted run and distinct result classification. Shared physical accelerators remain disabled until isolation and cleanup are demonstrated for the exact backend.

## Cache and disposal

Share only validated public immutable artifacts. Scope private caches by tenant, trust source, policy version, architecture, toolchain and content digest. Hide cross-scope hit information. Limit total size and age, verify reads, remove corrupted entries and evict only unreferenced layers. A revoked source invalidates affected admissions. Never promote writable overlays, credentials, personal data, test databases or model context to a shared cache.

At shutdown stop dependents before dependencies, reap child processes, revoke devices and mounts, seal authorized evidence and send a bounded resource summary. A cleanup failure blocks reuse and invokes [host reconciliation](OPERATIONS.md).
