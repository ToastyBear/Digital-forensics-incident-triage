# Case Study 03: Forensic Acquisition Standards & Payload De-obfuscation

## 1. Objective

Establish repeatable, court-defensible evidence acquisition and validation procedures aligned with **ISO/IEC 27037**, **ISO/IEC 27041**, and **ISO/IEC 27042**, paired with command-line payload de-obfuscation techniques (`xortool`, `strings`, `base64`) to analyse encoded scripts and binaries recovered during incident triage.

---

## 2. Evidence Handling & Validation Pipeline

```mermaid
flowchart TD
    ASSESS["1. Live vs. Dead Triage Assessment - Order of Volatility & Encryption Check"] --> IMAGE["2. Bit-Stream Acquisition - Live RAM & Read-Only Disk Image"]
    IMAGE --> HASH1["3. Master Image Hashing - Generate SHA-256 Digest"]
    HASH1 --> CLONE["4. Create Working Copy - Verify Matching SHA-256 Hash"]
    CLONE --> DECODE["5. Static Payload Analysis - De-obfuscate XOR/Base64 Artifacts"]
```

---

## 3. International Standards & Acquisition Controls

| Standard / Control Area | Guideline Reference | Practical Implementation in Lab & Triage Workflows |
| :--- | :--- | :--- |
| **Evidence Identification & Collection** | **ISO/IEC 27037** | Prioritised volatile data (running processes, network sockets, RAM) before non-volatile storage; documented live acquisition procedures when full-disk encryption (`BitLocker`/`LUKS`) is active |
| **Method & Tool Assurance** | **ISO/IEC 27041** | Validated imaging and parsing tools against known control images before case analysis to confirm repeatability and absence of tool-induced alteration |
| **Analysis & Interpretation** | **ISO/IEC 27042** | Maintained separation between factual observations (hashes, timestamps, decoded strings) and analytical conclusions; documented alternative benign hypotheses |
| **Chain of Custody & Integrity** | Cryptographic Hashing (`SHA-256`) | Computed `sha256sum` digests immediately upon acquisition, stored master images read-only, and verified identical hashes on working copies before analysis |

---

## 4. Static Payload De-obfuscation Techniques

* **XOR Key Detection & Decoding (`xortool`):** Analysed suspected single-byte and multi-byte XOR-obfuscated payloads using character frequency analysis (`xortool`) to recover hidden C2 URLs, file paths, and configuration strings.

* **String & Encoding Triage (`strings`, `base64`, `xxd`):** Extracted ASCII/Unicode strings and decoded nested Base64/hex wrappers from suspicious scripts prior to sandbox execution, safely identifying hardcoded indicators without detonating live malware.
