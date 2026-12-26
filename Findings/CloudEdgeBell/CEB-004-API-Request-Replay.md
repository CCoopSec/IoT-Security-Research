# CEB-004 — Insufficient API Request Freshness / Replay Protection

| Field | Details |
|---|---|
| Research ID | CEB-004 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Weakness | [CWE-294](https://cwe.mitre.org/data/definitions/294.html) |


## Summary
The CloudEdge API utilizes custom Hash-Based Message Authentication Code (HMAC) headers (X-Ca-Key, X-Ca-Nonce, X-Ca-Timestamp) for physical alerts. However, the backend infrastructure fails to strictly validate timestamp freshness and nonce uniqueness. Furthermore, API access control relies entirely on static hardware identifiers (UUIDs), which could present the case for an IDOR vulnerability (testing is out of scope as I do not own another device/account).


## Impact 
The failure to validate HMAC freshness/uniqueness allows an attacker to capture and arbitrarily replay valid API requests without error, manipulating device states and executing localized Denial of Service (DoS) conditions (such as battery draining or notification harassment). Building off of the IDOR theory, by modifying the static UUID within a replayed payload, an attacker can execute an attack successfully triggering states on devices belonging to different accounts.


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
4. **Capture and Execute Replay:** Utilize the proxy repeater module to capture and send the exact captured request to the server at a later time.
5. **Observation:** The backend server will accept the replayed request and execute the action, confirming the failure to validate the timestamp or nonce uniqueness.

<img width="941" height="302" alt="image" src="https://github.com/user-attachments/assets/db6eed77-b01a-4688-bc0d-d68d45e7fa51" />

<img width="941" height="103" alt="image" src="https://github.com/user-attachments/assets/d2041bc5-5b81-4990-b40a-ebf2191ebd5f" />


## Mitigation
Authenticate security-sensitive fields; enforce bounded freshness, nonce uniqueness or secure idempotency as appropriate. Bind each operation to its authenticated principal and target independently. Preserve legitimate retry behavior without unintended state changes.

Also, divert authorization away from static UUIDs by implementing robust Role-Based Access Control (RBAC) tied to active, authenticated session tokens.


## Limitations
No verified IDOR.
