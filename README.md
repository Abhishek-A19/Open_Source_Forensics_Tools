# Digital Forensics Toolkit Evaluation

A practical evaluation of five open-source digital forensics tools covering disk, network, memory, mobile, and malware analysis.

## Overview

This project focuses on exploring and evaluating five open-source tools used in digital forensics and investigation. Each tool was installed, configured, and tested in a controlled virtual lab environment using sample evidence and test datasets.

The objective was to understand how each tool processes different types of digital evidence, examine its outputs, document practical workflows, and identify its capabilities and limitations.

**Project Details**
- **Project:** Digital Forensics Toolkit Evaluation
- **Organization:** Cyber Secured India
- **Status:** Completed
- **Date:** October 2026
- **Environment:** VMware Virtual Machines (Windows 11 and Kali Linux)

## Objectives

- Explore five open-source digital forensics and investigation tools.
- Install and configure tools in a controlled lab environment.
- Perform practical analysis using sample datasets.
- Understand evidence handling and SHA-256 hash verification.
- Examine tool outputs and document investigation findings.
- Identify the capabilities and limitations of each tool.

## Tools Evaluated

| Tool | Category | Purpose |
|---|---|---|
| Autopsy | Disk Forensics | Examine files and supported disk evidence. |
| Wireshark | Network Forensics | Capture and analyze network packets and protocols. |
| Volatility 3 | Memory Forensics | Analyze memory images and recover system and process artifacts. |
| ALEAPP | Mobile Forensics | Extract and examine supported Android artifacts. |
| YARA | Malware Analysis | Identify files matching predefined textual or binary patterns. |

### 1. Autopsy – Disk Forensics

**Version:** 4.23.1

Evaluated Autopsy's basic forensic case management, file examination, ingest processing, and keyword-search capabilities.

**Practical Activities:**
- Created a forensic case and added sample evidence files.
- Compared original and working-copy SHA-256 hashes.
- Enabled ingest processing and Keyword Search.
- Examined file listings and search results.

**Key Findings:**
- Successfully identified all three sample text files.
- Located the predefined keyword `FORENSICS-DEMO-2026`.
- Completed ingest processing successfully.

**Screenshots:**

<!-- Add your Autopsy screenshots here -->

![Autopsy Case](images/autopsy/autopsy-case.png)
![Autopsy File Analysis](images/autopsy/autopsy-files.png)
![Autopsy Keyword Search](<img width="1718" height="920" alt="AUTO-04-search png" src="https://github.com/user-attachments/assets/0b136bea-2611-4706-9c68-10019938b393" />)

### 2. Wireshark – Network Forensics

**Version:** 4.6.9

Evaluated Wireshark's packet inspection and network traffic analysis capabilities using a sample packet capture.

**Practical Activities:**
- Preserved the original packet capture and created a working copy.
- Verified file integrity using SHA-256.
- Applied the DNS display filter.
- Examined Protocol Hierarchy and Endpoints statistics.

**Key Findings:**
- Examined a capture containing 131 packets.
- Identified six DNS packets using the `dns` display filter.
- Observed ARP, TCP, and DNS protocols.
- Examined DNS queries, responses, and endpoint statistics.

**Screenshots:**

<!-- Add your Wireshark screenshots here -->

![Wireshark Packet Analysis](images/wireshark/packet-analysis.png)
![Wireshark DNS Filter](images/wireshark/dns-filter.png)
![Wireshark Protocol Hierarchy](images/wireshark/protocol-hierarchy.png)

### 3. Volatility 3 – Memory Forensics

**Version:** 2.28.2

Evaluated Volatility 3 for analyzing a Windows memory image obtained from the MemLabs training challenge.

**Practical Activities:**
- Prepared the memory image for analysis.
- Verified evidence integrity using SHA-256.
- Retrieved operating system information using `windows.info`.
- Examined processes using `windows.pslist` and `windows.pstree`.
- Inspected process command-line arguments using `windows.cmdline`.
- Examined recoverable network artifacts using `windows.netscan`.

**Key Findings:**
- Retrieved Windows system information from the memory image.
- Examined process listings and process relationships.
- Reviewed available command-line and network artifacts.

**Screenshots:**

<!-- Add your Volatility 3 screenshots here -->

![Volatility System Information](images/volatility/system-info.png)
![Volatility Process Analysis](images/volatility/process-analysis.png)
![Volatility Network Analysis](images/volatility/network-analysis.png)

### 4. ALEAPP – Mobile Forensics

Evaluated Android Logs Events And Protobuf Parser (ALEAPP) using a sample Android SMS/MMS forensic test fixture.

**Practical Activities:**
- Installed and executed ALEAPP in Kali Linux.
- Preserved the original test fixture and created a working copy.
- Verified evidence integrity using SHA-256.
- Parsed supported Android SMS and MMS artifacts.
- Generated and reviewed HTML and TSV reports.

