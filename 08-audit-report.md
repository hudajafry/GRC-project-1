# Security Audit Report: Lab Corp Data Server (Phase 1)

| | |
|---|---|
| Auditor | [Your name] |
| Date | November 2026 |
| Scope | Ubuntu VM, LUKS volume, departmental folders, users and groups |
| Frameworks | ISO/IEC 27001:2022, NIST CSF 2.0, CIS Controls v8 |
| Data | Synthetic only |

## 1. Executive summary
The lab environment stores confidential and restricted synthetic data on an encrypted volume with role-based folder access. Six findings were recorded. **Two were remediated during the audit (F-02, F-03). Four remain open**: plaintext credentials (F-01), key management (F-04), no monitoring (F-05) and no backups (F-06).

By NIST CSF function: **Protect** is partly effective (encryption and least-privilege access work and were tested). **Detect** and **Recover** are the main gaps. Phase 2 addresses them.

## 2. Scope and methodology
See `01-scope-and-assets.md`. Controls were assessed by testing access as each user, inspecting permissions, checking the encryption header and verifying the locked state. Evidence is indexed in `06-evidence/`.

## 3. Controls tested
| Control | ISO | NIST CSF | CIS v8 | Result |
|---|---|---|---|---|
| Least-privilege folder access | A.5.15, A.8.3 | PR.AA-05 | 3.3, 6.8 | Effective after F-03 fix |
| Encryption at rest | A.8.24 | PR.DS-01 | 3.11 | Effective after F-02 fix |
| Secure configuration (immutable mount) | A.8.9 | PR.PS-01 | 4.1 | Effective |
| Credential handling | A.5.17 | PR.AA-01 | 5.2 | Ineffective (F-01) |
| Key management | A.8.24 | PR.DS-01 | 3.11 | Partially effective (F-04) |
| Logging and monitoring | A.8.15, A.8.16 | DE.CM-01 | 8.2 | Not implemented (F-05) |
| Backup | A.8.13 | PR.DS-11 | 11.2 | Not implemented (F-06) |

## 4. Findings summary
| ID | Finding | Severity | Status |
|---|---|---|---|
| F-01 | Plaintext credentials | Critical | Open |
| F-02 | Plaintext data under mount point | High | Closed |
| F-03 | Files world-readable | Critical | Closed |
| F-04 | No recovery key or custodian | High | Open |
| F-05 | No logging or monitoring | High | Open |
| F-06 | No backups | High | Open |

Details: `07-findings-and-remediation.md`. Risk scoring: `03-risk-register.xlsx`.

## 5. Remediation verification
| Finding | Before | After |
|---|---|---|
| F-02 | Mount point held plain folders when locked | Empty when locked, immutable flag set |
| F-03 | Files 644, readable by any user | Files 660, other users denied |

## 6. Conclusion
Core protections work and were verified. Priority actions: remove plaintext credentials, deploy monitoring, implement encrypted backups, and formalise key management.

## 7. Limitations
Single-administrator lab, synthetic data, no network or application-layer testing in Phase 1.
