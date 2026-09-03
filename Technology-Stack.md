# Suggested Technology Stack

| Area | Suggested technology |
|---|---|
| Backend | Java + Spring Boot (or Java sockets/gRPC) |
| Database | PostgreSQL |
| API | REST or gRPC |
| Containers | Docker |
| Frontend | React (simple dashboard) |
| Version control | Git / GitHub |
| Testing | JUnit + integration/system tests |
| Confidential computing | SGX or AMD SEV-SNP; begin with a mock/simulated TEE if hardware access is limited |
| Cryptography | Established, audited cryptographic libraries (do not roll your own primitives) |

See also: [[Data Model]], [[Development Phases]]