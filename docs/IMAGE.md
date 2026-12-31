# Disk image, boot and release contract

A consumer selects an operating system. A controller boots a disk in a virtual machine. That disk contains the Linux kernel, early boot environment, verified root filesystem, init, policy evaluator, supervisor, container runtime and evidence collector. Workload containers arrive separately. They cannot replace the OS or provide its initial trust.

The [independent build comparison](IMAGE_BUILD.md) specifies the pinned inputs, unsigned checkpoints, final assembly using the same reviewed signed boot artifact, repeat-boot observations and negative controls for IMG-01–04. A matching build and a qualified launch are separate release requirements.

## Release unit

The proposed first target is `agent-os` on `x86_64` with UEFI, virtual block devices, a reliable random source, monotonic time, CPU and memory limits, and a private virtual serial or virtual socket channel. No display, physical accelerator, nested virtualization or public network is required. Each supported combination needs its own [compatibility row](PORTABILITY.md).

The publisher signs a release statement covering the following groups. The controller records the exact selected statement and artifacts. A human-readable version or channel is only a search hint.

| Group | Required content and checks |
| --- | --- |
| Identity | OS ID, release version, publisher identity, release sequence, target architecture, firmware class and release channel |
| Media | File format, content digest and byte size per disk or component, expanded byte ceiling, immutable root digest, boot image digest, partition layout version and compression if any |
| Compatibility | Guest protocol major and minor range, profile and evidence schemas, required CPU features, device models, channel transports, storage minimums, time assumptions and optional capabilities |
| Trust | Signing role, key ID, signed metadata generation and expiry, minimum permitted release sequence, revocation status and verification policy version |
| Provenance | Source revision, build recipe identity, toolchain and distribution snapshot, dependency list, software bill of materials, source availability, license inventory, build attestations and independent rebuild comparison |
| Quality | Matched conformance evidence, security review date, support window, known limitations, measured resource envelope, recovery compatibility and superseded release |

Use a raw GPT disk as the first portable format. Deliver a sparse or compressed representation only with both transfer and expanded digests, limits and deterministic reconstruction rules. An engine requiring another format must verify the input, record the converter and output identity, prove the same boot/root identity, and qualify the new format independently. Reject external backing files, uncontrolled redirects, unsupported partitions and oversized expansion. Do not let a conversion change the trusted kernel command line or enable an interactive rescue path.

## Layout and privilege

| Surface | Contents | Write and lifetime policy |
| --- | --- | --- |
| EFI partition | Signed Unified Kernel Image with kernel, initramfs and fixed boot parameters including root verification material | Read-only during operation. No editable command line or fallback to an unverified kernel |
| Root and integrity metadata | Minimal userspace and approved control binaries protected by dm-verity | Read-only. An integrity error causes quarantine and controller notification |
| Per-boot delivery | Host-provided boot identity, expected controller identity, trust roots and short-lived enrollment material | Private authenticated launch path. Consume once before workload startup. Never include in release artifacts or job mounts |
| Volatile runtime | Per-boot identity keys, bounded service state and protected control buffers | Fresh for every boot. No swap or persistent crash dump of secrets |
| Run disk | Encrypted scratch, package overlays, test services, operation journal and staged evidence | Separate per run with bounded quotas. Discard after fencing and evidence disposition |
| Optional verified content | Public read-only tool and fixture layers | Admit by digest and policy. Private layers remain isolated to the authorized scope |

Keep kernel modules, init services and drivers to the qualified profile. Disable login services, terminal prompts, cloud initialization scripts, host directory shares, unrestricted device access, package prompts and job access to firmware or boot settings. A boot failure produces a machine-readable code on the trusted management path or a host timeout. There is no rescue login.

## Admission and boot order

1. **Resolve.** Select an exact disk for the requested architecture and policy. Check a trusted clock, publisher chain, metadata freshness, rollback floor, denylist, size and content digest before allocating sensitive work. Refresh from a trusted mirror or stop if freshness cannot be established.
2. **Reserve.** The controller records a machine identity, fresh boot identity, reservation, expected disk, ephemeral boot credentials and allowed device set. Prepare a clean firmware state and fresh writable media. A warm machine must be unassigned and have never held job data.
3. **Start.** Firmware verifies the allowed boot artifact. The kernel verifies the read-only root using the authenticated root digest. A host declares which boot assurances it can actually enforce. A self-reported measurement alone cannot satisfy a requirement for hardware-backed evidence.
4. **Enroll.** Establish a mutually authenticated transport, bind the controller challenge to this boot and return measured capabilities, profile and image identity. The controller matches its reservation, consumes enrollment material and checks the negotiated protocol before granting a lease.
5. **Constrain.** Probe effective resource controls, filesystem separation, clock health, network isolation and the cleanup path. Deny readiness on a missing required control. Omit optional features that fail probing.
6. **Admit.** Accept the first matching lease and run. Derive limits and initialize the bounded journal. Only then allow source, private artifacts or test inputs to enter.
7. **Retire.** Stop the job, settle evidence, revoke authority, dispose of mutable storage and terminate. A reboot ends the old run. Recovery is a new boot with a new grant.

A catalog may show a disabled entry with a safe reason such as missing firmware, insufficient memory, unsupported transport, untrusted publisher or expired metadata. A controller must never silently switch to a different OS or weaker trust profile.

## Supply chain and updates

Prefer distribution snapshots with recorded package versions, reproducible input manifests, isolated builders, separate signing authority and repeatable image assembly. Normalize timestamps and machine-specific identifiers. Compare unsigned payloads in independent clean builds. Record and explain any variance in signatures or package metadata. An unexplained executable difference blocks promotion.

Use established signing and verification tools. Adopt a release metadata model based on [The Update Framework](https://theupdateframework.github.io/specification/latest/) with independent root, target, snapshot and timestamp roles, managed key rotation and a documented offline root recovery process. Include [SLSA provenance](https://slsa.dev/spec/v1.1/provenance) and an SPDX or CycloneDX component inventory. Treat provenance, signature, scan results, licensing and conformance as distinct checks. Require a review of redistribution rights, corresponding sources, notices and component-specific obligations before serving a disk. An open source repository license cannot substitute for that review.

Publish complete replacement images. Never update a running agent's kernel or mutate a shared base. Choose the next allowed digest for new VMs, drain older instances, and quarantine compromised images according to [incident policy](OPERATIONS.md). A disconnected installation must import fresh signed metadata and verified media through its authorized offline process. Expiry blocks new admissions even if a previous boot succeeded.

## Reference specifications

- [Unified Kernel Image](https://uapi-group.org/specifications/specs/unified_kernel_image/) defines the boot artifact format.
- [Linux dm-verity](https://docs.kernel.org/admin-guide/device-mapper/verity.html) describes the root integrity mechanism and dependence on a trusted root hash.
- [Linux kernel licensing rules](https://www.kernel.org/doc/html/latest/process/license-rules.html) inform the component inventory. Individual packages still require review.
- [Conformance](CONFORMANCE.md) defines the evidence required to publish a support claim.
