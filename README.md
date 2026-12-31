# Agent OS

**A bootable guest operating system for agents that build, run and test software.**

This repository contains design documents only. There is no bootable release, install command, deployed service or verified platform support yet. The specifications define acceptance criteria for future work. They grant no permission to start it.

Agent OS is designed as a reusable open source dependency for applications, servers and agent runtimes. Its deliverables will be signed virtual disk images, a small versioned guest protocol, verified workload profiles and compatibility evidence. There is no account system, product storefront, human login, interactive desktop or in-guest approval flow.

[Build plan](ROADMAP.md) · [Contribution and licensing plan](CONTRIBUTING.md) · [Reporting concerns](SECURITY.md)

## Where it fits

A user or automation policy selects **Agent OS** as the operating system of a new VM in a consuming application. A host controller checks local capacity and policy, selects a compatible image by digest, creates the VM and grants an agent exclusive use. An authorized agent requests an isolated test inside that guest. It receives a compact verdict and can retrieve a particular failing assertion or artifact if needed. The controller fences the lease and destroys the disposable machine when the run ends.

An orchestrator can supply the chat, model routing, business permissions and run budget. A different application can supply those functions through its own adapter. Neither application ships inside the guest. Human administrators can inspect permitted evidence and stop the machine outside it. They cannot take over an Agent OS session.

## Read by responsibility

| If you need to… | Start here | Decision it records |
| --- | --- | --- |
| Plan dependencies and milestones | [Roadmap](ROADMAP.md) | Order of work, proof and release boundaries |
| Decide which project owns a change | [Architecture](docs/ARCHITECTURE.md) | Product boundaries, technology choices, deployment and configuration |
| Integrate another stack | [Portability](docs/PORTABILITY.md) | Host, orchestrator and runtime interfaces, hardware backends and certification |
| Add the guest to an OS picker | [Image and boot](docs/IMAGE.md) | Catalog metadata, hardware profiles, trust and replacement |
| Connect a machine controller | [Guest protocol](docs/PROTOCOL.md) | Handshake, operations, fencing, receipts and retries |
| Prepare software and devices | [Workloads](docs/WORKLOADS.md) | Packages, containers, storage, limits and hardware access |
| Choose an end-to-end test | [Testing](docs/TESTING.md) | Supported targets, isolation, fixtures and evidence |
| Reduce model context cost | [Context](docs/CONTEXT.md) | Compact results, selective retrieval and measurement |
| Evaluate isolation or trust | [Security](docs/SECURITY.md) | Identities, policy, threats and data handling |
| Recover or retire a guest | [Operations](docs/OPERATIONS.md) | Health, failure handling, rollback and destruction |
| Verify a proposed release | [Conformance](docs/CONFORMANCE.md) | Test cases and independent evidence requirements |
| Change these documents | [Contributor guide](AGENTS.md) | Scope, change discipline and verification |

## Detailed design and trial guides

Start with [image assembly and independent comparison](docs/IMAGE_BUILD.md) and [the controller contract](docs/CONTROLLER_CONTRACT.md). Use [environments and device limits](docs/ENVIRONMENTS.md) to choose a workload size. Follow the [offline duplicate submission](docs/OFFLINE_JOURNEY.md) from two requests to one expected notification, then [measure evidence quality and context cost](docs/OBSERVATION_TRIALS.md). The [qualification plan](docs/QUALIFICATION.md) ties all 12 packages to the 31 planned cases and identifies the claims a result can support.

## First target

One x86_64 Linux VM, one agent lease, one run, one offline project and a clean shutdown. The proof must include a successful test, a known failure, a lost reply, revoked access and evidence of disposal. A passing synthetic demonstration cannot establish that a real host, model service or hardware device works.

The stable operating system identifier is `agent-os`. The first proposed wire family is `agent-os/1`. Names in these documents describe planned contracts. No client should advertise the capability until a specific combination of image, controller and engine has passed the applicable [gates](docs/CONFORMANCE.md).
