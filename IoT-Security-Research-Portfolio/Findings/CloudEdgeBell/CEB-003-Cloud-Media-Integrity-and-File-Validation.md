# CEB-003 — Cloud Media Integrity and File Validation Weaknesses

| Field | Details |
|---|---|
| Research ID | CEB-003 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Weaknesses | [CWE-345](https://cwe.mitre.org/data/definitions/345.html), [CWE-434](https://cwe.mitre.org/data/definitions/434.html) |


## Summary
Event-related image data could be modified in transit and that the upload endpoint accepted altered media or non-image content. It also describes a mismatch between the image payload and declared Content-Type of application/json.



## Mitigation
Authenticate event metadata and associated media hashes, use strict supported format and size policies, safely decode and validate actual file content, and isolate untrusted object serving from executable contexts. Apply authenticated TLS and least-privilege access.
