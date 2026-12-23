# MIC-002 — Insecure Bootloader Recovery Following SPI Flash Read Fault

| Field | Details |
|---|---|
| Research ID | MIC-002 |
| Researcher | Chase Cooper |
| Vendor | Merkury Innovations (reported attribution) |
| Product | Merkury MI-CW051 IP Camera |
| Tested firmware | 3.0.0.086 |
| Product reference | [Product information](https://support.merkurysmart.com/hc/en-us/sections/15793498596507-CW051-Indoor-Smart-Camera) |
| Evidence status | Read fault and unrestricted console reported |
| CVE status | Not assigned; assess independence from MIC-001 |
| Candidate weakness | [CWE-755](https://cwe.mitre.org/data/definitions/755.html) (candidate); not CWE-1332 unless instruction skipping is proven |
| Affected versions | Tested configuration only; others unknown |
| Remediation | Unknown; no current retest |

> Historical researcher-owned device analysis. This write-up summarizes the original research record, not an independent new reproduction. The original physical sample is no longer operational.


## Summary
The MI-CW051 uses an external ZBIT ZB25VQ64 SPI NOR flash device. The original hardware study reports that an induced flash read disruption during startup forced U-Boot into an unrestricted interactive console instead of continuing its normal boot sequence.

The phenomenon is a storage-bus read fault with a bootloader recovery outcome, not demonstrated CPU instruction skipping or a confirmed voltage/clock glitch.

## Component and threat model
Physical access to the camera board is required. The affected trust boundary concerns recovery behavior after an abnormal storage read and the security policy controlling access to the bootloader.

## Historical proof of concept
The original experiment monitored startup output using a serial interface and compared normal boot behavior with an induced SPI read error. The researcher observed a flash read failure followed by entry into the bootloader's interactive state.

| Condition | Expected secure behavior | Reported result |
|---|---|---|
| Normal flash read | Normal authorized startup | Normal startup |
| Flash read disruption | Secure error/recovery policy | Read failure and interactive U-Boot console |
| Interactive state authentication | Restrict unauthorized access | Reported unrestricted access |
| CPU instruction skip | Not inferred from a storage error | Not demonstrated |
| Verified boot bypass | Requires proof of rejected image subsequently executing | Not demonstrated |

The public report deliberately omits the destructive electrical injection procedure. Do not repeat shorts on powered hardware; device damage and invalid experimental conclusions are possible.

## Evidence
Review the original FaultInjection PCB image and serial evidence, if available. A useful annotated figure would show the flash package and serial interface generally; a sanitized normal-versus-fault boot transcript would establish the behavioral difference. Record onset, repeatability, board revision and equipment in private lab notes without making claims unsupported by surviving records.

## Impact
A fault that exposes an unauthorized privileged recovery interface can undermine boot-time access restrictions. The original notes do not establish bypass of signature verification, persistence or total device compromise from the read fault alone.

## Root cause
Insecure handling of a storage read failure is a candidate explanation. Exposed package pins are an enabling physical condition, not automatically the primary security flaw.

## Mitigation
Use authenticated recovery, consistent privilege policy across error paths, validated boot components, protected configuration and a hardware root of trust where appropriate. Ensure interrupted reads never expose unauthorized privilege. Evaluate physical hardening in the product threat model; potting is defense in depth, not a substitute for secure recovery.

## CVE assessment
If the fault merely reaches the same unrestricted console as MIC-001, it may be an alternate access path rather than a distinct vulnerability. Separate assignment requires independently supported root cause and impact.
