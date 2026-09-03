# Overview and Problem Statement

## Project Overview

Organizations often have underutilized compute capacity, but are reluctant to lease it to other organizations because the infrastructure owner traditionally has privileged access to the host OS, hypervisor, memory, and workloads. This project investigates whether confidential computing can reduce that trust requirement.

## Problem Statement

Traditional compute leasing requires significant institutional trust. A customer may need to trust the infrastructure provider, its administrators, the operating system, the hypervisor, and the physical host. This is especially problematic when competitors share infrastructure.

The proposed system uses **cryptographic evidence** — not institutional trust — to verify that sensitive workloads are running in an approved confidential-computing environment.

## Project Objectives

- Design a marketplace for compute leasing between organizations.
- Allow providers to advertise available compute capacity.
- Allow buyers to submit workloads and resource requirements.
- Execute sensitive workloads inside a confidential-computing environment.
- Implement remote-attestation verification.
- Release workload secrets only after successful verification.
- Protect workload inputs and outputs using encryption.
- Track leases, resource usage, pricing, and settlement.
- Evaluate security, performance, and marketplace behavior.

## MVP Definition

The project should **not** attempt to build a complete commercial cloud marketplace. The MVP proves the fundamental trust model end to end:

```
Buyer → Marketplace → Provider → Confidential Enclave → Attestation
     → Buyer Verification → Key Release → Workload Execution → Encrypted Output
```

The most important demonstration: a provider can execute the buyer's workload **without ever receiving the buyer's plaintext sensitive data.**

See also: [[Architecture]], [[Development Phases]]