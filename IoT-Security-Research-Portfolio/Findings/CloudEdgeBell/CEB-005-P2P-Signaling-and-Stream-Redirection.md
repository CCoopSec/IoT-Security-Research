# CEB-005 — Unauthenticated Local Video Signaling and Stream Redirection

| Field | Details |
|---|---|
| Research ID | CEB-005 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| Evidence status | Plaintext signaling and redirection reported |
| CVE status | Not assigned; possible submission |
| Candidate weakness | [CWE-346](https://cwe.mitre.org/data/definitions/346.html) (candidate); [CWE-319](https://cwe.mitre.org/data/definitions/319.html) |
| Affected versions | Tested configuration only; others unknown |
| Remediation | Unknown; no current retest |

> Historical researcher-owned device analysis. This write-up summarizes the original research record, not an independent new reproduction. The original physical sample is no longer operational.


## Summary
Local UDP session negotiation for the Bell 24T reportedly exposed device and session identifiers in plaintext structured messages. The study further reports that live video data could be redirected to a receiver other than the intended viewing client within a controlled LAN.

The exchange is described as ICE-like signaling; conformance to standardized ICE and a specific race-condition root cause have not been demonstrated.

## Component and threat model
The boundary is the camera's local session negotiation and media delivery to an authorized viewer. The reported scenario requires local network access and the ability to influence the exchange. No remote internet-wide access is claimed.

## Historical proof of concept
The original researcher used owned camera and client hardware, packet inspection and an isolated LAN to compare ordinary streaming with a session whose delivery destination differed from the intended client.

| Property | Observation |
|---|---|
| Signaling confidentiality | Plaintext UDP messages observed |
| Session metadata | Device and session identifiers reportedly visible |
| Intended delivery | Baseline normal session |
| Unintended delivery | Redirection reported |
| Media readability | H.264 data reportedly readable at unintended receiver |
| Race behavior | Not independently characterized |
| Cross-account or remote reachability | Unknown |

Evidence of a readable frame or matching media stream at the unintended receiver is stronger than proof of packet arrival alone.

## Evidence
Review both original RaceConditionStreamHijack screenshots. Provide redacted packet diagrams and anonymized intended-versus-observed delivery traces, with a frame hash or screenshot of benign synthetic footage if available. Remove IDs, endpoint parameters and personal imagery. Do not include live stream interception automation.

## Impact
If original evidence confirms readable video at an unauthorized receiver, the confidentiality of surveillance is compromised in the local scenario. Session interruption is possible but not quantified. Neither arbitrary remote viewing nor access to other households is established.

## Root cause
Plaintext signaling was observed; insufficient authentication or destination binding is inferred. The internal negotiation logic remains unknown.

## Mitigation
Authenticate peers, bind destination selection to authenticated session state, use authenticated encryption for signaling and media, enforce freshness, and reject unauthenticated endpoint changes. Regression-test unexpected destination requests and duplicate signaling.

## Limitations
If the retained evidence shows only signaling, classify stream redirection as an unverified historical claim until supporting evidence is recovered.
