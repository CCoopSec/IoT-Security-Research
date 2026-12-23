# MIC-003 — Cleartext Storage of Network Credentials and Device Private Key Material

| Field | Details |
|---|---|
| Research ID | MIC-003 |
| Researcher | Chase Cooper |
| Vendor | Merkury Innovations (reported attribution) |
| Product | Merkury MI-CW051 IP Camera |
| Tested firmware | 3.0.0.086 |
| Product reference | [Product information](https://support.merkurysmart.com/hc/en-us/sections/15793498596507-CW051-Indoor-Smart-Camera) |
| Evidence status | Firmware extraction and plaintext material reported |
| CVE status | Not assigned; possible submission |
| Candidate weakness | [CWE-312](https://cwe.mitre.org/data/definitions/312.html) |
| Affected versions | Tested configuration only; others unknown |
| Remediation | Unknown; no current retest |

> Historical researcher-owned device analysis. This write-up summarizes the original research record, not an independent new reproduction. The original physical sample is no longer operational.


## Summary
Offline analysis of the MI-CW051 flash image reportedly identified sensitive configuration values in writable JFFS2 filesystems, including Wi-Fi authentication information and RSA private-key material associated with a client certificate.

This finding concerns sensitive secrets accessible in readable persistent storage, not the presence of a public certificate. The embedded-binary investigation is documented independently in MIC-004.

## Hardware and firmware context
The original study identifies the external ZBIT ZB25VQ64 SPI NOR flash as an 8 MiB device. The firmware dump reportedly contains writable JFFS2 filesystems and read-only SquashFS volumes. Physical flash acquisition, filesystem identification and offline configuration analysis were performed with researcher-owned hardware and an XGecu T48, binwalk and other inspection tools.

## Historical proof of concept
The original research acquired a raw flash image and inspected extracted filesystems offline. The relevant evidence is a valid extraction and a sanitized configuration schema demonstrating that secrets were stored as intelligible values.

| Material | Reported observation |
|---|---|
| Wi-Fi SSID | Local network identifier |
| Wi-Fi password | Cleartext value |
| X.509 certificate | Public certificate data, not inherently secret |
| RSA private key | Cleartext material reported |
| Key size | 1024 bits reported; verify from key metadata |
| Unique per device | Not established |
| Cloud acceptance/reuse | Not tested |

Record the dump size, SHA-256, matching independent reads if available, filesystem extraction logs and redacted secret-type metadata. Do not publish actual firmware images, keys, Wi-Fi credentials or exact secret-location instructions.

## Evidence and verification
Use the two original FirmwareExtraction screenshots only after removing every credential and identifier. A better public exhibit shows an anonymized field schema and key metadata with all values redacted. Offline confirmation of a key pair can be documented via public-key fingerprint correspondence rather than the private key itself.

## Impact
Physical access sufficient to read the affected nonvolatile memory may expose the provisioned network password and private device authentication material. If the private key remains valid and the service accepts it, device impersonation may be possible; cross-device reuse, server acceptance and account access are not established. Private key possession does not automatically decrypt recorded TLS sessions employing forward secrecy or bypass certificate pinning.

## Root cause
Reported cleartext storage in writable flash. The actual hardware key-storage capability and secure storage design are unknown.

## Mitigation
Keep sensitive device credentials in a hardware-backed non-exportable store where feasible; protect configuration at rest using key management that does not leave the decryption key equally exposed. Provision unique credentials, enable rotation and revocation, and minimize persisted secrets. Evaluate secure storage and boot protections together.

## Limitations
One extracted image; no population-wide key comparison or subsequent cloud authentication performed.
