# 07 - Findings and Remediation

Severity = Likelihood (1-5) x Impact (1-5). Critical 20-25, High 12-19, Medium 6-11, Low 1-5.
Full tracker: `04-control-mapping.xlsx` (sheet "Findings").

## F-01 Plaintext credentials in a file (Critical, score 20)
- **Observation:** `/it/passwords_notes.txt` contains admin credentials in clear text.
- **Risk:** Anyone with IT group access, or an attacker who gets it, obtains valid credentials.
- **Controls:** ISO A.5.17 | NIST PR.AA-01 | CIS 5.2
- **Recommendation:** Remove the file, move secrets to a password manager or vault, rotate the credentials.
- **Status:** Open

## F-02 Plaintext data under the mount point while volume locked (High, score 12)
- **Observation:** Folders and files existed on the unencrypted disk beneath `/srv/companydata`. Found after locking the volume and finding the mount point not empty. Cause: data written while the volume was not mounted (and at one point the volume had no filesystem, so the mount had failed).
- **Risk:** Data believed encrypted was stored in clear.
- **Controls:** ISO A.8.24, A.8.9 | NIST PR.DS-01, PR.PS-01 | CIS 3.11, 4.1
- **Remediation:** Deleted the plain copy (after confirming nothing was mounted), created the filesystem, applied `chattr +i` to the mount point, and added a `findmnt` check before writing.
- **Verification:** Locked volume leaves an empty mount point; `lsattr` shows the `i` flag.
- **Status:** Closed

## F-03 Files world-readable (Critical, score 20)
- **Observation:** Files in `hr`, `finance`, `it` were mode 644 because the `chmod 660` wildcard failed silently once folder permissions blocked the user's shell from expanding it.
- **Risk:** Any local user could read confidential data.
- **Controls:** ISO A.8.3 | NIST PR.AA-05 | CIS 3.3
- **Remediation:** Ran chmod inside a root shell (`sudo sh -c '...'`), files now 660. Re-ran allowed/denied tests.
- **Status:** Closed

## F-04 Single passphrase, no recovery key or custodian (High, score 12)
- **Observation:** One LUKS keyslot, one passphrase, no header backup, no second custodian.
- **Risk:** Lost passphrase means permanent data loss; one person holds all access.
- **Controls:** ISO A.8.24 | NIST PR.DS-01 | CIS 3.11
- **Recommendation:** Add a second keyslot (recovery key held offline), back up the LUKS header, document custodians.
- **Status:** Open

## F-05 No logging or monitoring (High, score 16)
- **Observation:** No audit logging or file integrity monitoring on the data volume.
- **Risk:** Unauthorized access or data theft would go undetected.
- **Controls:** ISO A.8.15, A.8.16 | NIST DE.CM-01, PR.PS-04 | CIS 8.2
- **Recommendation:** Enable auditd, install Wazuh with file integrity monitoring on `/srv/companydata` (Phase 2).
- **Status:** Open

## F-06 No backups (High, score 15)
- **Observation:** No backup of the data volume.
- **Risk:** Ransomware or corruption causes permanent loss.
- **Controls:** ISO A.8.13 | NIST PR.DS-11 | CIS 11.2
- **Recommendation:** Encrypted, tested, offline backups (Phase 2).
- **Status:** Open

## Lessons learned
- Always verify the mount (`findmnt`) before writing sensitive data.
- Check command output; a silent failure created a real exposure.
- Test the locked state, not just the unlocked state.
