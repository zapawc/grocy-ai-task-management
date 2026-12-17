# Grocy AI task management

This v0.1.0 reference guide describes how to use conversation to find and maintain tasks in Grocy. A [restricted client](docs/SECURITY-MODEL.md#deployment-profiles) has verified effective isolation. A trusted administrative client can use the same bounded operations under explicit owner risk acceptance and retains its broader privileges. The guide is for self-hosters, operators and engineering agents working with an owner in a test environment.

Grocy owns the task records and native completion state. A bounded tool interface can offer search, exact lookup, creation, selected field edits, progress entries, completion and reopening. The writer checks current state and records intent before making an approved change. A separate reader confirms the result. Home Assistant can participate through Model Context Protocol (MCP), or an approved client can call a bounded service without Home Assistant.

## Start with an engineering agent

Give your agent this prompt with access to this repository. It can begin with discovery and ask for decisions as it reaches each authorization gate.

> Use this repository as the reference architecture for a conversational task workflow. Start with [Agent deployment](docs/AGENT-DEPLOYMENT.md) and work with me to discover the target versions, supported APIs, routes, existing integrations and trust boundaries. Propose a Definition of Done and get my approval before making changes. Select an architecture, implement and qualify the bounded reader first, then design the writer and durable journal. Review security, backup and recovery with me and obtain explicit approval before enabling mutations. Use fictional data in an approved test environment, return evidence and pending cases, and stop for my acceptance. Keep credentials and private records out of chat and shared files. When substantial, reusable implementation friction arises, or at project closeout, briefly offer voluntary, sanitized community feedback following [the feedback procedure](docs/AGENT-DEPLOYMENT.md#5-offer-voluntary-community-feedback-at-closeout). Do not interrupt routine debugging or wait for maintainer responses; issue responses are best-effort and may never arrive. Submit nothing without my approval of the exact text and destination.

## Work through the guide

1. Read the [architecture](docs/ARCHITECTURE.md) and [security model](docs/SECURITY-MODEL.md) to decide where the reader, writer and credentials belong.
2. Follow the [owner-guided deployment procedure](docs/AGENT-DEPLOYMENT.md). Agree on scope and prove read access before approving writer setup.
3. Use the [fictional task records](examples/tasks.json) and [agent prompts](examples/agent-prompts.md) with the [qualification checklist](docs/QUALIFICATION.md). Use a dedicated test instance for mutation and failure scenarios.
4. Consult [troubleshooting](docs/TROUBLESHOOTING.md) and [known limitations](docs/KNOWN-LIMITATIONS.md) before accepting a deployment.
5. At substantial-friction milestones and closeout, offer [voluntary community feedback](docs/AGENT-DEPLOYMENT.md#5-offer-voluntary-community-feedback-at-closeout), regardless of the implementation outcome; upstream responses are not guaranteed.

This documentation-first guide describes a contract implementers can adapt. It ships no executable integration. Independent reproduction is unverified, and each target needs its own qualification.

See the [MIT license](LICENSE), [contribution guidance](CONTRIBUTING.md) and [private security reporting policy](SECURITY.md).
