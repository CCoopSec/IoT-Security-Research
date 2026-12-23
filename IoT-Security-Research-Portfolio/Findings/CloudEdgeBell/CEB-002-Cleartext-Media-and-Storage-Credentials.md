# CEB-002 — Cleartext Transmission of Event Media and Storage Credentials

| Field | Details |
|---|---|
| Research ID | CEB-002 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Candidate weakness | [CWE-319](https://cwe.mitre.org/data/definitions/319.html) |

## Summary
Event-associated traffic from the Bell 24T uses unencrypted HTTP to transfer image data and temporary authentication material associated with cloud object storage service (OSS) bucket. The original record identifies an x-oss-security-token header and Base64-encoded callback metadata. Base64 provides no confidentiality.


## Mitigation
Require authenticated TLS for uploads and callbacks; minimize credential lifetime and permissions; scope authorization to the necessary object and operation. Rotate exposed credentials as appropriate and audit storage actions. Validate the authenticity of media independently where required.

