# Main System Components

| Component | Responsibilities |
|---|---|
| **Buyer** | Registration, authentication, workload submission, resource requirements, encrypted input, attestation verification, encrypted result retrieval |
| **Provider** | Registration, resource advertisement, pricing, job acceptance, enclave execution, attestation generation |
| **Marketplace** | Provider registry, job registry, matching, lease management, pricing, settlement |
| **Confidential Enclave** | Protected execution of workload code and sensitive data |
| **Attestation Service** | Verifies cryptographic evidence about the execution environment |
| **Key-Release Service** | Releases workload secrets only when policy checks succeed |

See also: [[Architecture]], [[Data Model]]