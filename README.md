## 1. Project Overview

This project documents a Digital Forensics and Incident Response (DFIR) investigation involving a malware detection on a Windows 10 endpoint monitored by Microsoft Defender.
The investigation focuses on a suspicious executable named `keygen.exe`, detected as:

**HackTool:Win32/BruteForce!AMTB**

The executable was found in the administrator user's Videos directory on the endpoint identified as `MTS-ContractorPC1`.
The investigation aims to validate the security alert, examine the suspicious executable, reconstruct its process execution chain, review available threat intelligence, and assess potential security implications.
This case study demonstrates practical SOC investigation techniques, endpoint threat analysis, evidence correlation, and incident response documentation.

## 2. Case Information

| Attribute | Details |
|---|---|
| Case ID | 1333 |
| Microsoft Defender Incident ID | 2602 |
| Endpoint | MTS-ContractorPC1 |
| Operating System | Windows 10 |
| User Account | MTS-CONTRACTORP\administrator |
| Threat Name | HackTool:Win32/BruteForce!AMTB |
| Detected File | keygen.exe |
| File Location | C:\Users\administrator\Videos\NL\keygen.exe |
| Device Risk | High |
| Alert Status | New / Detected |
| Investigation Status | In Progress |

## 3. Investigation Objectives

The investigation aims to:
- Validate the Microsoft Defender malware detection.
- Examine the suspicious executable and its file characteristics.
- Reconstruct the process execution chain.
- Enrich the investigation using VirusTotal.
- Assess potential credential attacks and other suspicious activities.
- Identify gaps and limitations in the available forensic evidence.
- Recommend appropriate containment, eradication, and recovery actions.

## 4. Incident Timeline

The following timeline was reconstructed from the available Microsoft Defender screenshots.
| Date and Time | Event |
|---|---|
| November 9, 2026 – 11:14:45 PM | File creation recorded |
| November 9, 2026 – 11:15:30 PM | File execution and Defender detection observed |

*Note: Times are reproduced from the submitted Defender screenshots. The timezone should be confirmed before correlating with other telemetry sources.*

## 5. Key Technical Evidence

| Evidence | Value |
|---|---|
| File Name | keygen.exe |
| SHA-256 | `9bb33cd4b853b4272e5fa09142d5aaeb7f72e496f825f194f3102360863b392c` |
| SHA-1 | `fe2e3da168d57cccbde87cc14e1c69e31ca36de6` |
| File Size | 562.69 KB |
| Digital Signature | Unsigned |
| VirusTotal Result | 18/65 detections |
| Threat Classification | HackTool:Win32/BruteForce!AMTB |

## 6. Investigation Methodology

The investigation followed an evidence-driven DFIR workflow.

### 6.1 Alert Analysis

Reviewed the Microsoft Defender detection, including:

- Threat classification.
- Device risk level.
- Affected endpoint and user account.
- Alert status.
- Associated case and incident identifiers.

### 6.2 File Analysis

Examined the suspicious executable using available file information:

- File name and location.
- SHA-256 and SHA-1 hashes.
- Digital signature status.
- File size.
- VirusTotal detection results.

### 6.3 Process Investigation

Reviewed the process execution hierarchy associated with the suspicious executable.

**Observed process lineage:**

```text
userinit.exe
    └── explorer.exe
          └── keygen.exe (PID 8180)
                ├── cmd.exe (PID 2236)
                │     └── Command: cmd.exe /c pause
                └── conhost.exe
```

The observed process relationships confirm that the executable ran under the administrator user's session and created child processes.

The available evidence does not establish the full functionality of the executable or successful execution of any credential attack.

### 6.4 Threat Intelligence Enrichment

VirusTotal was used to assess the file's reputation.

The submitted screenshot showed 18 detections out of 65 antivirus engines.

The file was also identified as unsigned.

These findings support treating the executable as suspicious, but reputation results alone do not establish successful malicious activity.

### 6.5 Behavioral Analysis

Microsoft Defender Deep Analysis reported:

- No behaviors identified.
- No dropped files identified.
- No network communications identified.

These results are limited to the submitted sample analysis and do not establish that the endpoint experienced no additional activity.

### 6.6 Impact Assessment

The investigation considered potential:

- Credential compromise.
- Unauthorized administrator activity.
- Persistence mechanisms.
- Suspicious network communications.
- Additional malware execution.
- Data exfiltration.

