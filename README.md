<img width="960" height="504" alt="Screenshot 2026-07-18 015852" src="https://github.com/user-attachments/assets/51b1f974-504a-498a-9288-1d5a2e533c0d" />
<img width="960" height="504" alt="Screenshot 2026-07-18 015831" src="https://github.com/user-attachments/assets/329c2e80-e3a8-47af-bd94-af187d7bedd1" />
<img width="960" height="504" alt="Screenshot 2026-07-18 012033" src="https://github.com/user-attachments/assets/7035b313-0c14-4341-8f02-d85cb60ce57d" />
<img width="960" height="504" alt="Screenshot 2026-07-18 012014" src="https://github.com/user-attachments/assets/82e5b7c5-40f6-43bf-a5de-0d60481d4c4d" />

# Network-Vulnerability-Scanning
A comprehensive network vulnerability scanning and analysis project using *Nmap* and *Nessus*. This project was developed to identify security weaknesses, out-of-date software, and misconfigurations in a controlled staging environment, ultimately delivering a prioritized patch list.
---
## Overview
This repository contains the documentation and findings for a network vulnerability assessment exercise. The goal was to run comprehensive vulnerability scans against a deliberately vulnerable staging server (Manresa Real Estate), identify risks, and grade the vulnerabilities by their CVSS severity scores to create an actionable remediation plan.
## Tech Stack
*   *Nmap*: Open-source network scanner used for initial port discovery and service enumeration.
*   *Nessus*: Industry-standard vulnerability scanner used to detect outdated software, misconfigurations, and known CVEs.
##  Key Components
### 1. Network Discovery
Configured and executed Nmap scans to map the attack surface of the target staging server, identifying open ports and running services before launching targeted vulnerability scans.
### 2. Vulnerability Assessment
Executed a comprehensive scan using Nessus.
*   *Target*: Localhost / Staging server.
*   *Findings*: Identified 26 total vulnerabilities across various severity levels, ranging from informational alerts to actionable security risks.
##  Prioritized Patch List
The following table summarizes the key vulnerabilities identified, prioritized by their CVSS severity scores for immediate remediation:

| Severity | Vulnerability Name | CVSS | Recommended Action |
| :--- | :--- | :--- | :--- |
| *Medium* | JQuery 1.2 < 3.5.0 Multiple XSS | 6.1 | Upgrade JQuery to version 3.5.0 or later. |

##  Troubleshooting & Challenges
During the execution of this vulnerability assessment, I encountered several technical hurdles. Below are the challenges I faced and the steps I took to resolve them:
### 1. Nessus Promotional Overlay
*   *Problem*: Post-scan, the interface displayed a promotional banner for "Nessus Essentials Plus" that obscured the vulnerability results and dashboard.
*   *Resolution*: I located and selected the "I'm not interested in upgrading" link on the right-hand side of the banner to dismiss the overlay and return to the scan results dashboard.
### 2. Navigating and Prioritizing Findings
*   *Problem*: The initial scan report presented 26 vulnerabilities, making it difficult to determine which ones to address first for the "prioritized patch list."
*   *Resolution: I navigated to the **Vulnerabilities* tab and reviewed individual plugin details. By focusing on the *CVSS v3 Base Score* and the provided *Solution* field for each finding, I was able to categorize the risks and create a structured, prioritized remediation table.
### 3. Understanding Vulnerability Context
*   *Problem*: Some vulnerabilities, such as the JQuery XSS finding, were highly technical and required clarification on why they were categorized as "Medium" risk.
*   *Resolution: I clicked into the specific plugin details to read the **Description* and *See Also* links provided by Tenable. This allowed me to understand the specific risk (Cross-Site Scripting) and confirm the correct remediation (upgrading the library) before adding it to my final report.
## Conclusion
The vulnerability scanning and prioritization workflow is fully functional. This project serves as a practical demonstration of how security analysts discover, analyze, and prioritize network vulnerabilities to secure enterprise environments.
---
Developed for Internship Task 3.
