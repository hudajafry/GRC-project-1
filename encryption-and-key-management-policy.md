# Encryption and Key Management Policy (Lab Corp)

| | |
|---|---|
| Version | 1.0 |
| Owner | Lab owner |
| Review | Annually |
| Maps to | ISO 27001 A.8.24 / NIST CSF PR.DS-01 / CIS v8 3.11 |

## 1. Purpose
Protect confidential and restricted data at rest and in transit.

## 2. Rules
1. Confidential and Restricted data is stored only on encrypted volumes (LUKS2, aes-xts-plain64, 512-bit key or stronger).
2. The data volume is locked (unmounted and closed) when not in use.
3. The mount point is immutable (`chattr +i`) so data cannot be written to the plain disk while the volume is locked.
4. After mounting, `findmnt` confirms the encrypted device is the source before any data is written.
5. Passphrases are at least 16 characters, unique, and stored in a password manager. Never written in files or chat.
6. At least two key custodians hold a recovery method. A LUKS header backup is stored offline and encrypted.
7. Keys and passphrases are rotated when a custodian leaves or compromise is suspected.
8. Data in transit uses TLS 1.2+ or SSH. No plaintext protocols.
9. Encrypted backups use separate keys from the live volume.

## 3. Verification
- `cryptsetup luksDump` shows cipher and key size.
- Locked-volume test: mount point is empty.
- `strings` on the raw image finds no readable data.

## 4. Known gaps (see findings)
Single passphrase, no recovery key, no key custodian (F-04).
