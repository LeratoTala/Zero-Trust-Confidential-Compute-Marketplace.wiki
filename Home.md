Welcome to the Zero-Trust-Confidential-Compute-Marketplace wiki!

**Working title:** A Zero-Trust Marketplace for Cross-Organization Compute Using Confidential Enclaves

## What is this project?

A marketplace where organizations can lease idle computing capacity to other organizations while confidential-computing enclaves, remote attestation, and cryptographic key release protect workload confidentiality and integrity from the infrastructure provider itself.

## Research / Engineering Question

> Can compute capacity become a trust-minimized commodity when workload confidentiality and execution integrity are verified cryptographically rather than assumed institutionally?

## Wiki Contents

- [[Overview and Problem Statement]]
- [[Architecture]]
- [[System Components]]
- [[Security and Threat Model]]
- [[Remote Attestation and Key Release]]
- [[Data Model]]
- [[Technology Stack]]
- [[Compute Lease Lifecycle]]
- [[Development Phases]]
- [[Testing Strategy]]
- [[Performance Evaluation]]
- [[Risks and Mitigations]]
- [[Success Criteria]]
- [[Final Demonstration]]

## MVP in one line

A provider can execute a buyer's workload inside a confidential enclave **without ever seeing the buyer's plaintext sensitive data.**