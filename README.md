# Evidence Index

## Naming rule
`<ISO control>_<short-description>.<png|txt>` e.g. `A.8.3_amina-denied-finance.png`

| Evidence file (create these) | Proves | Control (ISO / NIST / CIS) | Finding |
|---|---|---|---|
| A.8.3_amina-reads-hr.png | HR user can read HR data | A.8.3 / PR.AA-05 / 3.3 | - |
| A.8.3_amina-denied-finance.png | Cross-department access denied | A.8.3 / PR.AA-05 / 3.3 | - |
| A.8.3_nilofer-denied-hr.png | Cross-department access denied | A.8.3 / PR.AA-05 / 3.3 | - |
| A.8.3_athar-reads-it.png | IT user can read IT folder | A.8.3 / PR.AA-05 / 6.8 | - |
| A.8.3_files-644-before.png | Files were world-readable | A.8.3 / PR.AA-05 / 3.3 | F-03 |
| A.8.3_files-660-after.png | Fixed to 660 | A.8.3 / PR.AA-05 / 3.3 | F-03 |
| A.8.24_luksDump.txt | Cipher, key size | A.8.24 / PR.DS-01 / 3.11 | - |
| A.8.24_mountpoint-empty-locked.png | Data only inside encrypted image | A.8.24 / PR.DS-01 / 3.11 | - |
| A.8.24_plain-copy-found.png | Plaintext data under mount point | A.8.24 / PR.DS-01 / 3.11 | F-02 |
| A.8.9_lsattr-immutable.png | Immutable mount point | A.8.9 / PR.PS-01 / 4.1 | F-02 |
| A.5.17_passwords-notes-plaintext.png | Plaintext credentials | A.5.17 / PR.AA-01 / 5.2 | F-01 |

Redact passphrases and real IPs before publishing. Note the date and command for each screenshot.
