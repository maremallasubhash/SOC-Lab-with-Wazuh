🛡️ Enterprise SOC Lab using Wazuh SIEM
---

🔐 Enterprise Security Monitoring • Threat Detection • Threat Intelligence • SOAR Automation

---

📑 Table of Contents

- Project Overview
- Project Objectives
- SOC Architecture
- Technology Stack
- Project Structure
- Detection Modules
- Project Workflow
- Documentation
- Skills Demonstrated
- Future Enhancements
- Disclaimer
- Author

---

📖 Project Overview

This project demonstrates the implementation of a **complete Security Operations Center (SOC) laboratory** using **Wazuh SIEM** as the centralized monitoring platform.

The objective was to build an end-to-end SOC capable of monitoring endpoint activity, detecting cyber threats, correlating security events, integrating threat intelligence, and automating incident response using **n8n SOAR**.

The project combines multiple security technologies into one integrated environment, providing practical experience in detection engineering, security monitoring, log analysis, incident response, and security automation.

---

🎯 Project Objectives

- Deploy an Enterprise SIEM using Wazuh
- Monitor Linux endpoint activity
- Detect file integrity violations
- Detect network intrusions using Suricata IDS
- Detect malicious command execution
- Detect SSH brute-force attacks
- Integrate VirusTotal Threat Intelligence
- Detect phishing indicators
- Automate alert processing using n8n SOAR
- Deliver enriched alerts directly to Telegram

---

🏗️ SOC Architecture


                    ┌──────────────────────────────┐
                    │       Ubuntu Agent           │
                    │   (Monitored Endpoint)       │
                    └──────────────┬───────────────┘
                                   │
                            Wazuh Agent
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │       Wazuh Manager          │
                    └──────────────┬───────────────┘
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
        ▼                          ▼                          ▼
 File Integrity             Suricata IDS             Auditd Monitoring
 Monitoring

        ▼                          ▼                          ▼

 Vulnerability Detection    SSH Detection          Phishing Detection

                                   │
                                   ▼
                       VirusTotal Threat Intelligence

                                   │
                                   ▼
                             n8n SOAR Automation

                                   │
                                   ▼
                           Telegram Alert Notification


---

⚙️ Technology Stack

| Category | Technologies |
|----------|--------------|
| SIEM | Wazuh |
| Operating System | Ubuntu Server 22.04.5 |
| Endpoint | Ubuntu Agent |
| IDS | Suricata |
| Command Monitoring | Auditd |
| Threat Intelligence | VirusTotal API |
| SOAR | n8n |
| Containers | Docker, Docker Compose |
| Notifications | Telegram Bot API |
| Platform | WSL |

---

📂 Repository Structure

SOC-Lab-with-Wazuh
│
├── Setup
│   └── SOC-Lab-Setup.docx
│
├── Attacks
│   ├── 01-File-Integrity-Monitoring.docx
│   ├── 02-Network-Intrusion-Detection.docx
│   ├── 03-Vulnerability-Detection.docx
│   ├── 04-Malicious-Command-Detection.docx
│   ├── 05-SSH-Brute-Force-Detection.docx
│   ├── 06-VirusTotal-Integration.docx
│   └── 07-Phishing-Mail-Detection.docx
│
├── Automation
│   └── n8n-SOAR-Automation.docx
│
└── README.md

---

🚨 Detection Modules

| Module | Status |
|---------|:------:|
| SOC Infrastructure Setup | ✅ |
| File Integrity Monitoring | ✅ |
| Network Intrusion Detection (Suricata IDS) | ✅ |
| Vulnerability Detection | ✅ |
| Malicious Command Detection | ✅ |
| SSH Brute Force Detection | ✅ |
| Active Response | ✅ |
| VirusTotal Threat Intelligence | ✅ |
| Phishing Mail Detection | ✅ |
| n8n SOAR Automation | ✅ |

---

🔄 Project Workflow

SOC Infrastructure Setup
            │
            ▼
File Integrity Monitoring
            │
            ▼
Network Intrusion Detection
            │
            ▼
Vulnerability Detection
            │
            ▼
Malicious Command Detection
            │
            ▼
SSH Brute Force Detection
            │
            ▼
VirusTotal Integration
            │
            ▼
Phishing Detection
            │
            ▼
n8n SOAR Automation

📚 Documentation
---

🏗️ Setup

- SOC Lab Infrastructure Setup

🛡️ Detection Modules

- File Integrity Monitoring
- Network Intrusion Detection
- Vulnerability Detection
- Malicious Command Detection
- SSH Brute Force Detection
- VirusTotal Integration
- Phishing Mail Detection

 🤖 Automation

- n8n SOAR Integration
- VirusTotal Enrichment
- Telegram Alerting


Each document includes:

- Architecture
- Objective
- Configuration
- Commands Used
- Detection Logic
- Screenshots
- Proof of Concept
- SOC Analysis
- Troubleshooting
- Conclusion


💡 Security Capabilities Demonstrated

- SIEM Deployment
- Endpoint Monitoring
- File Integrity Monitoring
- Threat Detection
- Log Analysis
- Threat Intelligence Integration
- Incident Response
- Detection Engineering
- Active Response
- Security Automation (SOAR)


🛠 Skills Demonstrated

- Security Operations Center (SOC)
- Wazuh SIEM
- Detection Engineering
- Linux Administration
- Threat Hunting
- Incident Response
- Threat Intelligence
- Docker
- Network Security
- SOAR Automation
- MITRE ATT&CK Mapping

---

📈 Future Enhancements

- Microsoft Defender Integration
- Slack Notifications
- Microsoft Teams Notifications
- TheHive Integration
- MISP Threat Intelligence
- Sigma Rule Support
- YARA Rule Detection
- AI-based Alert Prioritization
- Automated Incident Ticket Creation

---

⚠️ Disclaimer

This project was developed for **educational purposes** inside a **controlled laboratory environment**.

All attack simulations were performed only on systems owned and configured for testing.

No production infrastructure or third-party systems were targeted.

Sensitive information such as API keys, passwords, and tokens has been removed or replaced with placeholders before publication.

---


⭐ If you found this project useful, consider giving it a Star!
