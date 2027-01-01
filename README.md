<div align="center">
<h1>Katakam Likith Kumar</h1>

**Security Operations · OSINT · Governance, Risk & Compliance**

**Hyderabad, India** &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/likithkumarkatakam/) &nbsp; · &nbsp; [All repositories](https://github.com/pchackmetry?tab=repositories)

</div>

I’m an Information Security graduate seeking **entry-level roles in security operations, OSINT and GRC**. In my Windows labs, I investigate which user and process triggered an alert. In my risk assessments, I document what could go wrong, which controls could reduce the risk and who owns the follow-up.

[Research and achievements](#research-and-achievements) · [Selected projects](#selected-projects) · [Certifications](#selected-certifications)

## Featured investigation · PowerShell in Splunk

**Was this routine administration or activity worth escalating?** My SPL query flags PowerShell launches using Sysmon process creation events (Event ID 1). The investigation starts with the account, parent process and command line, then checks related file and network activity.

The lab report leaves the verdict open. The event confirms that PowerShell ran. Determining intent requires more context about the user’s actions.

[Detection query](https://github.com/pchackmetry/splunk-security-validator/blob/main/queries/powershell_detection.md) &nbsp; → &nbsp; [Triage playbook](https://github.com/pchackmetry/splunk-security-validator/blob/main/docs/investigation_playbook.md) &nbsp; → &nbsp; [Investigation report](https://github.com/pchackmetry/splunk-security-validator/blob/main/reports/powershell_investigation.md)

## Research and achievements

**[Flow-Based Traffic Analysis for Honeypot-Driven Threat Intelligence](https://www.linkedin.com/in/likithkumarkatakam/details/publications/)**  
I presented this paper at the 4th International Conference on Cybersecurity and Generative Artificial Intelligence (CYBERGENAI 2026) at SRM Institute of Science and Technology, Ramapuram, Chennai, on 13 March 2026. The paper explores how network traffic flows captured by honeypots can inform threat intelligence.

| Year | Recognition |
| --- | --- |
| 2026 | **Great AppSec Hackathon** — Shortlisted for the final Capture the Flag (CTF) round. |
| Sep 2024 | **NASA** — Hall of Fame recognition. |
| May 2024 | **Security BSides Bangalore** — Named to the CSAM Winners 2023 Wall of Fame for community cybersecurity awareness work. |

[View honors and awards on LinkedIn](https://www.linkedin.com/in/likithkumarkatakam/details/honors/)

## Open-source intelligence (OSINT)

During my Cyber Lab internship with Women Safety Wing Telangana, I used public sources to support supervised case documentation. My public portfolio uses separate examples.

- **[India Cyber Events](https://github.com/pchackmetry/india-cyber-events-osint)** — A Python pipeline that screens public cybersecurity event listings, tracks previous alerts and sends updates through Telegram.
- **[Digital arrest scams in India](https://github.com/pchackmetry/india-cyber-events-osint#research-sample)** — A comparison of two Ministry of Home Affairs replies that explains why blocked account totals cannot establish how many scams occurred. [View the research template](https://github.com/pchackmetry/india-cyber-events-osint#brief-template).

## Selected projects

| Project | What I worked on |
| :--- | :--- |
| [Windows Decoy File SOC Detector](https://github.com/pchackmetry/windows-decoy-file-soc-detector) | Used Windows auditing, Sysmon and Python to trace access to a decoy file back to a user and process. |
| [GRC case studies](https://github.com/pchackmetry/GRC-Projects) | Scored risks for a fictional healthcare SaaS provider, recommended controls and tracked remediation owners. The portfolio also covers SOC 2 readiness and CIS Controls. |
| Wazuh and Suricata home lab | Integrated Suricata alerts with Windows logs in Wazuh and configured vulnerability detection on Windows Server 2022. Published troubleshooting notes on the integration. |

**AI projects** &nbsp; [AuditMate AI](https://github.com/pchackmetry/auditmate-ai) for small business audit readiness · [AI Cyber Risk Platform](https://github.com/pchackmetry/ai-cyber-risk-platform) for risk assessment

## Experience and education

**ITES Trainer · Nirmaan Organization**  
Hyderabad · October 2026–present

**Cyber Lab Intern · Women Safety Wing Telangana**  
Hyderabad · June 2025

**Chandigarh University** · Information Security, Class of 2026

## Selected certifications

- **ISO/IEC 27001:2022 Information Security Associate** · SkillFront, August 2026
- **GRC Fundamentals** · CyberExam, July 2026
