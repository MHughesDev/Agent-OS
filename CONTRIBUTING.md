# Contributing to the Agent OS design

The current artifact is a specification for a reusable open source guest OS. There is no binary, package registry, hosted service, cloud account, paid tier or supported production installation. [The roadmap](ROADMAP.md) records future engineering work. [Repository guidance](AGENTS.md) applies to automated contributors too.

## Propose an improvement

Start with a concrete workload and what the agent should observe. Identify the current contract, the component responsible, the failure a user could see and the observable acceptance result. Use fictional data and portable names. A proposal for a particular controller must explain how another independently developed host could meet the same requirement.

| Change | Include in the proposal |
|---|---|
| New OS or architecture profile | Boot and device assumptions, capability discovery, supported and unsupported behavior, initial measurements, reset proof and rollback |
| Toolchain or language ecosystem | Immutable inputs, resolver and lock verification, script behavior, offline mode, cache boundaries, dependency inventory and expected diagnostics |
| Operation or result | Preconditions, request identity, least authority, output budget, evidence, timeout and duplicate behavior, capability negotiation and retirement |
| Performance improvement | Paired repeatable method, hardware and versions, failed cases, tail latency, memory, token measurement, regressions and cost per correct result |
| Changed invariant | Alternatives, affected profiles, denial cases, migration, recovery, version impact and independent review |

A pull request should name the relevant [conformance cases](docs/CONFORMANCE.md), distinguish a design review from a measured result and state any remaining uncertainty. Preserve the smallest safe common contract. Put optional hardware and host-specific features behind independently negotiated profiles. A new profile does not acquire rights to old data or change the default permissions of existing integrations.

## Maintainer decisions

Document substantive decisions in [architecture](docs/ARCHITECTURE.md) or the governing domain page. Give every future release an accountable maintainer, supported digest list, compatibility window, withdrawal channel and migration note. Require independent review for authentication, guest isolation, network permissions, image provenance, evidence handling and cleanup. A contributor cannot independently certify their own change.

**Public scope.** Keep unpublished customer implementations, private configuration, real customer records, signing material, access credentials and detailed incident reports out of public examples. Use [private reporting](SECURITY.md) for sensitive concerns.

## Licensing plan

The intended distribution model is open source. The recommended baseline for new project-owned material is [MIT](https://opensource.org/license/mit) for straightforward reuse by independent hosts. A maintainer must confirm the license and rights to the material before accepting contributions for redistribution. This proposal itself grants no license. Track license, notices, source availability and redistribution requirements for the kernel, distribution, firmware, tools, containers and test fixtures separately. Preserve each component's applicable terms in the release inventory. Block publication of a disk or package whose rights or provenance have not been established.
