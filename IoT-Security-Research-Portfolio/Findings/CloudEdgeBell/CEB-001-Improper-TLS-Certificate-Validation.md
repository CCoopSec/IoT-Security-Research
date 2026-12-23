# CEB-001 — Improper TLS Certificate Validation

| Field | Details |
|---|---|
| Research ID | CEB-001 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product page | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Candidate weakness | [CWE-295](https://cwe.mitre.org/data/definitions/295.html) |


## Summary
The CloudEdge Bell 24T fails to properly validate SSL/TLS certificates when communicating with its backend cloud infrastructure. This allows an attacker to intercept, decrypt, and manipulate 'secure' HTTPS application-layer communications to port 443 via a Man-in-the-Middle (MitM) attack.

