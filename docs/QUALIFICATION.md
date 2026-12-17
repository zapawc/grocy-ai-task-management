# Qualification

Use a dedicated test instance for fault injection, rollback drills and recovery. The [fictional records](../examples/tasks.json) may be entered manually through a qualified interface or mapped into a local fixture. Use an owner-approved legitimate change if a later production acceptance requires a mutation.

| Stage | Check and passing result |
| --- | --- |
| Inventory and acceptance scope | Record versions, agreed platform and client surfaces, supported fields/actions and owner approval. Effective authority matches the documented boundaries. |
| Reader baseline | Confirm identity, approved tool discovery, live schema, pagination and bounded search. Match exact portable and numeric lookups. A synthetic duplicate is ambiguous and a legacy row without a portable ID remains readable by numeric ID. Invalid, oversized and unauthorized requests are rejected. |
| Profile gate before enrollment | With a harmless stand-in, verify a restricted fictional client can invoke the intended tool and fails general dispatch, privileged configuration, raw credential access and direct Grocy access across reachable interfaces. A restricted client that discovers broad dispatch fails. In a trusted administrative fixture, record existing dispatch and privileges, require bounded success and malformed-request rejection, and require explicit owner acceptance. Reject the trusted profile where the threat model requires isolation. |
| Before writer | Verify separate identities, effective grants, fixed TLS origin, expected exposure from allowed and disallowed paths, writer disabled state, encrypted backup scope and recovery access. Repeat the selected profile gate before writer key enrollment. Confirm the owner approves route and custody. |
| Create and update | Create one fictional task with a new portable ID through the verified Grocy create route. Independently confirm exactly one row and expected native/custom fields. Apply an allowlisted native field change and check that omitted fields are preserved. Exercise optional custom fields where mapped. |
| Append progress | Use a fresh fingerprint and one operation ID. Independently confirm one dated entry, preserved prior text and unchanged native completion and unrelated fields. |
| Complete and reopen | Use the verified native actions with fresh fingerprints and distinct operation IDs. Read back native completion and reopening separately. Confirm custom status follows its own explicit policy and unrelated fields stay intact. |
| Conflict and replay | Change the record through a separate authorized test client after inspect. A stale fingerprint rejects the later attempt. Qualify the residual race in an isolated test. Replay the identical verified operation and confirm no duplicate effect. Reject a different payload with the same ID. |
| Lost response and restart | Inject a failure before the intent commit and assert zero dispatches. Crash after durable intent immediately before and after possible dispatch, then drop the acknowledgment after a fixture write. The restarted writer holds on uncertainty, reads independently on recovery and performs no automatic repeat. Exercise unavailable readback and interruption before terminal persistence. |
| Journal identity and lifecycle | Delete or corrupt an established journal in the fixture and assert the writer stays disabled. Try the same ID from a different authenticated principal and with a changed request. Require denial without disclosing another caller's result. Exercise replay just before retention expiry and after cleanup, and restore a stale journal or mismatched Grocy snapshot. Reject expired replay and keep writes fenced pending owner reconciliation. [Journal states](ARCHITECTURE.md#journal-state-and-recovery) |
| Incomplete create recovery | Interrupt after the native row is created but before custom fields are saved. Verify that recovery identifies at most one exact partial row, holds when identity or state is ambiguous, and never creates a second row. If the contract supports a resume, confirm the identical request and original ID finish only the pending step after independent verification. If resume is unavailable, verify that the operator hold and manual reconciliation procedure work. Record this as a required test case. |
| Mobile and rollback | On the intended mobile and desktop paths, verify login, reconnection, discovery and scoped calls. Rehearse disablement, revocation and targeted rollback, and ensure the trusted reader and local recovery access survive. Close with owner acceptance and pending cases. |

For each supported write, compare before and after via the independent reader. Include target identity agreement, expected changed fields, preserved fields, and collection counts or unrelated-record checks where the contract requires them. Keep reusable evidence free of source record values.

## Evidence template

- Scenario and acceptance criterion
- Classification (original deployment observation, offline test, target test instance, or portability untested)
- Component versions and test surface
- Synthetic input description, expected effect and independent readback method
- Observed result (pass, fail, pending or skipped) and remaining risk
- Owner decision and rollback or recovery outcome, if applicable

Keep raw operational evidence in the owner's protected records. See the [known limitations](KNOWN-LIMITATIONS.md) before deciding which claims your evidence supports.
