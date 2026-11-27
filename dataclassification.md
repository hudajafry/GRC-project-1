Data Classification:

# Classification scheme

Public - No harm if disclosed and no restrictions.
Internal - Business use only and authenticated access.
Confidential - Harm if disclosed with role-based access sand encryption at rest.
Restricted - Severe harm if disclosed with named groups only, encryption, monitoring, no plaintext secrets.

# Data inventory
Data               | Location                                  | Classification | Owner   | Access group | Fields of concern 

Employee records   | `/srv/companydata/hr/employees.csv`       | Confidential   | HR      | hr           | name, email, national ID, salary 
Customer card data | `/srv/companydata/finance/customers.csv`  | Restricted     | Finance | finance      | name, card number, expiry, address 
Credential notes   | `/srv/companydata/it/passwords_notes.txt` | Restricted     | IT      | IT           | VPN admin credentials (plaintext) 
Welcome note       | `/srv/companydata/public/readme.txt`      | Public         | Everyone| all          | none         

# Frameworks
ISO 27001: A.5.12, A.5.13
NIST CSF: ID.AM-07, PR.DS 
CIS v8: 3.1, 3.2, 3.7
