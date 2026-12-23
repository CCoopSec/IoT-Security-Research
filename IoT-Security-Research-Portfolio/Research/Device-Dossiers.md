# Device dossiers and low-level research notes

## CloudEdge Bell 24T
- Vendor attribution: Meari Technologies; exact cloud component ownership should be confirmed during disclosure.
- Tested firmware: 3.4.1.20230404.
- Status: original doorbell no longer functional; associated chime retained.
- Research layers: HTTPS validation, HTTP media transport, object storage metadata, API freshness, UDP session negotiation, sub-GHz RF.
- Useful additional notes: network flow inventory (protocol, direction, event correlation), redacted API schema, media pipeline diagram, signaling state diagram with identifiers removed, RF capture comparison with payload removed.

## Merkury MI-CW051
- Vendor: Merkury Innovations; exact upstream OEM and Pepper service ownership unverified.
- Tested firmware: 3.0.0.086.
- Status: original sample no longer functional.
- Flash: ZBIT ZB25VQ64, reportedly 8 MiB.
- Boot chain: U-Boot startup, external flash, observed privileged console; actual verified-boot configuration unknown.
- Filesystems: JFFS2 writable configuration and SquashFS read-only vendor content reported.
- Architecture: ARM v5T little-endian analysis configuration reported; verify exact SoC and executable metadata.
- Useful additional notes: annotated PCB identification without sensitive access paths, flash layout with verified boundaries and no secret offsets, boot log interpretation, filesystem inventory, public certificates versus private key classification, sanitized binary function/cross-reference summaries.

## Recommended note structure
For device internals that are not vulnerabilities, use an Overview, Observed architecture, Tools, Measurement method, Results, Limitations and References. Assign a neutral research-note identifier, not a CVE placeholder. Preserve actual measurement values where safe; mark unmeasured values unknown.

Do not infer SoC features, secure boot status, firmware update authenticity, credential reuse, TLS modes or protocol conformance from one observation.
