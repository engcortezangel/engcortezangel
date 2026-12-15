<h1 align="center">Hi, I'm Angel! 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&pause=1200&center=true&vCenter=true&width=750&lines=A+Women+in+Tech;NOC+Analyst+%7C+24%2F7+Fintech+Operations;180%2B+Servers+%C2%B7+100%2B+Systems+Monitored;PCI+DSS+%C2%B7+SOC+2+Compliance+Support;Targeting+Infrastructure+%2F+Systems+%2F+Network+%2F+SOC+Roles" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://linkedin.com"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>

---

## 👩🏻‍💻 About Me

NOC Analyst in a 24/7 fintech/EMI environment, administering 180+ Windows and Linux servers and monitoring 100+ infrastructure systems in rotational NOC/SOC shifts. I support incident response, patching, SSL management, and security controls, and I contributed to PCI DSS and SOC 2 Type 1 certifications. Computer Engineering graduate with Cisco networking training, targeting Infrastructure, Systems/Network Administration, NOC Engineer, or SOC Analyst roles.

---

## 🛠️ Tech Stack

**📊 Monitoring & Observability**

![PRTG](https://img.shields.io/badge/PRTG-F5A800?style=for-the-badge)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-CC2936?style=for-the-badge)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white)
![MRTG](https://img.shields.io/badge/MRTG-4B8BBE?style=for-the-badge)

**🌐 Networking**

![TCP/IP](https://img.shields.io/badge/TCP%2FIP-1F6FEB?style=for-the-badge)
![VLANs](https://img.shields.io/badge/VLANs-1F6FEB?style=for-the-badge)
![DNS](https://img.shields.io/badge/DNS-444?style=for-the-badge)
![DHCP](https://img.shields.io/badge/DHCP-444?style=for-the-badge)
![Routing/Switching](https://img.shields.io/badge/Routing_and_Switching-00A3E0?style=for-the-badge)

**🖥️ Systems & Infrastructure**

![VMware](https://img.shields.io/badge/VMware_vSphere_%2F_ESXi-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory_%2B_GPO-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![SSL](https://img.shields.io/badge/SSL_Certificate_Renewal-3C873A?style=for-the-badge)

**🔐 Security**

![Fortinet](https://img.shields.io/badge/Fortinet_Firewall-EE3124?style=for-the-badge&logo=fortinet&logoColor=white)
![ESET](https://img.shields.io/badge/ESET_Endpoint-0F9D58?style=for-the-badge)
![VPN](https://img.shields.io/badge/VPN_Configuration-6CC24A?style=for-the-badge)
![Access Control](https://img.shields.io/badge/Access_Control-555?style=for-the-badge)

**⚙️ Scripting & Tools**

<p>
  <img src="https://skillicons.dev/icons?i=py,powershell,bash,linux,windows,kali,grafana" />
</p>

**📋 IT Support & Operations**

![Google Workspace](https://img.shields.io/badge/Google_Workspace_Admin-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Change Management](https://img.shields.io/badge/Change_Management-555?style=for-the-badge)
![SLA](https://img.shields.io/badge/SLA_Management-555?style=for-the-badge)

---

## 🚀 Featured Infrastructure & Homelab Projects

### 🔹 [hardened-linux-monitoring-stack](https://github.com/your-username/hardened-linux-monitoring-stack)
Hardened Ubuntu Server with multi-host Zabbix monitoring and tested alerting.
- Disabled SSH password auth in favor of Ed25519 keys, verified lockout with a forced auth test
- Extended an under-sized LVM volume live, zero downtime
- Built a CPU-load alert, triggered it on purpose with `stress-ng`, confirmed fire + auto-recovery
- Ran a Lynis security audit, closed findings, documented before/after hardening score

**Tools:** Ubuntu, Zabbix, MariaDB, LVM, Lynis, rkhunter, auditd

### 🔹 [active-directory-domain-gpo](https://github.com/your-username/active-directory-domain-gpo)
Windows domain controller with enforced Group Policy, DNS, and DHCP.
- Promoted a server to a new AD forest, structured a dedicated OU for policy scoping
- Built and verified a screen-lock GPO two ways: registry check + live behavioral test
- Configured DHCP scope with exclusions, validated a real client lease end-to-end

**Tools:** Windows Server 2022, AD DS, GPMC, DNS, DHCP

### 🔹 [prometheus-grafana-observability](https://github.com/your-username/prometheus-grafana-observability)
Open-source alternative to PRTG/Datadog, built and debugged from scratch.
- Diagnosed a NAT-vs-loopback binding issue that silently broke remote access
- Caught and fixed a YAML config error using `promtool` validation before redeploying
- Imported and wired up a live Node Exporter Full dashboard in Grafana

**Tools:** Prometheus, Node Exporter, Grafana, systemd

### 🔹 [incident-response-runbooks](https://github.com/your-username/incident-response-runbooks)
Documented troubleshooting runbooks translating NOC incident patterns into repeatable procedures.
- Step-by-step diagnosis trees for connectivity, DNS, and service-availability incidents
- Escalation criteria mapped to SLA tiers

**Tools:** Markdown, Bash diagnostic scripts

## 💼 Experience

---

### Network Operations Center (NOC) Analyst | Infrastructure & Network Department

<details>
<summary><b>📡 Infrastructure & Network Monitoring</b></summary>

- Monitor **100+ infrastructure systems** in rotational NOC/SOC shifts
- Track uptime, bandwidth, latency, packet loss, and hardware status across ISP links, VPNs, firewalls, switches, routers, servers, and cloud services
- Use PRTG, Grafana, Zabbix, Datadog, and MRTG to detect degradation and operational anomalies early
- Verify production systems, transaction platforms, APIs, and scheduled jobs
</details>

<details>
<summary><b>🚨 Incident Management & Escalation</b></summary>

- Respond to outages, ISP failures, and alerts with first-level diagnosis, isolation, and validation
- Escalate critical issues to the right teams and management via the escalation matrix
- Coordinate restoration and track resolution until service normalizes
- Produce incident tickets, outage reports, escalation logs, RCA documentation, and shift endorsement reports
</details>

<details>
<summary><b>🖥️ Server & Systems Administration</b></summary>

- Administer **180+ Windows and Linux servers** across production environments
- Handle server provisioning, resource allocation, storage expansion, and backup/restoration on VMware vSphere/ESXi
- Maintain **SSL certificates across 100+ servers and services** through proactive monitoring and renewal to prevent certificate-related disruptions
- Implement a **90-day password expiration policy** through Active Directory and GPO
- Manage users in Active Directory and maintain DNS and DHCP services
</details>

<details>
<summary><b>🔧 Maintenance, Change & Network Support</b></summary>

- Perform scheduled maintenance: Windows updates, backup verification, Linux log cleanup, and server health checks, plus after-hours maintenance with senior engineers
- Configure and maintain network connectivity: wireless access points, IP addressing, and firewall IP whitelisting (UAT/PROD)
- Configure VPN access and monitor bandwidth through MRTG
- Assist seniors with cabling and network setup of branch/ATM devices
- Support DR exercises, failover testing, and approved change procedures
</details>

<details>
<summary><b>🔒 Security & Compliance Support</b></summary>

- Contributed to **PCI DSS Certification (March 2026)** and **SOC 2 Type 1 Certification (January 2026)** with the Information Security team, supporting security controls, infrastructure assessments, and access management to protect cardholder data
- Coordinate with SOC and InfoSec teams on infrastructure-related security incidents
- Watch for suspicious traffic or unauthorized activity
- Follow access governance controls, NDA obligations, and escalation protocols
</details>

<details>
<summary><b>🎧 Technical Support & Vendor Coordination</b></summary>

- Provide technical support for account lockouts, password resets, and VPN issues
- Coordinate with vendors including Zscaler, Datadog, and SolarWinds
- Served as Point of Contact (PoC) when testing SolarWinds, Zscaler, and Datadog for internal purchasing
- Track requests through Google Workspace Admin Console
</details>

<details>
<summary><b>📝 Documentation & Reporting</b></summary>

- Maintain incident records, maintenance logs, escalation records, and shift handover notes
- Deliver daily, weekly, and monthly reports: uptime, bandwidth utilization, ISP monitoring, infrastructure health, incidents/outages
- Keep records audit-ready for compliance and management review
</details>

### IT Support & Network Intern

<details>
<summary><b>📶 Internship Highlights</b></summary>

- Assisted with on-site **network scoping and assessment**, gathering client requirements and supporting network planning
- Analyzed wireless performance with **Ekahau**, identifying interference zones to improve coverage and signal strength
- Maintained documentation, compliance records, software licenses, and purchase documents to keep processes audit-ready
</details>

---

## 🚀 Featured Projects

| Project | What I Did | Outcome |
|---|---|---|
| 🔑 **90-Day Password Policy** | Implemented via AD Group Policy with notifications prompting users to change passwords | Stronger access security |
| 🔐 **SSL Certificate Lifecycle** | Monitored and renewed certificates using NPM and Ammune tools | **100+** servers/services covered; **[0]** expiry incidents |
| 🖥️ **Server Fleet Administration** | Provisioning, storage, backup, and patching on VMware | **180+** servers supported |
| 🛡️ **PCI DSS & SOC 2 Type 1** | Supported controls, infrastructure assessments, and access management | Certified March 2026 / January 2026 |
| 🧪 **Monitoring Tool Evaluation** | Acted as PoC testing SolarWinds, Zscaler, and Datadog | Input for internal purchasing decision |
| 📶 **Wireless Survey (Internship)** | Analyzed coverage with Ekahau and identified interference zones | Improved coverage and signal strength |

> 📌 *Sanitized templates (incident report, RCA, shift handover) are in my pinned repositories.*

---

## 🔄 Incident Escalation Workflow

```mermaid
flowchart LR
  A[🔔 Alert Detected] --> B[Validate & Triage]
  B --> C{Resolvable at L1?}
  C -- Yes --> D[Fix & Document]
  C -- No --> E[Escalate per Matrix<br/>Infra / Network / SOC / Mgmt]
  E --> F[Monitor Restoration]
  F --> G[Confirm Service Normal]
  D --> H[Incident Ticket]
  G --> H
  H --> I[RCA & Post-Incident Review]
```

---

## 🛡️ Compliance Exposure

| Framework | Involvement |
|---|---|
| **PCI DSS** (certified Mar 2026) | Supported security controls, infrastructure assessments, and access management to protect cardholder data |
| **SOC 2 Type 1** (certified Jan 2026) | Supported controls and evidence with the Information Security team |
| **Audit readiness** | Maintained compliance records, licenses, and documentation (internship and current role) |

---

## 📜 Training & Certifications

| Credential | Date |
|---|---|
| CTIA III: Cyber Threat Intelligence Analysis III (TESDA) | Nov 2026 |
| DevNet Associate | Jan 2025 |
| CCNA: Enterprise Networking, Security, and Automation | Dec 2024 |
| CCNA: Switching, Routing, and Wireless Essentials | Jan 2024 |
| CCNA: Introduction to Networks | May 2023 |

---

## 📬 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](gmailto:angelicacortez0219@gmail.com)

<p align="center"><sub>⚡ Uptime is a team sport.</sub></p>
