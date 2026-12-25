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

Data source and file listing
<img width="1718" height="920" alt="AUTO-02-case png" src="https://github.com/user-attachments/assets/3f2be375-5cc6-4a6d-849e-c5931d617e18" />

Ingest completion
<img width="1718" height="920" alt="AUTO-03-files png" src="https://github.com/user-attachments/assets/36f46164-cbfa-4b44-9af4-667c2f322255" />

Keyword search result
<img width="1718" height="920" alt="AUTO-04-search png" src="https://github.com/user-attachments/assets/0b136bea-2611-4706-9c68-10019938b393" />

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

Wireshark Packet Analysis
<img width="1718" height="920" alt="WS-02-packets png" src="https://github.com/user-attachments/assets/9259fc5c-fe1b-415e-af87-067662910eec" />

Wireshark DNS Filter
<img width="1718" height="920" alt="WS-03-dns png" src="https://github.com/user-attachments/assets/d51eb644-acab-458c-bc5d-2484e30a42a1" />

Wireshark Protocol Hierarchy
<img width="1718" height="920" alt="WS-04-protocols png" src="https://github.com/user-attachments/assets/9a1c877a-bce1-432a-9615-d11740f3cd2c" />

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

Volatility System Information
<img width="1718" height="920" alt="VOL-03-image-info" src="https://github.com/user-attachments/assets/8c89bb96-bd0d-44fe-acc2-64f951afc52f" />

Volatility Process Analysis
<img width="1718" height="920" alt="VOL-05-process-tree" src="https://github.com/user-attachments/assets/ac1ed93b-38b9-4fc8-b23e-4cc5e3aeb5db" />

Volatility Network Analysis
<img width="1718" height="920" alt="VOL-07-network-scan" src="https://github.com/user-attachments/assets/70ffd3d5-2669-4509-99be-18d5f0b7ef08" />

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

ALEAPP Execution
<img width="1718" height="920" alt="ALEAPP-10-Analysis-Execution" src="https://github.com/user-attachments/assets/79c0d0b6-c747-404f-9005-c4bbd7bb2f73" />

ALEAPP HTML Report
<img width="1718" height="920" alt="ALEAPP-12-Main-HTML-Report" src="https://github.com/user-attachments/assets/fd60110f-476a-4027-a2dd-1802bfdf0855" />

ALEAPP Report Verification
<img width="1718" height="920" alt="ALEAPP-17-Report-Verification-Match" src="https://github.com/user-attachments/assets/d1d22cc9-f4e9-476d-9fec-849c032b8180" />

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

YARA Rule
<img width="1718" height="920" alt="YARA-02-rule" src="https://github.com/user-attachments/assets/784fbe0d-6f4b-43d2-94f7-ae859227f3a4" />

YARA Positive Match
<img width="1718" height="920" alt="YARA-03-positive-match" src="https://github.com/user-attachments/assets/591d6e72-2dd4-4079-a1de-82474c312523" />

YARA Negative Match
<img width="1718" height="920" alt="YARA-04-negative-match" src="https://github.com/user-attachments/assets/daeb8bf5-3378-45ad-a013-55d439796f35" />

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
