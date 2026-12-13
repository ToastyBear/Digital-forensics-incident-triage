# Case Study 02: Network Configuration Artifacts & PCAP Traffic Triage

## 1. Investigation Objective

Combine host-based network configuration forensics in **Autopsy** with full-packet network traffic reconstruction in **NetworkMiner** (aligned with practical packet triage scenarios such as `case1.pcap`). The goal was to trace historical network interfaces on a suspect endpoint and reconstruct transferred files, cleartext credentials, and external command-and-control (C2) sessions from captured network traffic.

---

## 2. Host-to-Network Correlation Workflow

```mermaid
flowchart TD
    DISK["Host Disk Image (Autopsy)"] --> NET_REG["Extract Historical IP, DHCP Lease & DNS Cache Artifacts"]
    PCAP["Network Packet Capture (.pcap)"] --> NMINER["NetworkMiner & Wireshark Session Reconstruction"]

    NET_REG --> CORRELATE["Correlate Suspect Host IP/MAC with Captured Traffic Flows"]
    NMINER --> CORRELATE

    CORRELATE --> EXTRACT["Extract Cleartext Credentials, Transferred Files & C2 Domains"]
```

---

## 3. Host & Network Artifact Matrix

| Investigation Layer | Tool & Artifact Source | Data Extracted | Forensic Significance |
| :--- | :--- | :--- | :--- |
| **Interface & DHCP History** | **Autopsy** (`SYSTEM\ControlSet001\Services\Tcpip\Parameters\Interfaces`) | Historical static IP addresses, DHCP-assigned IPs, subnet masks, default gateways, and lease timestamps | Proved the suspect endpoint was connected to a specific internal subnet during the incident window |
| **Network Profiles & ARP/DNS** | **Autopsy** (`SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList`) | Connected network GUIDs, gateway MAC addresses, and cached DNS lookups | Verified external domain resolutions and lateral neighbour communications |
| **Session & Host Inventory** | **NetworkMiner** (`Hosts` & `Sessions` tabs) | Source/destination IP pairs, MAC vendors, OS fingerprinting, and open service ports | Identified rogue external endpoints communicating over non-standard ports |
| **File & Payload Extraction** | **NetworkMiner** (`Files` & `Images` tabs) | Reassembled HTTP, FTP, and SMB file transfers directly from raw packet streams | Recovered suspicious scripts and staged archives transferred during the capture window |
| **Cleartext Credential Audit** | **NetworkMiner** (`Credentials` & `Parameters` tabs) | Unencrypted HTTP POST form submissions, FTP logins, and cleartext protocol headers | Highlighted exposed credentials requiring immediate password rotation and protocol encryption |

---

## 4. Key Investigative Takeaways

* **Host + Network Triangulation:** Host registry artifacts alone confirm *what* network a machine joined, while `PCAP` inspection in **NetworkMiner** proves *what data left the host*—combining both provides complete incident scope.

* **Perimeter Hardening Feedback:** Extracted external IP addresses, domains, and file hashes were formatted into structured IoC tables for perimeter firewall blocking.
