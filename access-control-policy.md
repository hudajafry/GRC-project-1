# Access Control Policy (Lab Corp)

| | |
|---|---|
| Version | 1.0 |
| Owner | Lab owner |
| Review | Every 6 months, or after an incident |
| Maps to | ISO 27001 A.5.15, A.5.18, A.8.3 / NIST CSF PR.AA / CIS v8 3.3, 5.4, 6.8 |

## 1. Purpose
Ensure users can access only the data needed for their role.

## 2. Scope
All users, groups and data stores in the lab environment.

## 3. Rules
1. Access is granted by group membership, never to individual files.
2. Each department folder is owned by `root` and its department group, mode `2770`. Others have no access.
3. Public data is read-only to everyone (`755` / `644`).
4. Personal accounts only. No shared accounts.
5. Administrative (sudo) rights are granted only when justified, recorded and reviewed.
6. Access is removed on role change or departure (offboarding within one working day).
7. Group membership is reviewed every quarter by the data owner and the results recorded.
8. Credentials are never stored in plaintext files. Use a password manager or secrets vault.
9. Failed and denied access attempts are logged and reviewed (Phase 2).

## 4. Roles
| Role | Responsibility |
|---|---|
| Data owner | Approves access, performs reviews |
| System administrator | Implements and tests permissions |
| User | Follows policy, reports issues |

## 5. Exceptions
Recorded in writing with owner approval, risk acceptance and an expiry date.
