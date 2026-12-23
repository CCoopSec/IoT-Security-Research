# CEB-006 — Replayable Indoor-Chime RF Signaling

| Field | Details |
|---|---|
| Research ID | CEB-006 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| Evidence status | Static patterns and receiver activation reported |
| CVE status | Not assigned; possible submission |
| Candidate weakness | [CWE-294](https://cwe.mitre.org/data/definitions/294.html) (candidate) |
| Affected versions | Tested configuration only; others unknown |
| Remediation | Unknown; no current retest |

> Historical researcher-owned device analysis. This write-up summarizes the original research record, not an independent new reproduction. The original physical sample is no longer operational.


## Summary
Repeated waveform and payload patterns were observed in the RF transmissions associated with the Bell 24T and its indoor chime. The original research reports that the receiver accepted a previously observed transmission in a controlled test and activated the chime.

Identical-looking waveforms alone are not proof of a replay vulnerability. The evidence of the receiver accepting a previously valid command is essential.

## Equipment and method
The original work used an RTL-SDR Blog V4, SDR#, Universal Radio Hacker, Inspectrum and a Yard Stick One. It combined spectrum inspection, time-domain waveform comparison and observed receiver behavior on researcher-owned paired hardware.

The notes describe sub-GHz signals with ASK/OOK-style pulse-width behavior. Preserve measured carrier and sample settings privately; do not treat estimated baud, timing or encoding as a complete protocol specification. The associated chime firmware and hardware revision are not identified.

## Historical proof of concept
The study compared several manually generated doorbell events and corresponding RF captures; it then recorded a receiver activation attributed to a repeated transmission. Document the number of trials, elapsed time and baseline receiver behavior if those data survive.

| Evidence | Interpretation |
|---|---|
| Spectrum overview | RF activity during test events |
| Time-domain waveform | Signal structure |
| Spectrogram | Duration and spectral behavior |
| Comparison of five original signals | Repeated patterns |
| Receiver activation record | Evidence of accepted replay |

The four RFSignalExploit screenshots document portions of this analysis. Add sanitized images masking reusable device-specific payload bits. Keep unmodified I/Q recordings private.

## Impact
Reported unauthorized chime activation can undermine confidence in physical alerts. No cloud access, property entry, compromise of another device or effective range was established. RF interference is a general wireless availability issue, not itself evidence of this specific weakness. Intentional jamming is excluded.

## Root cause
The observed behavior suggests inadequate freshness protection. The exact message authentication, checksum and counter scheme remain unverified.

## Mitigation
Authenticate messages with per-device keys and a robust freshness mechanism, implement safe counter resynchronization, and ensure reliable legitimate alerts in noisy environments.

## Limitations
One paired system, historical observation, and no verified region or chime firmware. No new RF transmission is necessary for portfolio documentation.
