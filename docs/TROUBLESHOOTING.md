# Troubleshooting

## Containing a virtualized service

For Hyper-V, inventory guest adapters and switch types, host bindings and forwarding, guest firewall, applicable Hyper-V policy, and any router or proxy ingress. An external switch connects a guest to the physical network. An internal switch connects the host and guests, and a private switch connects guests on that host. Host NAT or forwarding can add an ingress or egress path to an internal segment. [Microsoft Hyper-V switch guidance](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-switch-for-hyper-v-virtual-machines)

1. Keep a trusted local console or other approved recovery path available. Record the current switch and firewall state privately and plan how to revert each change.
2. Keep the raw Grocy API on an isolated segment where practical. If a host terminates or forwards traffic, constrain its listener and host firewall to the required interface, source and destination. For traffic that reaches a guest directly, enforce containment in the guest or another control that actually sees the traffic. Verify availability and scope before relying on Hyper-V Firewall for a given host and workload. [Microsoft Hyper-V Firewall documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/hyper-v-firewall)
3. With owner authorization, use harmless connection checks to verify actual exposure. From an allowed client, confirm intended TLS identity and authenticated reader access. From an authorized test client on each disallowed path, check that the backend cannot be reached and that the bounded endpoint denies absent or wrong authorization where reachable. Include guest-to-guest, LAN, alternate proxy/NAT paths, IPv4 and IPv6 where routed, and the approved remote/mobile route. Check local recovery access and repeat after changes or restart. Keep only sanitized results.
4. On other hypervisors, containers or physical hosts, evaluate isolated virtual networks, guest firewalls, scoped proxy bindings and host forwarding as appropriate. Recheck the actual packet path. The guide has no test evidence for those environments.

## Reader and writer diagnosis

| Symptom | Action |
| --- | --- |
| TLS, ingress or login failure | Verify configured origin, DNS, certificate, authorized route and credential audience. A sign-in page or redirect typically calls for the supported ingress authentication or session renewal flow. Recheck connector tool discovery and authorization after signing in. Keep TLS and authentication in place. |
| MCP session expired | For the documented stateful Streamable HTTP transport, a terminated session can return 404 on a request carrying its session ID. Start a new protocol session through the client. If a write was in flight, use journal recovery for the original operation ID. [MCP session management](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) |
| Portable ID missing or ambiguous | Confirm the exact logical ID and stored value, including punctuation and case rules. Use authorized numeric lookup to inspect legacy or conflicting records. Require an owner-approved correction before a write to an ambiguous target. |
| Request rejected | Check effective identity, approval, schema, allowlist, size bounds and exact target. For stale fingerprints, fetch current state and reconfirm intent before any new operation. Proceed only if the previous request is known to have been rejected before mutation. |
| Timeout, missing acknowledgment or failed readback | Preserve the original request and operation ID. Reconnect and use recovery and a fresh independent read. Hold mutations if the outcome stays uncertain, a create is partial, or evidence is inconsistent. Never retry an uncertain write with a new operation ID. |
