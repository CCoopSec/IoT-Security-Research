# CEB-005 — Unauthenticated Local Video Signaling and Stream Redirection

| Field | Details |
|---|---|
| Research ID | CEB-005 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Weaknesses | [CWE-346](https://cwe.mitre.org/data/definitions/346.html), [CWE-319](https://cwe.mitre.org/data/definitions/319.html) |


## Summary
During real-time video streaming, the CloudEdge Bell 24T initiates Peer-to-Peer (P2P) session negotiation by broadcasting its Device UUID and Session ID (SID) in plaintext JSON via UDP across the local subnet.


## Impact
Because this Interactive Connectivity Establishment (ICE) signaling occurs entirely in plaintext without mutual authentication, an attacker on the local network can exploit a hole-punching race condition. This allows the attacker to forcefully redirect the unencrypted UDP packet stream (containing the live H.264 video feed) directly to an arbitrary listening socket for unauthorized real-time surveillance.


## Reproduction (PoC)

**Necessities:**
- CloudEdge Bell 24T doorbell.
- Local network access (same LAN as the doorbell).
- Packet sniffer (e.g., `tshark` or Wireshark) and `netcat`.
**Steps:**
1. **Configure the Interception Environment:**
	- Use hostapd to convert wireless interface cards into access points.
	- Use dnsmasq for DHCP/DNS.
2. **Set Up the Proxy & Port Forwarding:**
	- Launch mitmproxy as a transparent proxy and configure it to listen on a designated port (e.g., 8081).
	- Configure iptables on the Raspberry Pi to redirect all traffic destined for port 443 to the proxy's listening port:
		- `sudo iptables -t nat -A PREROUTING -i wlan0 -p tcp --dport 443 -j REDIRECT --to-port 8080`
3. **Connect Target Device:**
	- Provision the Doorbell to connect to the rogue access point's SSID, or perform other methods (e.g., ARP cache poisoning) to connect the doorbell to the rogue access point. and observe the plaintext JSON UDP broadcasts containing the device ID and SID.
4. **Intercept & Modify:** Capture the response payload from the mobile application (which advertises the local IP and port `16685`).
5. **Exploit Race Condition:** Substitute the legitimate client's destination IP address with an attacker-controlled IP address within the JSON payload, and transmit it to the doorbell.
6. **Stream Hijacking:** Bind a local listener to port `16685` and pipe the incoming stream into a media player to view the unauthorized surveillance feed (e.g., `nc -u -l 16685 | ffplay -f h264 -`).

<img width="941" height="53" alt="image" src="https://github.com/user-attachments/assets/4cacdd14-7106-4263-8b5c-b9953f4ee5f1" />

<img width="886" height="82" alt="image" src="https://github.com/user-attachments/assets/a71cfaa2-2f12-48fd-9ec0-069e616c9b47" />


## Mitigation
Authenticate peers, bind destination selection to authenticated session state, use authenticated encryption for signaling and media, enforce freshness, and reject unauthenticated endpoint changes. Regression-test unexpected destination requests and duplicate signaling.

