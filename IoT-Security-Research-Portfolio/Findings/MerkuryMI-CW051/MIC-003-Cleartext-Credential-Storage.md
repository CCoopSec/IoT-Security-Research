# MIC-003 — Cleartext Storage of Network Credentials and Device Private Key Material

| Field | Details |
|---|---|
| Research ID | MIC-003 |
| Researcher | Chase Cooper |
| Vendor | Merkury Innovations |
| Product | Merkury MI-CW051 IP Camera |
| Tested firmware | 3.0.0.086 |
| Product reference | [Product information](https://support.merkurysmart.com/hc/en-us/sections/15793498596507-CW051-Indoor-Smart-Camera) |
| CVE status | Not assigned; submitted |
| Candidate weakness | [CWE-312](https://cwe.mitre.org/data/definitions/312.html) |


## Summary
The Merkury MI-CW051 IP Camera exposes highly sensitive cryptographic materials and user network credentials within its writable JFFS2 filesystems. Physical memory dumping reveals a mTLS RSA private key, X.509 client certificates, and user Wi-Fi credentials saved in cleartext.


## Root Cause
The device lacks storage partition encryption at rest and fails to utilize a hardware secure enclave or Trusted Execution Environment (TEE). Secrets required for network authentication are maintained in a cleartext JSON structure on flash memory.


## Impact
An attacker who extracts these cryptographic assets can bypass implemented certificate pinning defenses completely. Because the X.509 certificates and private keys bind the camera to the Pepper IoT / Smart Home Ventures cloud infrastructure, an attacker can impersonate target hardware devices, forge backend requests, or silently intercept and decrypt HTTPS and MQTT telemetry traffic. Furthermore, extracting cleartext local wireless credentials compromises the security of the host Wi-Fi network.


## Reproduction (PoC)

**Prerequisites:**
- Merkury MI-CW051 IP Camera.
- Soldering station and Universal Programmer (e.g., XGecu T48).
- Reverse engineering & extraction suite (`binwalk`, `strings`, Ghidra).

**Steps:**
1. **Hardware Extraction:** Disassemble the camera chassis and desolder the 8MB SPI NOR Flash chip (ZBIT ZB25VQ64) from the PCB using hot air rework.
2. **Memory Dumping:** Insert the chip into the universal programmer, configure the software for the ZB25VQ64 parameters, and execute a sequential read to save the raw memory binary (`FW.bin`).
3. **Filesystem Extraction:** Run `binwalk -e FW.bin` to unpack all embedded partitions, including the writable JFFS2 volumes (`0x3B3000` and `0x3CFA7C`) and read-only SquashFS volumes (`0x1C3000` and `0x3DA000`).
4. **Partition Forensic Analysis (JFFS2 Cleartext Config):**
    - Navigate to the extracted `jffs2-root` or `jffs2-root-0` directory.
    - Open the JSON-formatted `config` file and extract the exposed plaintext key-value pairs: 
        - **Key 132 & 133:** Plaintext Wi-Fi SSID and Password.
        - **Key 134:** X.509 Client Certificate (Issued by Pepper IoT prod CA).
        - **Key 135:** 1024-bit RSA Private Key.

<img width="1048" height="155" alt="image" src="https://github.com/user-attachments/assets/f855c898-960b-4173-ba00-c42397c51fa2" />
<img width="1048" height="155" alt="image" src="https://github.com/user-attachments/assets/f63b692b-92df-4847-be93-0ca663dbd8fd" />


## Mitigations
Cryptographic keys should be generated dynamically or stored securely within hardware enclaves (TPM/TEE), while storage partitions containing sensitive configurations must be encrypted at rest.
1. **Eliminate Hardcoded Cryptographic Assets:** Remove static RSA private keys and certificates from vendor application source code. Devices should receive unique certificates provisioned during manufacturing or through secure automated enrollment mechanisms (e.g., EST/SCEP).
2. **Encrypted Storage Partitions:** Implement disk-level encryption (such as LUKS or encrypted MTD blocks) for all non-volatile memory partitions storing configuration files or sensitive tokens.
3. **Hardware Secure Enclaves / TPM:** Store device private keys within a hardware Root of Trust or secure enclave that prevents key extraction even when physical access and memory dumping occur.