**Key Findings:**
- Successfully processed the selected Android test fixture.
- Generated HTML and TSV forensic reports.
- Examined SMS, MMS, combined message, and attachment records.
- Verified exported record counts against the generated report.

**Screenshots:**

<!-- Add your ALEAPP screenshots here -->

![ALEAPP Execution](images/aleapp/execution.png)
![ALEAPP HTML Report](images/aleapp/html-report.png)
![ALEAPP Report Verification](images/aleapp/report-verification.png)

### 5. YARA – Malware Analysis

Evaluated YARA's rule-based pattern-matching capabilities using controlled synthetic test files.

**Practical Activities:**
- Installed YARA in Kali Linux.
- Created a custom YARA rule.
- Prepared positive and negative test files.
- Scanned both files using the same rule.
- Recorded SHA-256 hashes and command outputs.

**Key Findings:**
- Successfully detected the predefined marker in the positive test file.
- Returned no rule match for the ordinary negative test file.
- Recorded scan outputs and file-integrity information.

**Screenshots:**

<!-- Add your YARA screenshots here -->

![YARA Rule](images/yara/yara-rule.png)
![YARA Positive Match](images/yara/positive-match.png)
![YARA Negative Match](images/yara/negative-match.png)

## Methodology

The practical evaluation followed a structured workflow:

1. **Tool Selection:** Identified five open-source tools covering different forensic categories.
2. **Installation:** Installed and configured the selected tools in virtual lab environments.
3. **Evidence Preparation:** Collected or created suitable sample datasets for each practical exercise.
4. **Evidence Preservation:** Maintained separate original-evidence and working-copy directories where applicable.
5. **Integrity Verification:** Used SHA-256 hashing to compare original evidence with working copies.
6. **Practical Analysis:** Executed tool-specific commands, filters, and analysis procedures.
7. **Result Examination:** Reviewed generated outputs, reports, and relevant artifacts.
8. **Documentation:** Recorded commands, screenshots, observations, findings, and limitations.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware |
| Windows VM | Windows 11 Pro x64 |
| Windows VM RAM | 8 GB |
| Windows VM CPU | 4 processors |
| Windows VM Storage | 80 GB |
| Windows Network | NAT |
| Linux VM | Kali Linux |
| Analysis Tools | Five open-source forensic utilities |

## Comparative Analysis

| Tool | Evidence Type | Primary Output |
|---|---|---|
| Autopsy | Disk / Files | File listings, keyword-search results, reports |
| Wireshark | Network | Packet details, protocol statistics, endpoints |
| Volatility 3 | Memory | System information, process listings, network artifacts |
| ALEAPP | Mobile | Parsed Android artifacts, HTML and TSV reports |
| YARA | Malware | Rule matches and no-match results |

**Comparison Summary**

Each tool serves a specialized forensic purpose. They are complementary rather than interchangeable. Combining their capabilities can help investigators examine different sources of digital evidence during an investigation.

## Limitations

- Testing was performed using selected sample datasets rather than large-scale real-world investigations.
- Autopsy testing focused on a small collection of text files rather than a complete forensic disk image.
- Wireshark analysis depended on the contents and completeness of the selected packet capture.
- Volatility 3 analysis was limited to the available memory image and supported artifacts.
- ALEAPP testing focused on selected Android SMS/MMS artifacts.
- YARA testing used synthetic text files and a simple custom rule, not actual malware samples.

The results demonstrate the tested capabilities under controlled conditions and should not be interpreted as a complete assessment of each tool.

## Learning Outcomes

Through this project, I developed practical familiarity with:

- Digital forensic investigation workflows.
- Evidence preservation and SHA-256 hash verification.
- Disk and file-system examination.
- Network packet and protocol analysis.
- Windows memory and process artifact analysis.
- Android application and system artifact parsing.
- Rule-based pattern matching with YARA.
- Command-line investigation and technical documentation.

## Conclusion

This project provided practical exposure to five open-source digital forensics tools across different investigation domains. Each tool demonstrated a specialized approach to examining digital evidence, processing artifacts, and generating investigation outputs.

The exercises strengthened my understanding of evidence handling, forensic analysis workflows, command execution, result interpretation, and the importance of documenting limitations.

The project also demonstrated that no single forensic tool can address every investigation requirement. Selecting the appropriate tool depends on the evidence type and investigative objective.

## References & Official Documentation

1. [Autopsy – Official Website](https://www.autopsy.com/)
2. [Wireshark – Official Documentation](https://www.wireshark.org/docs/)
3. [Volatility 3 – GitHub Repository](https://github.com/volatilityfoundation/volatility3)
4. [ALEAPP – GitHub Repository](https://github.com/abrignoni/ALEAPP)
5. [YARA – Official Documentation](https://yara.readthedocs.io/)

---

**Author:** A. Abhishek  
**Organization:** Cyber Secured India  
**Project Status:** Completed

*This project was conducted for educational and practical learning purposes in a controlled laboratory environment.*
