# Security and Zero-Trust Model

The provider, provider OS, provider administrator, marketplace, and network are all treated as **untrusted** for workload confidentiality. The trusted computing base (TCB) consists primarily of:

- The confidential-computing mechanism (enclave / TEE)
- The attestation process
- Cryptographic primitives

## Threat Model

```
 Malicious provider ─┐                      ┌─ Compromised host OS
                      ▼                      ▼
                 ┌─────────────────────────────┐
                 │      CONFIDENTIAL ENCLAVE     │
                 │  Trusted computing base        │
                 │  Workload + protected data      │
                 └─────────────────────────────┘
                      ▲                      ▲
 Network attacker ────┘                      └── Invalid / replayed attestation
```

**Goal: sensitive workload data remains protected even when infrastructure is not trusted.**

## Threats Considered

- Provider attempting to read enclave memory
- Provider modifying the workload
- Provider executing the wrong image
- Network attacker intercepting traffic
- Attacker stealing secrets
- Provider supplying false resource information
- Attacker replaying invalid attestation evidence

The final report should distinguish, for each threat, whether it is:
- **Prevented** — the design makes the attack impossible
- **Mitigated** — the design reduces risk/impact but doesn't fully eliminate it
- **Outside the project's security guarantees** — explicitly out of scope

See also: [[Remote Attestation and Key Release]], [[Risks and Mitigations]]