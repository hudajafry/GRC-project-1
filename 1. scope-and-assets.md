# Scope and Assets

# Objective
Assess and demonstrate controls that protect confidential company data on a Linux server, using ISO 27001:2022, NIST CSF 2.0 and CIS Controls as reference frameworks. This lab does not contain any real-world data and does not experiment using cloud services or any third-party tools/services.

## In scope
| Asset                                   | Description 
|
| Ubuntu VM (VirtualBox)                  | Host for the data volume 
| LUKS2 volume `/opt/companydata.img`     | Encrypted container, mounted at `/srv/companydata` 
| Folders `hr`, `finance`, `it`, `public` | Departmental data stores holding synthetic records 
| Users and groups                        | amina (hr), nilofer (finance), athar (IT); groups `hr`, `finance`, `IT` 
| Kali Linux VM                           | Assessment machine (Phase 2: vulnerability scanning) 


# Assumptions and constraints
- All data is fake. Credentials in the lab are fake.
- Host-only or internal lab network; no exposure to the internet.
- Single administrator. 

# Methodology
1. Define scope and classify data.
2. Implement controls (encryption, group-based permissions, immutable mount point).
3. Test controls (allowed and denied access, locked-volume check) and record evidence.
4. Record findings, rate risk (likelihood x impact), remediate, re-test.
5. Map controls and findings to ISO 27001, NIST CSF and CIS.

# Roles
Auditor                 | Lab owner 
Data owners             | HR (amina), Finance (nilofer), IT (athar) 



Auditor                 | Lab owner 
Data owners             | HR (amina), Finance (nilofer), IT (athar) 
