# 🛡️ Project Ironclad — Enterprise Blue Team, SOC & Security Operations

An end-to-end enterprise security architecture, infrastructure hardening, SOC automation, offensive security, and digital forensics portfolio showcasing practical defense, attack simulation, and incident investigation capabilities.

**Author / Contributor:** Yaqub Babayev

---

## 🧠 Core Capabilities by Domain

### 1. SOC Operations, SIEM, XDR & Detection Engineering
* **SIEM & Log Telemetry:** Deploying, tuning, and querying **Splunk Enterprise** and **IBM QRadar** across Windows Event Logs, **Sysmon**, NetFlow, WAF, Mail, XDR, and Honeypot data sources.
* **Endpoint Protection & XDR:** Configuring **Bitdefender GravityZone XDR** policies (`Server_MaxProtection`, `Workstation_MaxProtection`), USB Device Control rules, risk monitoring, and centralized log forwarding.
* **Detection-as-Code & SOAR:** Managing version-controlled SPL and AQL detection rules in Git with automated deployment/sync scripts and **GitHub Actions**, integrating **OpenCTI**, **MISP**, AbuseIPDB, and AlienVault OTX into automated enforcement workflows, and automating ticket creation in **ManageEngine ServiceDesk Plus** alongside Telegram alerting.
* **Deception & Threat Hunting:** Running **T-Pot** honeypots with endpoint masking, automated IP blocking, Active Directory canary accounts, and cross-source log correlation.

### 2. Infrastructure Hardening & Cloud/Network Security
* **Active Directory & Windows Hardening:** Administering **Active Directory** (`blueguard.local`), domain replication, **SCCM** software lifecycle management, **AppLocker**, **BitLocker**, **AD CS** PKI, SMB/LDAP signing, NTLMv2 enforcement, `RunAsPPL`, WDigest hardening, and disaster recovery / System State backups with **AWS S3 Object Lock** and **KMS**.
* **Web, API & Mail Hardening:** Deploying containerized stacks (`Nginx`, `FastAPI`, `PostgreSQL 17`) with network segmentation, **Trivy** image scanning, **WireGuard VPN** with 2FA/MFA, **Sucuri WAF** rules, and hardened **Postfix / iRedMail** mail servers (TLS, SPF, DKIM, DMARC, MTA-STS, TLS-RPT, BIMI).
* **Linux & Cloud Environments:** Managing Ubuntu/Linux servers (including AWS EC2, GCP, and cloud VPS instances), virtualization labs, and security baselines.

### 3. Offensive Security & Penetration Testing
* **Web Application & Server Penetration Testing:** Identifying web and backend API vulnerabilities, performing directory/service enumeration, and executing post-exploitation and lateral movement / pivoting from compromised web services onto internal **Windows** hosts.
* **Mobile Application Security Testing:** Assessing Android applications (`.apk`), backend APIs, admin interfaces, and application logic (including mobile application assessment workflows such as **Bingo**).
* **Offensive Tooling:** Practical use of Kali Linux, PowerShell, Metasploit, Hydra, Gobuster, and network/traffic analysis tooling.

### 4. Digital Forensics & Incident Response (DFIR)
* **RAM & Disk Forensics:** Acquiring and analyzing volatile memory (**RAM dumps**) and **disk images** to uncover active processes, artifacts, persistence mechanisms, and timeline evidence.
* **Mobile & Cloud Forensics:** Investigating **mobile device** artifacts and **cloud service** logs/data to reconstruct intrusion chains, access patterns, and data exposure.
* **Incident Reporting:** Structured root-cause analysis, IOC extraction, evidence documentation, and technical incident reporting.
