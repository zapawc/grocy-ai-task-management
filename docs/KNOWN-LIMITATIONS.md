# Known limitations

- A multi-step create can leave one Grocy task with its custom metadata missing. Independent readback can establish that the row exists without resolving whether the operation finished. Keep the original operation ID and durably journal each step. Hold new mutations when recovery remains uncertain, and require owner-led reconciliation. Successful automatic resume is unverified. Exercise this scenario on a dedicated test instance.
- The repository contains documentation and fictional data. Independent reproduction, host and platform portability, connector entitlements, client feature availability and behavior across versions remain unverified.
- Treat off-LAN mobile access, post-activation restart, live credential revocation, native reopening and writer version identification through health as open qualification cases. Record mobile initiation and verify the network route separately.
- Portable IDs, task categories and optional Userfields require local mapping. Legacy records may lack stable identifiers. Grocy grants can exceed bounded operations, and client tool visibility does not remove privileges held through other paths.
- A fingerprint is an observation of current state. The writer lock cannot serialize other Grocy clients. Network failures, concurrent writes, partial create and lost responses can require manual reconciliation. Journal retention and backup restores can affect replay safety.

See [qualification](QUALIFICATION.md) for the evidence required to accept another deployment.
