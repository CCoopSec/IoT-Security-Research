# CEB-002 — Cleartext Transmission of Event Media and Storage Credentials

| Field | Details |
|---|---|
| Research ID | CEB-002 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Weakness | [CWE-319](https://cwe.mitre.org/data/definitions/319.html) |


## Summary
The CloudEdge Bell 24T transmits event media (such as images captured during motion detection) and temporary Security Token Service (STS) credentials to a cloud Object Storage Service (OSS) over unencrypted HTTP (Port 80) before being pushed to the mobile application as an alert. This lack of transport security exposes sensitive credentials and allows active modification of media payloads in transit. 


## Impact 
Because this transport layer lacks encryption, transmissions can be intercepted. An unauthorized adversary who intercepts the cleartext `x-oss-security-token` is granted complete read and write privileges to the victim's remote cloud storage infrastructure. 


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
7. **Note:** The firmware incorrectly *tags* the image payload with a `Content-Type: application/json` header, which the backend currently accepts without proper MIME-type enforcement.

<img width="943" height="674" alt="image" src="https://github.com/user-attachments/assets/3c025980-bded-4060-a47e-8ff27d5c70b4" />

<img width="688" height="77" alt="image" src="https://github.com/user-attachments/assets/986c151a-4026-4a5b-b317-987857d8bf02" />


## Mitigation
Require authenticated TLS for uploads and callbacks; minimize credential lifetime and permissions; scope authorization to the necessary object and operation. Rotate exposed credentials as appropriate and audit storage actions. Validate the authenticity of media independently where required.

