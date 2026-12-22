<div align="center">

<img src="bannerv2.gif" width="800" alt="Cai Spice: Cybersecurity Analyst">

</div>

<br>

✴ **WGU B.S Cybersecurity ✴ Sentinel, KQL, Threat Hunting ✴ CompTIA Pentest+, CySA+, Security+, Network+ certified** ✴ 

<img src="divider.svg" alt="" width="100%">

## ⚔️ Projects

<a href="https://github.com/cai-spice/REPO-NAME">
  <img src="project-card-azure-honeypot.svg" alt="Project card: Wiped in 47 seconds. Azure honeypot incident response using Microsoft Defender, Microsoft Sentinel and KQL. Under 10 minutes to the first probe, about 5 days dwell time, 0 malware. Controlled honeypot with dummy data." width="100%">
</a>

![Incident Response](https://img.shields.io/badge/Incident_Response-8C1C2B?style=flat-square)
![Microsoft Defender](https://img.shields.io/badge/Microsoft_Defender-5B2A86?style=flat-square)
![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-5B2A86?style=flat-square)
![KQL](https://img.shields.io/badge/KQL-5B2A86?style=flat-square)
![Azure](https://img.shields.io/badge/Azure-5B2A86?style=flat-square)

I exposed a deliberately weakened Windows VM running MySQL to the internet for five days and investigated everything that hit it, using Microsoft Defender Advanced Hunting, a custom MySQL audit table and Azure flow logs. All data on the host was dummy data.

[**Read the Write-up →**](https://github.com/cai-spice/mysql-ransom-azure-honeypot ) · [**Full Incident Report →**](https://github.com/cai-spice/mysql-ransom-azure-honeypot/blob/main/IR-2026-1217-01.pdf)

<img src="divider.svg" alt="" width="100%">

<a href="[[LINK-TO-REPORT]](https://github.com/cai-spice/php2shell-threat-hunt)"> <img src="project-card-health-check(3).svg" alt="The Health Check That Wasn't: a web shell threat hunt using Microsoft Sentinel and KQL. 14 hunt steps, 13 ATT&CK techniques, 9 kill chain phases. Hypothesis confirmed." width="100%"> </a>

![Threat Hunting](https://img.shields.io/badge/Threat_Hunting-8C1C2B?style=flat-square) ![KQL](https://img.shields.io/badge/KQL-5B2A86?style=flat-square) ![Microsoft Defender](https://img.shields.io/badge/Microsoft_Defender-8C1C2B?style=flat-square) ![MITRE ATT&ck](https://img.shields.io/badge/MITRE_ATT%26CK-5B2A86?style=flat-square) ![Practice Lab](https://img.shields.io/badge/Practice_Lab-8C1C2B?style=flat-square)

This report is a solo threat hunt that was triggered by one auditd alert. An alert from the Apache web server indicated file writes to the webroot by *www-data* service, an account that should never write files outside of the Wordpress upload directory. Using Microsoft Defender and KQL, I traced the whole intrusion, from Nmap scanning and a PHP session.upload_progress exploit to a web shell named health-check.php. There's commands encoded by ROT13 and Base64, credential theft from wp-config.php, the attacker's failed attempt to turn off monitoring, cronjob persistence, and data exfiltration through the shell's own HTTP responses. The intrusion is mapped to 13 MITRE ATT&CK techniques. The attacker never escalated privileges above the unprivileged www-data account and no evidence pointed to lateral movement. The report ends with containment steps, IOCs, and lessons learned.

[Read the Report](https://github.com/cai-spice/php2shell-threat-hunt) → 

<img src="divider.svg" alt="" width="100%">

## 🕯️ Currently Learning 

✴ ![KQL](https://img.shields.io/badge/KQL-8C1C2B?style=flat-square)  Advanced KQL and detection engineering <br>
✴ ![CCNA](https://img.shields.io/badge/CCNA-8C1C2B?style=flat-square) Studying to take the Cisco Certified Network Associate certification <br>
✴ ![WGU Masters in Cybersecurity](https://img.shields.io/badge/WGU_Masters_Degree-8C1C2B?style=flat-square) Currently working on obtaining a master's degree in cybersecurity<br>

## 🐦‍⬛ Send a Raven

✴ 🌐 [caibytes.carrd.co](https://caibytes.carrd.co) <br>
✴ ✉️ [Email me](mailto:cai.spice06@gmail.com) <br>
✴ 👩‍💻 [LinkedIn](https://www.linkedin.com/in/cai-spice-/)
<!-- - 🔗 [[OTHER-LINK]](https://[OTHER-LINK]) -->

<div align="center">
  
<img src="divider.svg" alt="" width="100%">

<br>
<br>

*Keep it secret, keep it safe.*

</div>
