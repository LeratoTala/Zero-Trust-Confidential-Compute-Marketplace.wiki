# High-Level System Architecture

The marketplace coordinates leasing, while the confidential enclave provides the security boundary. The provider can supply compute without being trusted with the buyer's sensitive workload data.

```
 BUYER                MARKETPLACE              PROVIDER
 ─────                ───────────              ────────
 Submit workload  →   Provider registry   →    Advertise capacity
 Encrypt sensitive    Job matching              Accept lease
 data                 Lease management          Run workload
 Verify attestation   Pricing & settlement
     ▲                                              │
     │                                              ▼
 ATTESTATION      ←   CONFIDENTIAL ENCLAVE
 ─────────────        ────────────────────
 Verify platform       Protected application code + sensitive data
 Verify enclave        Provider host cannot directly read enclave memory
 Verify workload        Workload executes inside the trusted environment
 measurement
```

**Trust is established through cryptographic evidence, not the provider's identity.**

## Flow Summary

1. Buyer submits a workload and encrypts sensitive data before it ever leaves their environment.
2. Marketplace matches the workload to a provider based on advertised capacity.
3. Provider starts the workload inside a confidential enclave.
4. The enclave produces attestation evidence.
5. The buyer (or an attestation service on their behalf) verifies that evidence.
6. Only on successful verification is the decryption secret released to the enclave.
7. The workload executes and returns encrypted output.

See also: [[System Components]], [[Remote Attestation and Key Release]]