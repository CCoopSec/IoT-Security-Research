# CEB-007 — Potential Server-Side Request Forgery in Cloud Media Processing

| Field | Details |
|---|---|
| Research ID | CEB-H02 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| Candidate weakness | [CWE-918](https://cwe.mitre.org/data/definitions/918.html) (hypothesis only) |


## 1. Executive Summary
During authorized laboratory analysis of the CloudEdge Bell 24T (`3.4.1.20230404`), traffic interception revealed that motion-event media uploads to cloud Object Storage Services (OSS) occur over unencrypted HTTP (port 80) and incorporate a client-supplied **`x-oss-callback`** header containing Base64-encoded callback metadata alongside cleartext Security Token Service (STS) credentials.

Because the upload architecture relies on a caller-constructed callback specification, it introduces a credible **Server-Side Request Forgery (SSRF) hypothesis (CWE-918)**: if the OSS service or downstream cloud ingestion worker dereferences the callback URL without strict destination allowlisting and IP/redirect validation, an attacker capable of intercepting or forging upload requests could coerce the backend into issuing arbitrary outbound HTTP requests.

**Scope Note:** This report documents the observed technical mechanism and requests vendor-side verification. No unauthorized probes against internal networks, cloud metadata endpoints, or third-party hosts were conducted, and no confirmed internal egress or credential compromise is claimed.


## 2. Observed Technical Mechanism & Architecture
Analysis of device-to-cloud media upload traffic identified the following data flow:

1. **Trigger:** Motion detection initiates a media upload from the CloudEdge Bell 24T to the configured cloud Object Storage Service (OSS) endpoint.
2. **Transport:** Upload traffic is transmitted over **unencrypted HTTP (TCP/80)**, exposing headers and payload contents to network-level interception and tampering.
3. **Callback Header (`x-oss-callback`):** The HTTP upload request includes an `x-oss-callback` header carrying a **Base64-encoded JSON/structured payload** specifying:
   - A target callback URL
   - Device and account identifiers (`userID`, `deviceID`)
   - Motion/event metadata
4. **Authentication Context:** Requests observed in transit additionally exposed cleartext STS security tokens and utilized hardware identifiers with custom HMAC-based API headers.

### Relationship to Adjacent Findings
- **CEB-002 (Callback Metadata Exposure):** Documents the interception of the `x-oss-callback` header, decoded metadata fields, and cleartext STS tokens over HTTP/80.
- **CEB-003 (Media Integrity):** Addresses integrity gaps in uploaded media handling that compound risk if callback validation and object verification are decoupled.

---

## 3. Threat Model & Attack Hypothesis (CWE-918)
If the OSS callback service or cloud API gateway trusts the URL embedded inside the client-built `x-oss-callback` header, two primary failure modes arise:

- **Direct Callback Manipulation (MitM / Token Abuse):** An attacker on the local path (exploiting plaintext HTTP/80) or holding intercepted STS credentials could modify or replay an upload request with a substituted Base64-encoded `x-oss-callback` destination.
- **Backend Egress Coercion:** Upon completing the object upload, the OSS server initiates an HTTP POST callback directly from cloud infrastructure to the specified URL. Without strict post-resolution egress controls, this request could target:
  - Internal RFC1918 or VPC-local services
  - Cloud instance metadata services (e.g., `169.254.169.254`)
  - Third-party hosts using the vendor's IP reputation and network context

*Crucial Distinction:* Client-side observation confirms that the callback URL is present in plaintext/Base64 on the wire; it does **not** by itself prove that the OSS backend accepts arbitrary unallowlisted callback hosts.

---

## 4. Authorized Verification Methodology
Because responsible testing prohibits probing unowned internal or third-party infrastructure, Meari Technologies / CloudEdge engineering should validate this condition internally using the following steps:

1. **Static/Schema Audit:** Inspect the OSS bucket/upload policy and backend callback parser to determine whether `callbackUrl` (or equivalent fields inside `x-oss-callback`) is accepted from the client or overwritten server-side via signed policy conditions.
2. **Controlled Out-of-Band (OAST) Test:** Using an authorized staging bucket and a dedicated, time-boxed listener domain, submit a test upload with a modified Base64-encoded `x-oss-callback` URL.
3. **Egress Verification Criteria:** The vulnerability is **confirmed** if backend/OSS server egress logs (distinct from the test device, mobile app, or proxy IP) initiate an outbound connection to the unallowlisted listener.

---

## 5. Specific Engineering Questions
1. Does the OSS policy enforce an exact-match or strict host-allowlist restriction on the `x-oss-callback` `callbackUrl` field, or is the client-supplied value dereferenced directly?
2. Are DNS resolution pinning and redirect re-validation applied to outbound callback workers to prevent DNS rebinding and open-redirect bypasses?
3. Are legacy endpoints still accepting HTTP (port 80) uploads from firmware `3.4.1.20230404`, or has TLS been enforced server-side with older STS tokens revoked?

---

## 6. Recommended Mitigations
- **Eliminate Client-Controlled Callback URLs:** Move callback routing entirely server-side using event notifications (e.g., native OSS bucket event triggers to an internal queue/function) rather than trusting client-supplied `x-oss-callback` destinations.
- **Strict Egress & Allowlist Enforcement:** If outbound webhooks are required, validate destination hosts against an explicit allowlist **after** DNS resolution, block RFC1918/loopback/link-local/metadata IP ranges, and disable or re-validate HTTP redirects.
- **Enforce Transport Security:** Deprecate plaintext HTTP (port 80) for all media uploads and API calls; require TLS 1.2+ with certificate validation and migrate away from exposing reusable STS tokens on the wire.
