# Home Assistant transport and tool registration

## Select the backend route

1. Identify standalone Grocy versus a Home Assistant app. For standalone Grocy, choose an existing restricted HTTPS origin reachable by the actual service. For an app, keep its UI ingress for operator access. Use documented, release-supported backend networking for persistent service calls. Browser ingress relies on a managed session and is unsuitable as a persisted API credential. Verify the exact app's port and TLS options before selecting an internal route or an authenticated TLS proxy. [App ingress](https://contributors.home-assistant.io/apps/guides/ingress/) · [Example Grocy app configuration](https://github.com/hassio-addons/app-grocy/blob/main/grocy/config.yaml)
2. Identify the actual request origin. A shell command on Home Assistant OS runs in the Core container. An SSH or terminal app, a browser and a separate execution service each have their own execution context. Test name resolution, certificate trust and authenticated API access in the context that will run each reader or writer. Preserve the certificate hostname, including when an approved local DNS override routes it privately. Fix name resolution or the trust chain if verification fails. [Shell Command runtime](https://www.home-assistant.io/integrations/shell_command/)
3. Prefer existing contained routes. Before activating a new mapping or listener, review binding, firewall scope, forwarding, IPv6 and the rollback path. Check disallowed paths against the planned boundary before enabling, then test immediately with the scoped listener present and before key enrollment or tool exposure. From an approved origin check verified TLS, then require an authenticated read after the profile and enrollment gate. From unauthorized origins require the raw backend to be unreachable and the reachable bounded endpoint to deny unauthorized requests. If any route violates the profile, stop, disable the mapping and retain UI ingress and trusted local recovery access.

**Fictional walkthrough.** An operator can open the app UI and the terminal app can read Grocy. The reader will run in Core. Preserve UI ingress, determine a supported contained route and verify a read from Core using the certificate name and the dedicated reader identity. Test an authorized LAN test host outside the allowlist and any relevant alternate interface or proxy. A successful TLS handshake from a disallowed path to the raw backend is a containment failure even if the request lacks a key. Roll back the new listener or rule and recheck UI ingress and local recovery access.

## Worked registration and call

This documentation-only walkthrough targets the Home Assistant Core 2026.12 documentation and MCP tool contract dated 2025-11-25. The names and responses are illustrative. No adapter executable or configuration bundle is supplied. Check the installed release, endpoint configuration and effective privileges before following it. [MCP Server](https://www.home-assistant.io/integrations/mcp_server/) · [Scripts](https://www.home-assistant.io/integrations/script/) · [Shell Command](https://www.home-assistant.io/integrations/shell_command/) · [MCP tool contract](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)

1. Register fixed Shell Command actions for the locally implemented reader and writer entry points. Wrap each in a dedicated HA script with one required request field and an explicit response. Register the permitted scripts through the Device control tool set's exposed entities, then discover them with `tools/list` using the intended client identity and URL. Match the discovered names and input schemas to the scripts. A discovered name proves advertisement. Make a real read call to qualify dispatch and the returned response. Evaluate all other reachable HA interfaces under the [selected client profile](SECURITY-MODEL.md#deployment-profiles). If the HA transport cannot preserve structured inputs or return application results reliably, use a supported bounded bridge with an explicit MCP schema.
2. Keep the executable and action selection fixed. Pass only one bounded Base64url-encoded UTF-8 JSON envelope as data. Validate its length and alphabet before passing it to the fixed executable, use literal argument handling, and decode and validate again there. Reject invalid encodings, duplicate keys, extra fields, unexpected types, unsupported operations and oversized inputs before IO. Keep credentials and raw diagnostics away from tool arguments and responses. Capture the HA action response via `response_variable`, parse the bounded JSON from stdout and return a sanitized mapping via the script's response. Reload the changed actions and scripts through supported HA controls, verify discovery and calls again, and test rollback with the writer disabled by removing exposure and restoring prior configuration.
3. Call the reader with a request such as `{"op":"get","target":{"id":17,"portable_id":"DEMO-ORBIT.01"}}`. This illustrative mapping assigns instance-local ID 17 to that fixture. Require both identifiers to resolve to the same record. Call the writer's nonmutating `inspect` with that pair to obtain the writer-issued expected fingerprint. Retain the independent reader result for later comparison. Check both components' versions in authenticated health results, or verify an approved deployed manifest tied to the actual runtime artifact when health omits build identity. Record unavailable evidence as unverified.
4. After approval, send the decoded equivalent below through the same request envelope. The fingerprint and operation ID are fictional. In an actual run use the exact fresh value issued by writer inspect and persist the fresh operation ID and original request before dispatch.

```json
{
  "op": "append_progress",
  "target": {"id": 17, "portable_id": "DEMO-ORBIT.01"},
  "expected_fingerprint": "fixture-fingerprint",
  "operation_id": "fixture-progress-01",
  "entry": "2030-04-06 Drew a third planting bed."
}
```

5. Examine the transport success, MCP result and action status before accepting the application output. A possible normalized tool result after decoding is shown below. MCP may deliver content as a text block or structured content depending on the bridge. HTTP success and tool discovery alone are insufficient. Treat a nonzero exit, missing or invalid output, or timeout after possible dispatch as uncertain unless the implementation proves rejection before dispatch. Set bounded IO deadlines within the shortest relevant client, adapter and HA limit. HA Shell Command stops a process at 60 seconds. Start a new protocol session if required, then recover with the original operation ID.

```json
{
  "transport": "ok",
  "action": {"returncode": 0},
  "application": {"status": "verified", "operation_id": "fixture-progress-01"}
}
```

Use a separate reader call on the exact pair to confirm the entry appears once, prior progress remains intact, and completion state is unchanged. An application rejection with proven no dispatch leaves the fixture unchanged. A transport failure or uncertain journal state requires the [recovery procedure](ARCHITECTURE.md#journal-state-and-recovery).

Illustrative registration mapping for the steps above:

| Exposed script entity | Fixed action | Adapter entry point | Permitted operations in the fixture |
| --- | --- | --- | --- |
| `script.fictional_task_read` | `shell_command.fictional_task_read` | Reader executable, fixed at deployment | `get` |
| `script.fictional_task_write` | `shell_command.fictional_task_write` | Writer executable, fixed at deployment | `inspect`, `append_progress`, read-only `recover` |

Both scripts take a single `request_b64` string. Copy the actual discovered MCP tool name for each script. In the test instance, send an invalid encoded request and a mismatched ID pair and verify rejection with no change. Record which results were observed through HA, which came from adapter-local testing, and any unsupported response feature on the client.
