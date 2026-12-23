# Evidence register and publication checklist

The screenshots referenced in the supplied original Markdown have not been opened, obtained or verified in this package. Their contents may contain secrets. Keep originals privately and add sanitized copies after review.

| Research ID | Original source | Suggested public artifacts |
|---|---|---|
| CEB-001 | ImproperCertValidation (2 images) | Redacted flow overview, request/certificate evidence |
| CEB-002 / CEB-003 | ImproperFileUpload (3 images) | HTTP/header evidence, original-versus-modified benign media outcome |
| CEB-004 | IDOR_APIReplay (2 images) | Timestamped requests comparison and independent repeated event |
| CEB-005 | RaceConditionStreamHijack (2 images) | Anonymized session diagram and proof of unintended delivery |
| CEB-006 | RFSignalExploit (4 images) | Spectrum, waveform, spectrogram, masked comparison |
| MIC-001 / MIC-002 | FaultInjection (1 image and narrative) | Annotated PCB, baseline versus recovery transcript if available |
| MIC-003 / MIC-004 | FirmwareExtraction (2 images) | Redacted config schema, public key metadata and static analysis |

## Evidence record template

| Field | Value |
|---|---|
| Evidence ID | E.g. CEB-001-E01 |
| Research ID | |
| Original acquisition date | Unknown if not recorded |
| Source device, hardware revision, firmware | |
| Test environment and scope | |
| Capture or tool version | |
| Original SHA-256 | Private |
| Public sanitized derivative SHA-256 | |
| What this artifact demonstrates | |
| What it does not demonstrate | |
| Redaction verification | |
| Original private location | Not a public path |

## Prepublication review
- Verify each figure against the claim and source device.
- Redact passwords, private keys, tokens, session values, internal URLs, addresses, UUIDs, email addresses, account IDs, private media and reusable RF payloads.
- Redact by removing data from the exported artifact, not reversible overlays.
- Inspect metadata and thumbnails, and inspect the Git history, not only the current tree.
- If sensitive secrets were previously public, consider credential revocation/rotation and appropriate repository history cleanup independently of rewriting the documents.
- Use a private evidence store for raw dumps, PCAPs, detailed signed traffic and device-specific captures.
- Do not fabricate log excerpts, test counts, CVSS scores, reproduction dates or screenshots.
- Verify disclosure authorization and vendor policy before publishing material about unresolved weaknesses.
