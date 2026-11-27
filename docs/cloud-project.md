# Cloud project and lead handoff

| Field | Value |
| --- | --- |
| Working product name | PAIGE Secure |
| Mission Control project identifier | `paige-secure` |
| GitHub-to-Cloud binding | Pending existing Cloud lead coordination and separate authority |

Mission Control project registration is verified. Application and environment registration, repository binding, runtime access, deployment and recovery require their own authorized work and corresponding evidence. Preserve provider-independent stable identifiers, isolated app credentials and data, and independently restorable release manifests.

## Startup handoff

Assign a dedicated security product lead when the Owner selects an outcome. Reconcile Vault and Trust ownership, define client and device boundaries, and establish a threat model covering recovery, revocation and credential handling before selecting an implementation. Qualify effects with test-only credentials and verify that neither logs nor receipts expose plaintext.

This foundation follows the PAIGE engineering standards in [AGENTS.md](../AGENTS.md). Application code and delivery automation enter through separately authorized work.
