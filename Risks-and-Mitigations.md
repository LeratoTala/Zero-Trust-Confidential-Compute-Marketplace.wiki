# Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Scope becomes too large | Prioritize the MVP |
| No access to TEE hardware | Implement a mock attestation layer first |
| Attestation complexity | Start with one platform and one attestation flow |
| Cryptographic implementation errors | Use established libraries; do not implement primitives yourself |
| Distributed-system bugs | Use integration tests and deterministic environments |
| Marketplace economics distract from security | Use internal credits instead of real payments for the MVP |

See also: [[Security and Threat Model]], [[Overview and Problem Statement]]