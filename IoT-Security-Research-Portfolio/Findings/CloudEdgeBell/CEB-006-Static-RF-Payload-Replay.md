# CEB-006 — Replayable Indoor-Chime RF Signaling

| Field | Details |
|---|---|
| Research ID | CEB-006 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Candidate weakness | [CWE-294](https://cwe.mitre.org/data/definitions/294.html) |



## Summary
Repeated waveform and payload patterns were observed in the RF transmissions associated with the Bell 24T and its indoor chime. The original research reports that the receiver accepted a previously observed transmission in a controlled test and activated the chime.

Identical-looking waveforms alone are not proof of a replay vulnerability. The evidence of the receiver accepting a previously valid command is essential.

## Equipment and method
The original work used an RTL-SDR Blog V4, SDR#, Universal Radio Hacker, Inspectrum and a Yard Stick One. It combined spectrum inspection, time-domain waveform comparison and observed receiver behavior on researcher-owned paired hardware.

The notes describe sub-GHz signals with ASK/OOK-style pulse-width behavior. Preserve measured carrier and sample settings privately; do not treat estimated baud, timing or encoding as a complete protocol specification. The associated chime firmware and hardware revision are not identified.



## Mitigation
Authenticate messages with per-device keys and a robust freshness mechanism, implement safe counter resynchronization, and ensure reliable legitimate alerts in noisy environments.

