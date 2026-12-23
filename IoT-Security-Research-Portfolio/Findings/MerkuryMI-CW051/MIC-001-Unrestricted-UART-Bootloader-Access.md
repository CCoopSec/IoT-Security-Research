# MIC-001 — Unrestricted UART Bootloader Access and Privileged Initialization

| Field | Details |
|---|---|
| Research ID | MIC-001 |
| Researcher | Chase Cooper |
| Vendor | Merkury Innovations (reported attribution) |
| Product | Merkury MI-CW051 IP Camera |
| Tested firmware | 3.0.0.086 |
| Product reference | [Product information](https://support.merkurysmart.com/hc/en-us/sections/15793498596507-CW051-Indoor-Smart-Camera) |
| Evidence status | Interactive bootloader and privileged shell reported |
| CVE status | Not assigned; possible submission |
| Candidate weakness | [CWE-306](https://cwe.mitre.org/data/definitions/306.html) (candidate); CWE-1191 only if on-chip debug access is proven |
| Affected versions | Tested configuration only; others unknown |
| Remediation | Unknown; no current retest |

> Historical researcher-owned device analysis. This write-up summarizes the original research record, not an independent new reproduction. The original physical sample is no longer operational.


## Summary
The Merkury MI-CW051 exposes a serial console associated with U-Boot. The original research reports that ordinary interruption of the automatic startup sequence provided access to an unrestricted bootloader console, and that changing kernel initialization behavior subsequently resulted in a privileged shell.

This is distinct from the flash read fault discussed in MIC-002 because the original notes describe normal boot interruption without a deliberately induced fault.

## Component and threat model
Physical access to the PCB and a compatible serial interface are required. The affected boundary is between physical diagnostic access and privileged bootloader or operating-system control. Physical access alone is not proof of a vulnerability; the intended production security policy and unauthorized security effect must be established.

## Historical proof of concept
The original researcher inspected the PCB, identified the UART interface, and recorded startup output using a serial interface board. A baseline boot log was compared with the observed interactive U-Boot console. The research record describes a one-second bootdelay setting, modification of boot arguments and a resulting privileged shell.

| Observation | Evidence |
|---|---|
| UART interface active | PCB image or sanitized serial boot log |
| Normal startup | Baseline boot trace |
| Bootloader interaction | Sanitized console record demonstrating access |
| Authentication barrier | Reported absent; record observed prompts |
| Privileged OS session | Reported root-level shell; retain privilege-verification output |
| Secure boot | Not established |
| Persistent modification | Not independently demonstrated |

Public evidence should show the console state and proof of privileges without reproducing a device-specific access bypass command sequence. Record the exact board revision and laboratory setup privately if preserved.

## Impact
The reported result would allow privileged local access by a party with board-level physical access, potentially exposing device configuration and filesystem data. Persistence and modifications of authenticated firmware depend on additional protections and were not established.

## Root cause
Production bootloader interaction appears insufficiently restricted. UART is a serial interface, not automatically an on-chip debug/test port; CWE-1191 requires a relevant on-chip access mechanism. Absence of secure boot cannot be inferred from editable boot arguments alone.

## Mitigation
Restrict production diagnostic access, authenticate authorized maintenance sessions, protect bootloader configuration and enforce the intended signed boot policy. Ensure recovery remains possible without exposing a general-purpose privileged console.

## Limitations
This candidate is based on the quick note in FaultInjection. No separate root-shell transcript was supplied for the rewrite; locate the original evidence before submission.
