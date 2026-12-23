# MIC-001 — Unrestricted UART Bootloader Access and Privileged Initialization

| Field | Details |
|---|---|
| Research ID | MIC-001 |
| Researcher | Chase Cooper |
| Vendor | Merkury Innovations (reported attribution) |
| Product | Merkury MI-CW051 IP Camera |
| Tested firmware | 3.0.0.086 |
| Product reference | [Product information](https://support.merkurysmart.com/hc/en-us/sections/15793498596507-CW051-Indoor-Smart-Camera) |
| CVE status | Not assigned; submitted |
| Weaknesses | [CWE-306](https://cwe.mitre.org/data/definitions/306.html) ; CWE-1191 only if on-chip debug access is proven |



## Summary
The Merkury MI-CW051 exposes a serial console associated with U-Boot. The original research reports that ordinary interruption of the automatic startup sequence provided access to an unrestricted bootloader console, and that changing kernel initialization behavior subsequently resulted in a privileged shell.

This is distinct from the flash read fault discussed in MIC-002 because the original notes describe normal boot interruption without a deliberately induced fault.

## Component and threat model
Physical access to the PCB and a compatible serial interface are required. The affected boundary is between physical diagnostic access and privileged bootloader or operating-system control. Physical access alone is not proof of a vulnerability; the intended production security policy and unauthorized security effect must be established.



## Mitigation
Restrict production diagnostic access, authenticate authorized maintenance sessions, protect bootloader configuration and enforce the intended signed boot policy. Ensure recovery remains possible without exposing a general-purpose privileged console.

## Limitations
This candidate is based on the quick note in FaultInjection. No separate root-shell transcript was supplied for the rewrite; locate the original evidence before submission.
