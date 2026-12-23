# CEB-005 — Unauthenticated Local Video Signaling and Stream Redirection

| Field | Details |
|---|---|
| Research ID | CEB-005 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Weaknesses | [CWE-346](https://cwe.mitre.org/data/definitions/346.html), [CWE-319](https://cwe.mitre.org/data/definitions/319.html) |



## Summary
Local UDP session negotiation for the Bell 24T reportedly exposed device and session identifiers in plaintext structured messages. The study further reports that live video data could be redirected to a receiver other than the intended viewing client within a controlled LAN.

The exchange is described as ICE-like signaling; conformance to standardized ICE and a specific race-condition root cause have not been demonstrated.

## Component and threat model
The boundary is the camera's local session negotiation and media delivery to an authorized viewer. The reported scenario requires local network access and the ability to influence the exchange. No remote internet-wide access is claimed.



## Root cause
Plaintext signaling was observed; insufficient authentication or destination binding is inferred. The internal negotiation logic remains unknown.

## Mitigation
Authenticate peers, bind destination selection to authenticated session state, use authenticated encryption for signaling and media, enforce freshness, and reject unauthenticated endpoint changes. Regression-test unexpected destination requests and duplicate signaling.

