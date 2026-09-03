# Compute Lease Lifecycle

End-to-end flow of a single lease, from provider registration through settlement:

1. Provider registers
2. Provider proves enclave capability
3. Provider advertises CPU / RAM / price
4. Buyer submits workload + requirements
5. Marketplace matches provider
6. Lease is created
7. Enclave starts + produces attestation
8. Buyer verifies attestation
9. Secret is released
10. Workload executes
11. Encrypted output returned
12. Usage recorded + settlement

See also: [[Architecture]], [[Remote Attestation and Key Release]]