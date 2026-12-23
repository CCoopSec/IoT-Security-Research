# CEB-001 — Improper TLS Certificate Validation

| Field | Details |
|---|---|
| Research ID | CEB-001 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product page | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Weakness | [CWE-295](https://cwe.mitre.org/data/definitions/295.html) |


## Summary
The CloudEdge Bell 24T fails to properly validate SSL/TLS certificates when communicating with its backend cloud infrastructure. This allows an attacker to intercept, decrypt, and manipulate 'secure' HTTPS application-layer communications to port 443 via a Man-in-the-Middle (MitM) attack.


## Impact
By routing the device's traffic through a rogue wireless access point paired with a transparent proxy, an attacker can completely compromise the confidentiality and integrity of the device-to-cloud communication stream. 
- **Information Disclosure:** Silent interception of video feeds, account identifiers, session tokens, and potentially plaintext credentials.
- **Data Modification:** Tampering with API requests and responses (e.g., spoof status events, inject custom payloads, utilize paid features without payment, or modify device configuration states).


## Reproduction (PoC)
Necessities:
- CloudEdge Bell 24T doorbell.
- An interception proxy capable of presenting a self-signed certificate (mitmproxy).
- A controlled network interception environment (Raspberry Pi acting as a rogue wireless access point).

1. Configure the Interception Environment:
	- Use hostapd to convert wireless interface cards into access points.
	- Use dnsmasq for DHCP/DNS.
2. Set Up the Proxy & Port Forwarding:
	- Launch mitmproxy as a transparent proxy and configure it to listen on a designated port (e.g., 8081).
	- Configure iptables on the Raspberry Pi to redirect all traffic destined for port 443 to the proxy's listening port:
		- `sudo iptables -t nat -A PREROUTING -i wlan0 -p tcp --dport 443 -j REDIRECT --to-port 8080`
3. Connect Target Device:
	- Provision the Doorbell to connect to the rogue access point's SSID, or perform other methods (e.g., ARP cache poisoning) to connect the doorbell to the rogue access point.
4. Execute Interception:
	- Monitor the traffic stream using the proxy.
	- **Observation:** The doorbell does not drop the connection upon receiving the proxy's untrusted, self-signed certificate. The TLS handshake completes successfully without triggering any certificate pinning or chain validation failure routines.
	- **Result:** Decrypted HTTPS traffic originating from and destined to the doorbell is fully visible and editable in the proxy.

Showcase of the captured flows using mitmproxy:
<img width="1905" height="701" alt="image" src="https://github.com/user-attachments/assets/442f22a7-2041-4545-a485-a32f5dc7f15f" />


Detailed look into a POST request:
<img width="1900" height="825" alt="image" src="https://github.com/user-attachments/assets/ccd7038a-c3db-45d7-9008-9667b8f5974c" />


## Recommended Mitigation:
- **Certificate Validation:** The firmware must be updated to enforce strict validation of the SSL/TLS certificate chain against a trusted root CA store.
- **Certificate Pinning:** Implement public key or certificate pinning for all communications between the physical device and the Meari Technologies backend APIs to explicitly reject arbitrary or self-signed certificates.
