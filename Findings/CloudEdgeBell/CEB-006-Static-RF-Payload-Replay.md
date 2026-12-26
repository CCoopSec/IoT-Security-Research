# CEB-006 — Replayable Indoor-Chime RF Signaling

| Field | Details |
|---|---|
| Research ID | CEB-006 |
| Researcher | Chase Cooper |
| Vendor | Meari Technologies (reported attribution) |
| Product | CloudEdge Bell 24T |
| Tested firmware | 3.4.1.20230404 |
| Product reference | [Product information](https://cloudedge.app/bell-24t/) |
| CVE status | Not assigned; submitted |
| Candidate weakness | [CWE-294](https://cwe.mitre.org/data/definitions/294.html) |


## Summary
The CloudEdge Bell 24T relies on static RF identifiers for communication between the doorbell unit and the chime, lacking any rolling code or cryptographic implementation. An attacker using a software-defined radio (SDR) can capture and re-transmit these signals on demand. This vulnerability allows for unauthorized remote triggering of the indoor chime, as well as targeted signal jamming from a distance without requiring any physical interaction with either device.


## Impact
By exploiting the lack of signal variance, an attacker can completely compromise the availability and intended function of the doorbell's physical alerting mechanism.
- **Unauthorized Initiation:** Replaying the static payload allows an attacker to trigger the chime repeatedly at any time.
- **Denial of Service (Jamming):** By continuously transmitting a continuous carrier wave or flooding the specific operational frequencies with the static payload(433/868 MHz), an attacker can disable the chime receiver. This prevents legitimate doorbell presses from triggering the chime, masking the arrival of visitors or malicious actors.


## Reproduction (PoC)

**Technical Parameters:**
- **Frequencies:** 433 MHz & 868 MHz
- **Modulation:** Amplitude Shift Keying (ASK (OOK))
- **Line Encoding:** Pulse Width Modulation (PWM)
- **Symbol Time:** 1 ms
- **Symbol (Baud) Rate:** 1000 Baud (1/0.001 s)

**Necessities:**
- CloudEdge Bell 24T doorbell and paired indoor chime
- Software-Defined Radio (SDR) for RX
	- RTL-SDR Blog v4
- Software-Controlled Transceiver for TX
	- Yard Stick One
- Signal capture/analysis software
	- SDR#/SDR++, Inspectrum, Universal Radio Hacker (URH)
- Signal transmission software 
	- rfcat

**Steps:**
1. **Configure Environment -** Connect SDR to proper signal capture software (SDR#) and configure to utilize the technical parameters defined above.
2. **Capture Signal -** Manually press the CloudEdge Bell doorbell button to trigger a signal transmission, and save the raw I/Q data.
3. **Observation -**
	- Open the captured I/Q file in proper signal analysis software (URH) and configure the modulation, line encoding, and adjust the sample rate to properly capture the Baud rate.
	- Analyze the captured waveform.
	- *Determine packet anatomy:* preamble, sync word, payload, CRC/checksum, tail.

**Execute Replay:**
1. Use rfcat (written script or interactive python shell) with necessary technical parameters + packet anatomy to craft and send signals that replicate the doorbell's original transmitted signal.
2. The indoor chime will activate, verifying that the receiver accepted the replayed static payload as a legitimate button press.

<img width="953" height="296" alt="image" src="https://github.com/user-attachments/assets/d8bb94a9-e675-40ef-b997-dc1a7b1b8b71" />
- *Live Fast Fourier Transform (FFT) view of 433MHz (left) & 868MHz (right) signals sent from the smart doorbell. Analyzed using SDR# + RTL-SDR.*

<img width="985" height="713" alt="image" src="https://github.com/user-attachments/assets/f75e75ca-cd1e-415f-a813-21deec9a488f" />
<img width="957" height="798" alt="image" src="https://github.com/user-attachments/assets/9b985dac-60b3-4993-9ec4-b7d30debd109" />
- *Deeper look into intercepted smart doorbell RF signal using URH (top) for a time-domain waveform, and Inspectrum (bottom) for a frequency-domain spectrogram.*

<img width="982" height="440" alt="image" src="https://github.com/user-attachments/assets/e751827a-4595-4bae-bbda-2b59adfaa456" />
- *Detailed look into the static payload across 5 transmissions using URH.*


### Mitigation
- **Implement Rolling Codes:** The firmware should be updated to utilize a rolling code scheme or a cryptographic challenge-response protocol. Each doorbell press must generate a mathematically unique, single-use payload.
- **Time-Windowed Rejection:** The receiver (chime) must maintain a synchronized state with the transmitter and explicitly reject any previously used identifiers or payloads that fall outside an acceptable time window.

