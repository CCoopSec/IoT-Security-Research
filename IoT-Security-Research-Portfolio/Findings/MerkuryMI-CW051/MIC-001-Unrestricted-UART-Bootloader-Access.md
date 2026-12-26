# MIC-001 — Unrestricted UART Bootloader Access and Privileged Initialization

| Field | Details |
|---|---|
| Research ID | MIC-001 |
| Researcher | Chase Cooper |
| Vendor | Merkury Innovations |
| Product | Merkury MI-CW051 IP Camera |
| Tested firmware | 3.0.0.086 |
| Product reference | [Product information](https://support.merkurysmart.com/hc/en-us/sections/15793498596507-CW051-Indoor-Smart-Camera) |
| CVE status | Not assigned; submitted |
| Weaknesses | [CWE-306](https://cwe.mitre.org/data/definitions/306.html) ; [CWE-1191](https://cwe.mitre.org/data/definitions/1191.html) |


## Summary
The Merkury MI-CW051 IP Camera exposes active diagnostic hardware interfaces (UART) and unprotected SPI flash memory traces on its PCB. Due to a lack of physical obfuscation and hardware-level anti-tamper mechanisms, an attacker with physical access can execute a timing-based fault injection attack against the SPI flash chip. This physical disruption targets U-Boot during the boot sequence, forcing a read error that interrupts the kernel load process. The bootloader bypasses normal access controls and bootdelay restrictions, dropping the attacker into an unrestricted U-Boot menu console.

The Merkury CW051 boot sequence contains a U-Boot environment with a bootdelay=1 configuration. Sending a keystroke during the boot delay interrupted the automatic startup and provided access to the bootloader menu console. The bootargs environment variable was subsequently modified to change the kernel initialization behavior. Appending init=/bin/sh caused the system to initialize a shell instead of its normal init process, resulting in privileged shell access.


## Impact
Dropping into the unrestricted U-Boot menu allows for total compromise of the host operating system. An attacker can persistently modify the `bootargs` environment variable (e.g., appending `init=/bin/sh`) to bypass standard initialization, install persistent backdoors in the startup scripts, or directly extract the entire firmware image over the serial connection.


## Reproduction (PoC)

**Prerequisites:**

- Merkury MI-CW051 IP Camera.
- Multi-protocol interface board (e.g., Bus Pirate 5) with compatible wires.

<img width="962" height="911" alt="image" src="https://github.com/user-attachments/assets/a22f78e8-9475-4108-8053-c9a06af2161b" />

**Steps:**

1. **PCB Enumeration:** Disassemble the camera chassis to expose the motherboard. Locate the active traces for the UART interface and the 8-pin ZBIT ZB25VQ64 SPI flash package. Identify the Data Out (DO) pin and the nearest Ground (GND) pin on the flash chip.
2. **Serial Connection:** Attach the Bus Pirate to the identified UART TX/RX pins. Set the baud rate to `115200` (8 data bits, no parity, 1 stop bit) and apply power to the camera to monitor the U-Boot initialization sequence.
3. **Bypass U-Boot:** Interrupt U-Boot during the 1 second boot delay by sending a keystroke and modify the `bootargs` environment variable to have init point to /bin/sh instead of /pepper/init. Then continue with the boot process to gain access to gain unrestricted shell access.


## Mitigations
- **Debug Port Disablement:** Permanently burn out or disable UART/JTAG interfaces in production hardware builds to prevent raw console access.
- **Hardware Hardening:** Transition from exposed-pin IC packages (e.g., SOIC-8) to Ball Grid Array (BGA) packaging, or apply opaque epoxy potting over the SoC and Flash memory to severely complicate physical fault injection.
- Restrict production diagnostic access, authenticate authorized maintenance sessions, protect bootloader configuration and enforce the intended signed boot policy. Ensure recovery remains possible without exposing a general-purpose privileged console.
