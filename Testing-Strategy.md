# Testing Strategy

```
Unit Tests → Component Tests → Integration Tests → Client/Server Tests → System Tests → Demonstration / Acceptance Tests
```

Security tests should specifically include attempts to:
- Access protected input directly
- Modify workload measurements
- Submit invalid attestation evidence
- Obtain secrets without successful verification

See also: [[Security and Threat Model]], [[Success Criteria]]