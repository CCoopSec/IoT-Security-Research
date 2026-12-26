# IoT Security Research

Independent research into hardware, firmware, wireless, network and cloud security of consumer connected devices.

This repository documents experiments and vulnerability PoCs. More detailed methodology/notes can be found at https://coopinfosec.com

## Research background

Undergraduate research paper *Hardware, RF, and Cloud Vulnerabilities in Consumer IP Cameras* (IEEE HBMSS 2026, Best Student Paper Award). I will add the verified publication link and DOI when available.

## Findings

| ID | Report |
|---|---|
| CEB-001 | [Improper TLS validation](Findings/CloudEdgeBell/CEB-001-Improper-TLS-Certificate-Validation.md) |
| CEB-002 | [Cleartext media and credential transport](Findings/CloudEdgeBell/CEB-002-Cleartext-Media-and-Storage-Credentials.md) | 
| CEB-003 | [Media integrity and validation](Findings/CloudEdgeBell/CEB-003-Cloud-Media-Integrity-and-File-Validation.md) |
| CEB-004 | [API replay](Findings/CloudEdgeBell/CEB-004-API-Request-Replay.md) | 
| CEB-005 | [Local P2P stream signaling](Findings/CloudEdgeBell/CEB-005-P2P-Signaling-and-Stream-Redirection.md) |
| CEB-006 | [RF chime replay](Findings/CloudEdgeBell/CEB-006-Static-RF-Payload-Replay.md) | 
| MIC-001 | [Unrestricted bootloader access](Findings/MerkuryMI-CW051/MIC-001-Unrestricted-UART-Bootloader-Access.md) | 
| MIC-002 | [Bootloader fault recovery](Findings/MerkuryMI-CW051/MIC-002-Insecure-Bootloader-Recovery-After-Flash-Fault.md) | 
| MIC-003 | [Cleartext credential storage](Findings/MerkuryMI-CW051/MIC-003-Cleartext-Credential-Storage.md) | 
| MIC-004 | [Embedded cryptographic material](Findings/MerkuryMI-CW051/MIC-004-Embedded-Cryptographic-Material.md) | 

