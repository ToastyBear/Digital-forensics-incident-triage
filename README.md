# Digital Forensics & Incident Triage Casebook

## Overview

This repository documents practical **Digital Forensics and Incident Response (DFIR)** workflows, evidence handling procedures, and case investigations conducted across disk images, live system snapshots, and network packet captures (`PCAP`). 

All acquisition, validation, and analysis procedures align with international digital forensics standards (**ISO/IEC 27037**, **ISO/IEC 27041**, and **ISO/IEC 27042**) to preserve cryptographic integrity (`SHA-256`) and maintain defensible chain-of-custody documentation.

---

## Standard DFIR Investigation Workflow

```mermaid
flowchart TD
    TRIGGER["1. Incident Trigger - SIEM Alert, IDS Signature or Anomalous Host Behaviour"] --> CONTAIN["2. Containment & Volatile Triage - Network Isolation without Power-Off"]
    CONTAIN --> ACQUIRE["3. Evidence Acquisition - Live RAM/Disk Capture & Bit-Stream Imaging"]
    ACQUIRE --> HASH["4. Cryptographic Verification - SHA-256 Hashing & Chain of Custody"]
    HASH --> ANALYSE["5. Artifact & Packet Analysis - Autopsy Disk Triage & NetworkMiner PCAP"]
    ANALYSE --> REPORT["6. Reporting & Detection Feedback - Timeline Reconstruction & IoC Extraction"]
```

---

## Case Studies & Investigation Modules

| Case / Module | Focus Area | Tools & Standards |
| :--- | :--- | :--- |
| **[01 - Host Persistence & Registry Forensics]()** | Windows `Run` / `RunOnce` autorun keys, rogue services, scheduled tasks, and event log correlation | Autopsy, Windows Event Logs, Registry Explorer |
| **[02 - Network Configuration & PCAP Triage](./02-network-pcap-forensics/README.md)** | Extracting historical IP/DHCP/DNS artifacts from disk images and reconstructing file transfers/C2 traffic from `PCAP` captures | Autopsy, NetworkMiner, Wireshark |
| **[03 - Acquisition Standards & Payload Analysis](./03-acquisition-and-deobfuscation/README.md)** | Order-of-volatility imaging, full-disk encryption handling, `SHA-256` verification, and XOR/base64 payload decoding | ISO/IEC 27037/27041/27042, `xortool`, Linux CLI |

---

## Key DFIR Capabilities Demonstrated

* **Forensically Sound Acquisition:** Applied order-of-volatility principles for live desktop acquisition, documented full-disk encryption handling workflows, and verified working image copies via `SHA-256` cryptographic hashes.

* **Windows Host Artifact Triage:** Analysed disk images in **Autopsy** to uncover malware persistence (`HKLM\Software\Microsoft\Windows\CurrentVersion\Run`), reconstruct network interface histories, and correlate Windows Security/Application logs.

* **Network Traffic & Packet Reconstruction:** Inspected captured network traffic (`PCAP`) in **NetworkMiner** to extract transferred files, identify cleartext credential exposure, and trace external scanning/C2 infrastructure.

* **De-obfuscation & IoC Extraction:** Used CLI utilities (`xortool`, `strings`, `sha256sum`) to decode obfuscated payloads and produce actionable Indicators of Compromise (IoCs) for firewall and SIEM blocking.
