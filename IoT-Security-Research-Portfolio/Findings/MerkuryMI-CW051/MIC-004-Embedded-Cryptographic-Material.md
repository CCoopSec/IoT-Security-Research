# MIC-004 — Embedded Cryptographic Material in Vendor Executables

| Field | Details |
|---|---|
| Research ID | MIC-004 |
| Researcher | Chase Cooper |
| Vendor | Merkury Innovations (reported attribution) |
| Product | Merkury MI-CW051 IP Camera |
| Tested firmware | 3.0.0.086 |
| Product reference | [Product information](https://support.merkurysmart.com/hc/en-us/sections/15793498596507-CW051-Indoor-Smart-Camera) |
| Evidence status | Embedded certificates and RSA key-like material reported; use and scope unverified |
| CVE status | Not assigned; verify private key and authentication use |
| Candidate weakness | [CWE-798](https://cwe.mitre.org/data/definitions/798.html) (conditional) |
| Affected versions | Tested configuration only; others unknown |
| Remediation | Unknown; no current retest |

> Historical researcher-owned device analysis. This write-up summarizes the original research record, not an independent new reproduction. The original physical sample is no longer operational.


## Summary
Static firmware examination of proprietary executable files within a read-only SquashFS volume reportedly revealed embedded X.509 certificate data and RSA key-like material. The original study identifies the Pepper application and an ARM v5T little-endian analysis configuration.

Public certificates, CA roots and public keys embedded in binaries are not sensitive by themselves. This finding is a candidate only until evidence identifies an actual private key or fixed authentication credential and demonstrates its security-relevant role.

## Component and trust boundary
The affected area is the vendor application's embedded cryptographic assets and its authentication design. A read-only filesystem or compiled binary does not keep embedded secrets confidential when firmware is readable.

## Historical proof of concept
The original research extracted the firmware and applied offline binary inspection and reverse engineering with binwalk, strings and Ghidra. Cryptographic structures were reported in proprietary binaries.

| Question | Evidence required | Status |
|---|---|---|
| Certificate or public key present? | Parsed public metadata | Reported |
| Private key present? | Offline structural classification, no key disclosure | Reported; independently classify |
| Used as credential? | Redacted static data-flow or authorized evidence | Not established |
| Same across devices? | Multiple authorized independent samples | Not established |
| Trust by cloud services? | Vendor confirmation or authorized validation | Not established |

Evidence should identify whether a blob is a trust anchor, sample key, device-specific credential or a shared private key. Static cross-reference summaries and public-key fingerprints are preferable to publishing material or exact secret offsets.

## Impact
If an embedded private credential is used for authentication, parties able to obtain the executable might obtain that credential as well. A common credential could expand impact across devices, but this has not been demonstrated. An embedded public trust anchor alone is normal and not an issue. TLS decryption or pinning bypass does not follow automatically from this observation.

## Mitigation
Remove fixed private authentication credentials from executables, generate or securely provision unique per-device credentials, protect private keys with a non-exportable storage mechanism where possible, and support revocation and rotation. Public certificates and trust anchors may remain embedded when operationally appropriate.

## Limitations
Only one firmware image is documented. Retain this as a separate provisional record because its root cause could differ from MIC-003. Do not submit as hardcoded credentials until private material and actual credential use are substantiated.
