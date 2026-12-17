# Fictional agent prompts

Use these prompts with the [fictional records](tasks.json) and an owner-approved test environment. The fixture shows logical records that need local field and category mapping.

To trace a fictional reader and progress request through discovery, registration and readback, use the [Home Assistant worked call](../docs/HOME-ASSISTANT.md#worked-registration-and-call).

**Discovery**

> Work with the owner to identify Grocy and Home Assistant versions, supported tools, host type, approved routes and authentication methods. Review only authorized inventory. Present the deployment options and proposed acceptance criteria. Pause before changes or credential enrollment.

**Read-only qualification**

> Confirm the reader identity and fetch its allowed schema. Find the fictional task DEMO-ORBIT.01 by exact portable ID and verify its native completion and custom status separately. If the ID is missing or ambiguous, report that. Use only reader tools.

**One authorized update**

> On the dedicated test instance, inspect DEMO-ORBIT.01 and verify its exact identity. Show the owner one proposed progress entry for the imaginary moon garden. After the owner approves it, submit once with a fresh fingerprint and one newly generated operation ID. Use a separate reader call to verify that the entry appears exactly once and that prior text and native completion are preserved.

**Uncertain outcome**

> The response to the approved fictional progress update timed out. Recover using the original operation ID. Check a fresh independent readback and report the journal disposition. If the evidence is ambiguous, hold new mutations and ask the owner to reconcile the record. Never retry the uncertain write with a new operation ID.
