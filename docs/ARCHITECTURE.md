# Architecture and reference contract

Grocy is the authority for task state. The conversational client interprets intent and presents evidence. The bounded execution layer validates and authorizes each call, maps it onto fixed Grocy operations and limits returned data. Deploy the reader and writer with separate identities and credentials. Use the reader identity and a fresh Grocy read for verification, independently of the writer response and conversational cache.

The transport can be an MCP server in Home Assistant, a bounded MCP service consumed by a Home Assistant conversation agent, or a bounded endpoint reached directly by an approved client. Home Assistant documents both server and client roles. Verify the exact versions, exposed tools and effective permissions on the target surface. [Home Assistant MCP server](https://www.home-assistant.io/integrations/mcp_server/) · [Home Assistant MCP client](https://www.home-assistant.io/integrations/mcp/)

## Identity and schema

- Grocy's numeric row ID is instance-local. Assign a stable, unique portable ID for use across exports or migrations. Store it in a verified field or use an explicitly documented title convention for deployments that need one. The fixture uses a logical field and uppercase project-style IDs. Define permitted characters and case normalization once, retain punctuation, and match the entire normalized value. Reject ambiguous matches and mismatched numeric/portable pairs. A legacy record can remain readable by numeric ID without a portable ID. Require identity reconciliation before a portable-ID write.
- Discover active categories, native fields, optional Userfields and accepted values from the target. Keep a typed mapping between the contract and Grocy. Define the difference between an omitted key (leave unchanged) and explicit null (clear only an allowed nullable field). Validate actual dates, enum values, text lengths and permitted assignees. Keep assignments disabled until the owner approves a verified mapping.
- Native completion controls whether Grocy considers a task complete. An optional custom execution status such as “In progress” is descriptive and can diverge. Complete and reopen through the target's verified native actions. Treat a status change as a separate, explicit edit. Verify endpoint and field behavior against the installed API. [Grocy upstream OpenAPI definition](https://github.com/grocy/grocy/blob/master/grocy.openapi.json)

## Tool interface

The following operation names and fields describe a portable design. They are illustrative and need mapping to the chosen implementation.

| Operation | Request and behavior |
| --- | --- |
| Health and schema | Return contract version, sanitized identity confirmation, supported operations and the allowed field schema. |
| List and search | Accept bounded filters, text and pagination. Return a continuation indicator and only needed fields. Detect an inconsistent paged snapshot and start a fresh read. |
| Get and inspect | Select exactly one record by its portable ID or numeric ID. For mutations, inspect the resolved identity and return a fresh opaque record fingerprint. |
| Create | Require an operation ID, unique portable ID, title and approved category. Validate all optional fields before sending anything. Record the intended native and custom steps. |
| Update | Require operation ID, exact target, expected fingerprint and an allowlisted patch containing only intended changes. |
| Append progress | Use the same mutation envelope and one bounded dated entry. Preserve earlier description and progress text. |
| Complete and reopen | Use the same mutation envelope and the supported native completion action. Verify resulting native state and check unrelated fields. |
| Recover | Accept the original operation ID and report journal state after fresh verification. Starting recovery alone must never create a record or fire another mutation. |

Reject unknown fields, duplicate keys, unsupported combinations and requests exceeding configured size or time limits. Bound page sizes, total scan work and response size. Preserve the same schema and policy across clients. Errors should distinguish validation rejection, identity ambiguity, stale or conflicting state, and uncertain outcome. Include only the minimum information needed for correction.

## Conflict, replay and recovery

1. Under a lock shared by cooperating writers, bind the operation ID to the authenticated caller and canonical request. Check existing journal state first. A matching verified operation returns its recorded result. Reusing an ID with different arguments is rejected. Define a replay window and fail closed when an old ID cannot be resolved safely.
2. Read fresh state, resolve the target, and compare the expected fingerprint with the implemented canonical projection of stable task fields. For create, establish ID uniqueness with a complete applicable read. Reject stale, incomplete or ambiguous state. Pre-read fingerprints are **not atomic compare-and-swap**. A browser, automation or other client can still write between the check and mutation. Coordinate with those writers operationally.
3. Persist intent, including enough protected preimage and expected outcome data to reconcile a failure, before sending a write. Record each step of a multi-step change. After the mutation, read Grocy anew with the reader identity. Verify exact intended effects and preservation of other fields. Check unrelated records and counts where the qualified contract requires it. Persist the verified disposition before reporting success. The client should make its own independent reader call after a write.
4. A timeout, lost response, restart, failed readback or crash before durable verification can leave the outcome uncertain. Hold new mutations while affected state is unresolved. Recover by the original operation ID and compare the preimage, expected effects and fresh readback. An incomplete create can leave a native row without its custom fields. Verify one uniquely identified row and its unchanged expected partial state before considering an explicitly authorized resume of only the unfinished step under the same ID. If identity or state is ambiguous, hold for owner reconciliation. Never retry an uncertain write with a new operation ID.

See [qualification](QUALIFICATION.md) for recovery exercises and [security](SECURITY-MODEL.md) for journal and credential handling.
