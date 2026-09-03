# Data Model

| Entity | Fields |
|---|---|
| **Organization** | id, name, public key, role |
| **Provider** | id, organization_id, CPU, memory, enclave type, price, status |
| **Workload** | id, buyer_id, image hash, requirements, encrypted input, status |
| **Lease** | id, workload_id, provider_id, start time, end time, price |
| **Attestation** | id, lease_id, measurement, quote, verification status |
| **Transaction** | id, lease_id, amount, status |

## Relationships (suggested)

- An **Organization** can act as a buyer, a provider, or both (`role`).
- A **Provider** belongs to an Organization and advertises capacity.
- A **Workload** is submitted by a buyer Organization.
- A **Lease** links a Workload to a Provider.
- An **Attestation** is generated per Lease at enclave startup.
- A **Transaction** records settlement for a completed Lease.

See also: [[System Components]], [[Technology Stack]]