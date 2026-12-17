# Security model

Assume a task body, tool response or chat prompt can carry malicious instructions, an authorized client can issue malformed or excessive calls, an unauthorized caller can reach an exposed route, and credentials can leak from diagnostics or backups. Also account for privileged administration and concurrent changes from native Grocy clients. Keep AI access limited to the data and actions the owner explicitly approves.

| Control | Enforcement |
| --- | --- |
| Authentication and reachability | Restrict ingress and egress to approved routes and principals. Verify TLS hostname and certificate and pin the server-side destination to a configured HTTPS origin. Reject redirects and caller-specified URLs, headers, methods and proxy settings. Where applicable, validate the inbound HTTP Origin under the negotiated MCP transport. A session ID does not confer authorization. |
| Reader and writer isolation | Use distinct service identities and keys. Enforce authenticated per-operation authorization, field allowlists and size/rate limits at the bounded service. A reader can list and verify without writer authority. Keep the raw Grocy keys away from the AI client. |
| Grocy grants | Grocy enforces server-side permissions. A Grocy grant can authorize more than the bounded routes. Inspect the installed release and verify effective privileges on a dedicated instance before enrollment. Exact grant semantics depend on the target and require qualification. |
| Privileged administration | In a same-domain deployment, treat administrators and principals with effective access to execution, configuration or backups as trusted for the raw keys and journal. The wrapper does not isolate credentials from a privileged Home Assistant administrator. A restricted MCP tool set limits its callers while other grants may still enable broader access. |
| Data handling | Return only task fields needed for the approved use. Treat task text as untrusted. Keep credentials, session details, snapshots and journals out of chat, prompts, command arguments, telemetry and shared evidence. Review the selected AI client's retention and data handling before granting access. |

Current upstream references describe [Home Assistant MCP tool configuration](https://www.home-assistant.io/integrations/mcp_server/) and [MCP transport rules](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports). Verify behavior for the installed clients and releases. Keep the writer disabled if the required restriction cannot be verified.

## Deployment profiles

| Profile | Required before any raw Grocy key is enrolled | Acceptance and stop condition |
| --- | --- | --- |
| Restricted client | With test principals and a harmless stand-in, prove approved tool invocation and deny general dispatch, privileged configuration, raw credentials and direct Grocy access across interfaces reachable by that same principal. Verify key custody in the intended execution and backup boundary. | Approved calls must succeed using only the bounded surface. Broad dispatch discovery or access fails this gate even when the bounded script also works. Stop when required isolation is unverified. |
| Trusted administrative client, including same-domain execution | Inventory existing administrative, dispatch, credential and backup access. Demonstrate that the bounded operation validates its contract using a harmless stand-in. Obtain explicit owner acceptance of the broader privileges and, where applicable, shared administrative and backup domain. | Bounded fixture calls must work and invalid requests must fail at the wrapper. Existing dispatch access is recorded as privileged access. If the threat model requires isolation from this client or HA administrators, stop and select an isolated design. |

The stand-in uses synthetic data and carries no Grocy key. Repeat positive and negative checks with the approved deployment after enrollment. A discovery filter changes the advertised tool set. Effective privileges include every reachable interface and existing grant under the identity.

## Credential custody and deployment decision

Prefer a service with separate execution, administration and backup access where the threat model requires isolation. Store the Grocy writer key and journal there and give Home Assistant only a bounded invocation credential. Verify that Home Assistant's administrators, service identity and backup process cannot obtain the raw Grocy key or bypass the service policy under the chosen isolation model. Account for shared host administrators and orchestration access. A same-domain setup requires an explicit owner decision accepting residual risk after reviewing actual privileges, backup handling and recovery access.

Use a local secret store or access-controlled secret files. Home Assistant's YAML secret facility separates configuration values into another file. Apply independent storage protection and review what is included in backups. Limit access by service identity, restrict permissions, encrypt backups and audit restore recipients. Older backups can retain revoked keys and sensitive task history. Keep a protected recovery key and enforce retention. [Home Assistant secret storage](https://www.home-assistant.io/docs/configuration/secrets/)

## Disablement, revocation and rollback

Disable new writer calls at the service and remove client exposure. An in-flight operation may still complete. If compromise is suspected, revoke the writer's Grocy key and affected connector credentials at their issuers promptly. Confirm authorization failures through the intended routes and check that the separate reader still works if trusted. Preserve the journal securely and use independent readback to reconcile possible changes. A timed-out response cannot establish that a task stayed unchanged.

Remove the bounded writer configuration through a targeted rollback. Any reversal of committed task changes requires a fresh read and owner authorization. Restore broader backups only with separate approval. Fence mutations while comparing expected journal generation, journal and Grocy snapshots, and work performed after the recovery point. Hold writes on missing, corrupt or unresolved established state. Preserve evidence, reconcile with trusted access and require owner approval before reopening writes. [Journal states](ARCHITECTURE.md#journal-state-and-recovery)

See [responsible reporting](../SECURITY.md).
