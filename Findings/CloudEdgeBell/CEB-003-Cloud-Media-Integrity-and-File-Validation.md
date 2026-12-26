# CEB-003 — Cloud Media Integrity and File Validation Weaknesses

| Field | Details |
|---|---|
| Research ID | CEB-003 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Weaknesses | [CWE-345](https://cwe.mitre.org/data/definitions/345.html), [CWE-434](https://cwe.mitre.org/data/definitions/434.html) |


## Summary
Event-related image data could be modified in transit and that the upload endpoint accepted altered media or non-image content. It also describes a mismatch between the image payload and declared Content-Type of application/json.


## Impact 
An active Man-in-the-Middle (MitM) can intercept and modify the HTTP POST/PUT requests during transit. This allows an attacker to alter the attached media payloads, injecting falsified surveillance imagery (Data Spoofing) or uploading unauthorized file types directly to the OSS without needing to authenticate. Since the server processes non-image files, it may also allow the upload of malicious scripts (RCE/XSS).


## Reproduction (PoC)

**Necessities:**
- CloudEdge Bell 24T doorbell.
- An interception proxy capable of presenting a self-signed certificate (mitmproxy).
- A controlled network interception environment (Raspberry Pi acting as a rogue wireless access point).

**Steps:**
1. **Configure the Interception Environment:**
	- Use hostapd to convert wireless interface cards into access points.
	- Use dnsmasq for DHCP/DNS.
2. **Set Up the Proxy & Port Forwarding:**
	- Launch mitmproxy as a transparent proxy and configure it to listen on a designated port (e.g., 8081).
	- Configure iptables on the Raspberry Pi to redirect all traffic destined for port 443 to the proxy's listening port:
		- `sudo iptables -t nat -A PREROUTING -i wlan0 -p tcp --dport 443 -j REDIRECT --to-port 8080`
3. **Connect Target Device:**
	- Provision the Doorbell to connect to the rogue access point's SSID, or perform other methods (e.g., ARP cache poisoning) to connect the doorbell to the rogue access point.
4. **Trigger Event:** Physically press the doorbell button or trigger the motion sensor to initiate a media upload.
5. **Capture Traffic:** Utilize the transparent proxy to capture the outbound HTTP POST and PUT requests directed to port 80.
6. **Extract Token:** Inspect the request headers to locate the cleartext `x-oss-security-token` header, which contains the valid STS credentials. Decode the Base64-encoded `x-oss-callback` header to expose the associated userID, deviceID, and event metadata.
7. **Execute Payload Tampering:** Before forwarding the captured PUT request that uploads the file, utilize the proxy to swap the raw image bytes with a falsified image or an alternative file type (such as an executable script). The server will accept the modified payload due to the lack of transport integrity. 
8. **Note:** The firmware incorrectly *tags* the image payload with a `Content-Type: application/json` header, which the backend currently accepts without proper MIME-type enforcement.

<img width="937" height="661" alt="image" src="https://github.com/user-attachments/assets/5aa5d640-c3a1-41b2-9bb4-8c53fb71b960" />

<img width="941" height="98" alt="image" src="https://github.com/user-attachments/assets/8833a8ce-feb5-4006-8293-24b446511a73" />


## Mitigation
Authenticate event metadata and associated media hashes, use strict supported format and size policies, safely decode and validate actual file content, and isolate untrusted object serving from executable contexts. Apply authenticated TLS and least-privilege access.
