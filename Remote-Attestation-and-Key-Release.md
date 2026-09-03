# Remote Attestation and Cryptographic Key Release

Remote attestation is the technical centerpiece of this project. Instead of trusting a provider's claim that a workload is protected, the buyer receives evidence that can be cryptographically verified.

Evidence can include (depending on platform):
- Platform identity
- Enclave identity
- Workload measurement
- Cryptographic signature

## Flow

```
1. Buyer        2. Provider          3. Enclave            4. Verification        5. Key Release          6. Execution
───────         ───────────          ──────────             ─────────────           ────────────           ──────────
Encrypt         Start workload in    Produce attestation    Check evidence          Release secret only    Enclave decrypts
workload data   confidential enclave evidence / measurement against approved        if verification         data, processes
Prepare                                                     policy                  succeeds                it, returns
workload policy                                                                                              encrypted output

              INVALID ATTESTATION → REJECT / DO NOT RELEASE SECRET
```

## Cryptographic Key Release

The buyer encrypts sensitive workload data **before** sending it through the marketplace. The provider can transport ciphertext but should never possess the decryption key. Only after successful attestation does the system release the necessary secret to the verified enclave.

See also: [[Security and Threat Model]], [[Compute Lease Lifecycle]]