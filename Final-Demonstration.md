# Final Demonstration

A strong demonstration uses two fictional competing organizations:

- **Company A** provides idle compute.
- **Company B** submits a sensitive workload and encrypted data.

## Demo Flow

1. The marketplace matches the job to Company A.
2. The workload starts in a confidential environment.
3. Attestation is shown as **VERIFIED**.
4. The secret is released only after verification.
5. Encrypted output is returned to Company B.
6. The demonstration then shows that **the provider (Company A) does not have access to the plaintext input.**

## Final Project Statement

> Design and implement a zero-trust compute marketplace in which organizations can lease idle computing resources to other organizations while confidential-computing enclaves, remote attestation, and cryptographic key release protect workload confidentiality and integrity from the infrastructure provider.

See also: [[Success Criteria]], [[Overview and Problem Statement]]