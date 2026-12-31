# Security policy

Agent OS is in the design phase. There are no supported releases or verified images. A published proposal is not evidence that the proposed safeguards exist.

## Reporting a concern

Please keep sensitive findings private. Use this repository's private security reporting option if available. If there is no verified reporting channel, ask the maintainer for one without including sensitive content. Do not post secrets, customer records, machine images, private logs or a working attack in public issues.

Identify the relevant document or release digest, affected capability, assumed privileges, observed result and expected restriction. Provide the smallest safe synthetic description. Distinguish a problem in the guest from one in a controller, runtime, workload dependency or evidence store. Coordinate handling privately with the relevant maintainers before disclosure.

## Release requirements

Before offering any supported image, publish the verified reporting channel, response owners, supported digests and maintenance window. Document how consumers receive withdrawal notices, how a controller prevents new boots, how existing jobs are contained, and which evidence demonstrates a safe replacement. Preserve reproducible non-sensitive regression cases. Do not restore withdrawn permissions or compromised signing material during rollback.

See [security design](docs/SECURITY.md), [incident handling and recovery](docs/OPERATIONS.md), [image verification](docs/IMAGE.md) and [qualification criteria](docs/CONFORMANCE.md).