These activities remain unconfirmed based on the evidence currently available.

## 7. Key Findings

The investigation established the following:

1. Microsoft Defender detected a BruteForce hacktool associated with `keygen.exe`.
2. The executable was present in the administrator user's Videos directory.
3. The file was unsigned and had 18/65 VirusTotal detections.
4. The process tree showed execution through `explorer.exe`, with child processes including `cmd.exe` and `conhost.exe`.
5. The endpoint was assigned a High device risk level.
6. Defender Deep Analysis did not report behaviors, dropped files, or network communications in its analysis result.

### Confirmed vs. Unconfirmed Findings

| Confirmed | Not Established |
|---|---|
| Defender malware detection | Successful password cracking |
| Suspicious executable execution | Credential compromise |
| Administrator account context | Persistence |
| Child-process creation | Data exfiltration |
| High device risk | Identity of the person responsible |
| VirusTotal detections | Complete scope of network activity |

## 8. Incident Response Recommendations

The following actions are recommended to complete the investigation:

1. **Verify remediation:** Review Microsoft Defender Action Center history for quarantine, removal, blocking, and action success or failure.
2. **Containment:** If the endpoint remains exposed, follow organizational procedures for device isolation.
3. **Full endpoint scan:** Perform a full Microsoft Defender scan.
4. **Account investigation:** Review administrator logons, failed authentication attempts, and privilege-related events.
5. **Persistence investigation:** Examine scheduled tasks, services, startup entries, and registry Run keys.
6. **Network investigation:** Review DNS queries and outbound network connections around the execution window.
7. **Incident documentation:** Ensure Case ID 1333 and Microsoft Defender Incident ID 2602 are consistently referenced.
8. **Final reporting:** Record confirmed containment, eradication, and recovery outcomes.

## 9. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Defender for Endpoint | Endpoint detection and incident investigation |
| Microsoft Defender Security Portal | Alert analysis and device investigation |
| VirusTotal | File reputation and threat intelligence enrichment |
| Windows 10 | Endpoint operating system under investigation |
| DFIR Methodology | Evidence collection, analysis, and reporting |

## 10. Investigation Workflow

```text
Microsoft Defender Alert
          |
          v
     Alert Validation
          |
          v
      File Analysis
          |
          v
    Process Investigation
          |
          v
  Threat Intelligence Review
          |
          v
     Impact Assessment
          |
          v
  Containment & Remediation
          |
          v
     Incident Closure
```

## 11. Repository Structure

```text
dfir-bruteforce-hacktool-investigation/
│
├── README.md
│
├── reports/
│   └── incident-report.md
│
├── evidence/
│   ├── defender-alert/
│   ├── process-tree/
│   ├── file-analysis/
│   └── virustotal/
│
└── documentation/
    ├── investigation-timeline.md
    └── remediation-checklist.md
```

Evidence folders should contain sanitized screenshots and investigation artifacts only. Do not upload confidential organizational information, personal data, credentials, or actual malware samples.

## 12. Investigation Status

**Status: Investigation in Progress**

The initial alert validation, file analysis, process investigation, and threat intelligence enrichment have been documented.

Further investigation is required to:

- Review administrator authentication activity.
- Investigate potential persistence mechanisms.
- Examine endpoint network telemetry.
- Verify containment and remediation through Microsoft Defender Action Center.
- Complete the impact assessment and final incident report.

The investigation will be considered complete once the outstanding evidence reviews and response verification activities have been documented.

## 13. Learning Outcomes

This investigation demonstrates practical experience in:

- Microsoft Defender alert triage.
- Endpoint threat investigation.
- Process tree analysis.
- File hash analysis and threat intelligence enrichment.
- Evidence-based incident assessment.
- Incident response recommendations.
- DFIR documentation and reporting.

## 14. Disclaimer

This case study is intended for educational and professional portfolio purposes.
Findings are based on the available Microsoft Defender screenshots and associated investigation evidence. The presence of a malware detection does not automatically establish a successful system compromise.
All conclusions are limited to the evidence reviewed, and unverified findings are explicitly identified.

---

**Project Category:** Digital Forensics and Incident Response (DFIR)  
**Investigation Focus:** Endpoint Malware Investigation  
**Platform:** Microsoft Defender / Windows 10  
**Case ID:** 1333  
**Microsoft Defender Incident ID:** 2602  
**Status:** Investigation in Progress
