# CEB-002 — Cleartext Transmission of Event Media and Storage Credentials

| Field | Details |
|---|---|
| Research ID | CEB-002 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| Evidence status | Demonstrated in original notes |
| CVE status | Not assigned; possible submission |
| Candidate weakness | [CWE-319](https://cwe.mitre.org/data/definitions/319.html) |
| Affected versions | Tested configuration only; others unknown |
| Remediation | Unknown; no current retest |

> Historical researcher-owned device analysis. This write-up summarizes the original research record, not an independent new reproduction. The original physical sample is no longer operational.


## Summary
Event-associated traffic from the Bell 24T reportedly used unencrypted HTTP to transfer image data and temporary authentication material associated with cloud object storage (OSS). The original record identifies an x-oss-security-token header and Base64-encoded callback metadata. Base64 provides no confidentiality.

## Component and threat model
The affected boundary is the camera's event-media upload path to cloud object storage. A network observer can inspect cleartext contents; a party influencing the path may also affect integrity, subject to independent application checks. This finding is distinct from certificate validation on HTTPS connections.

## Historical proof of concept
The original isolated-network study correlated researcher-generated doorbell events with captured outbound HTTP transfers from the owned device. Capture records were examined for protocol, content and authentication-related metadata.

| Attribute | Recorded result |
|---|---|
| Transport | Plain HTTP reported |
| Media | Event-associated image data reported |
| Authentication material | Temporary storage security token reported visible |
| Callback metadata | Base64-encoded structured values observed |
| Token expiration and scope | Not established |
| Object permissions | Not established |
| Versions beyond tested device | Unknown |

Evidence should correlate event timestamps with HTTP requests and identify sensitive field presence without revealing their values.

## Evidence
Review the three original ImproperFileUpload screenshots. Preserve a redacted transport/protocol overview, header evidence and event-to-flow correlation. Never publish active tokens, companion credentials, signatures, signed URLs, bucket names, account IDs or private media. Record hashes of original captures in the private evidence register.

## Impact
Exposure of event media and temporary authentication material reduces confidentiality against an observer of the affected path. Unauthorized object operations may be possible if the full required credential set is obtained and its permissions allow those operations. Token presence alone does not establish complete read/write access, cross-account access or account-wide compromise.

## Root cause
The tested event-media path uses a transport without encryption. Application-layer integrity and the scope of the credential were not established.

## Mitigation
Require authenticated TLS for uploads and callbacks; minimize credential lifetime and permissions; scope authorization to the necessary object and operation. Rotate exposed credentials as appropriate and audit storage actions. Validate the authenticity of media independently where required.

## Limitations
Historical observations only; no new permission testing. Media integrity is addressed separately in CEB-003.
