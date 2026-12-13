# Case Study 01: Windows Host Persistence, Registry & Application Log Forensics

## 1. Investigation Objective

Conduct post-incident forensic triage on Windows disk images and exported event logs using **Autopsy** and Windows diagnostic utilities (aligned with simulated investigation workflows such as *Case B4DM755* and Windows application forensics labs). The objective was to identify how an unauthorised payload achieved reboot persistence, reconstruct the execution timeline, and extract host-based Indicators of Compromise (IoCs).

---

## 2. Host Artifact Correlation Workflow

```mermaid
flowchart TD
    IMG["Verified Forensic Disk Image (SHA-256 Validated)"] --> REG["1. Registry Hive Triage - SOFTWARE & NTUSER.DAT Run Keys"]
    IMG --> EVT["2. Event Log Correlation - Security, System & Application .evtx"]
    IMG --> APP["3. Application & Execution Artifacts - Prefetch, LNK & Browser/App Logs"]

    REG --> TIMELINE["4. Unified Execution Timeline Reconstruction"]
    EVT --> TIMELINE
    APP --> TIMELINE

    TIMELINE --> IOC["5. Host IoC Extraction & Remediation Recommendations"]
```

---

## 3. Key Artifacts Examined & Findings

| Forensic Source | Registry Path / Log Location | Investigative Purpose | Key Findings & Indicators |
| :--- | :--- | :--- | :--- |
| **Machine Autorun Keys** | `HKLM\Software\Microsoft\Windows\CurrentVersion\Run` & `RunOnce` | Identify system-wide binaries configured to launch automatically at boot | Detected non-standard executable paths staged outside `Program Files` (e.g., user `AppData` / `Temp` directories) |
| **User Autorun Keys** | `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Run` | Uncover user-context persistence mechanisms that execute upon interactive logon | Correlated user-specific startup entries with specific compromised account SIDs |
| **Service & Task Persistence** | `SYSTEM` hive (`Services`) & `Security.evtx` (`EventCode=7045`, `4698`) | Detect rogue Windows services or scheduled tasks registered for privilege persistence | Isolated newly installed services with suspicious `ImagePath` parameters (`cmd.exe` / encoded PowerShell wrappers) |
| **Windows Security & System Logs** | `Security.evtx` (`4624`, `4625`, `4672`, `1102`) | Track authentication patterns, privilege escalation, and anti-forensic log clearing | Mapped logon types (`Type 3` network vs. `Type 10` RDP) to establish initial access timestamps and privilege elevation |
| **Windows Application Logs** | `Application.evtx` & third-party application audit logs | Reconstruct application crashes, service restarts, and software-level anomalies | Identified application fault events coinciding with payload injection and unauthorised process execution |

---

## 4. Analytical Methodology & Verification

* **Timeline Cross-Verification:** Cross-referenced registry `LastWrite` timestamps against `Security.evtx` logon events and file-system `MACE` (Modified, Accessed, Created, Entry Modified) timestamps in **Autopsy** to eliminate false positives from legitimate software updates.

* **Actionable Detection Output:** Documented exact registry paths, service names, and binary hashes so detection rules could be deployed into endpoint monitoring and SIEM alerting pipelines.
