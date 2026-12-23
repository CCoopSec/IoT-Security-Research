# IoT Security Research

Independent research by Chase Cooper into hardware, firmware, wireless, network and cloud security of consumer connected devices.

This repository documents historical experiments, evidence-supported vulnerability candidates and theoretical research questions. Each finding has a stable internal identifier; these identifiers are not CVE assignments.

## Research background

The work builds on the undergraduate research paper *Hardware, RF, and Cloud Vulnerabilities in Consumer IP Cameras* (IEEE HBMSS 2026, Best Student Paper Award, as reported by the researcher). Add the verified publication link and DOI when available.

## Findings

| ID | Report | State |
|---|---|---|
| CEB-001 | [Improper TLS validation](Findings/CloudEdgeBell/CEB-001-Improper-TLS-Certificate-Validation.md) | Demonstrated in original notes |
| CEB-002 | [Cleartext media and credential transport](Findings/CloudEdgeBell/CEB-002-Cleartext-Media-and-Storage-Credentials.md) | Demonstrated in original notes |
| CEB-003 | [Media integrity and validation](Findings/CloudEdgeBell/CEB-003-Cloud-Media-Integrity-and-File-Validation.md) | Candidate; downstream effect uncertain |
| CEB-004 | [API replay](Findings/CloudEdgeBell/CEB-004-API-Request-Replay.md) | Reported; verify repeat effect |
| CEB-005 | [Local P2P stream signaling](Findings/CloudEdgeBell/CEB-005-P2P-Signaling-and-Stream-Redirection.md) | Reported; verify redirection evidence |
| CEB-006 | [RF chime replay](Findings/CloudEdgeBell/CEB-006-Static-RF-Payload-Replay.md) | Reported; verify receiver evidence |
| MIC-001 | [Unrestricted bootloader access](Findings/MerkuryMI-CW051/MIC-001-Unrestricted-UART-Bootloader-Access.md) | Reported privileged access |
| MIC-002 | [Bootloader fault recovery](Findings/MerkuryMI-CW051/MIC-002-Insecure-Bootloader-Recovery-After-Flash-Fault.md) | Candidate; assess overlap |
| MIC-003 | [Cleartext credential storage](Findings/MerkuryMI-CW051/MIC-003-Cleartext-Credential-Storage.md) | Demonstrated in original notes |
| MIC-004 | [Embedded cryptographic material](Findings/MerkuryMI-CW051/MIC-004-Embedded-Cryptographic-Material.md) | Candidate; actual credential use uncertain |

## Unverified research hypotheses

- [CEB-H01 — Potential IDOR](Hypotheses/CloudEdgeBell/CEB-H01-Potential-Cross-Account-IDOR.md)
- [CEB-H02 — Potential SSRF](Hypotheses/CloudEdgeBell/CEB-H02-Potential-SSRF.md)

Neither hypothesis has been validated or is counted among established vulnerabilities. No CVEs are claimed as assigned in this repository.

## Supporting materials

- [Device research dossiers and additional technical notes](Research/Device-Dossiers.md)
- [Evidence register and publication checklist](Research/Evidence-Register.md)
- [Disclosure tracker and mapping](Research/Disclosure-Tracker.md)
- [Reusable finding template](Research/Finding-Template.md)
- Tools: retain existing AccessPoint.sh, mitmToJSON.py and pcapParser.py in the original Tools directory after reviewing dependencies, sensitive output and intended usage.

All tested hardware was researcher-owned. Cloud or third-party testing requires appropriate authorization. Public materials exclude credentials, reusable captured payloads, private media and raw sensitive dumps. The original camera and doorbell samples are now non-operational; historical results are not evidence about current production versions.
