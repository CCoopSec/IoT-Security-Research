# CEB-001 — Improper TLS Certificate Validation

| Field | Details |
|---|---|
| Research ID | CEB-001 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| Evidence status | Demonstrated in original notes |
| CVE status | Not assigned; possible submission |
| Candidate weakness | [CWE-295](https://cwe.mitre.org/data/definitions/295.html) |
| Affected versions | Tested configuration only; others unknown |
| Remediation | Unknown; no current retest |

> Historical researcher-owned device analysis. This write-up summarizes the original research record, not an independent new reproduction. The original physical sample is no longer operational.


## Summary
The Bell 24T reportedly continued HTTPS communication when presented with an untrusted certificate in a controlled network environment. The device's application-layer requests and responses were visible in a TLS inspection proxy. This indicates improper server certificate validation on the tested connection; lack of certificate pinning alone is not a vulnerability.

## Component and threat model
The affected component is the device TLS client connecting to cloud services. The adversary requires a position capable of influencing the network path. Other endpoints, the companion application and later firmware were not tested. The missing validation check (issuer, hostname, validity, or more than one) remains unknown.

## Historical proof of concept
The researcher used an isolated Raspberry Pi access point, DHCP/DNS services, a TLS inspection proxy and the owned doorbell. Normal HTTPS operation was compared with the test proxy presenting a certificate not trusted by the target device. No proxy trust anchor was intentionally installed on the device, according to the original description.

| Test | Expected | Reported |
|---|---|---|
| Valid server connection | Successful connection | Normal operation |
| Untrusted certificate | Connection rejected | Application communication continued |
| Intermediary visibility | Application content unavailable | Decrypted HTTP messages visible |

Capture the certificate issuer, validity, trust status and handshake result if these survive in the original records. A decrypted flow alone is insufficient to establish that an untrusted certificate was accepted. Associate observed traffic with the hardware, not just the phone.

## Evidence
The original ImproperCertValidation screenshots show a proxy flow overview and detailed POST request. Add sanitized versions showing the relevant certificate and traffic behavior. Redact tokens, IDs, addresses and confidential payloads. Retain the complete original capture privately.

## Impact
Demonstrated: exposure of the tested HTTPS application traffic to an intermediary controlling the network path. Potential consequences include request manipulation and authentication material exposure depending on application-level checks. Unauthorized video decryption, account takeover and paid-feature bypass are not independently established.

## Root cause
Inadequate server certificate validation is inferred from the observable client behavior; precise firmware implementation is unknown.

## Mitigation
Perform strict chain, validity and hostname checks against a maintained trust store; fail closed without insecure fallback. Consider certificate or public key pinning only with secure rotation and recovery. Independently enforce authentication and authorization on API requests. Regression-test untrusted issuers, hostname mismatch and expiration.

## Limitations
One firmware version; no verified fixed version. Related: CEB-002, CEB-004.
