<h1 align="center">Hi, I'm Angel! 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&pause=1200&center=true&vCenter=true&width=750&lines=A+Woman+in+Tech;NOC+Analyst+%7C+24%2F7+Fintech+Operations;MONITOR+%C2%B7+MAINTAIN+%C2%B7+TROUBLESHOOT+%C2%B7+SECURE+%C2%B7+IMPROVE;Building%2C+Monitoring%2C+and+Securing+Infrastructure" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/angel-cortez19/"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://your-username.github.io"><img src="https://img.shields.io/badge/-Portfolio-ff7eb3?&style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio" /></a>
</p>

---

## 👩🏻‍💻 About Me

I'm an IT professional with hands-on experience supporting critical infrastructure in a 24/7 fintech operations environment, where system availability, reliability, and security are essential. I work with 180+ Windows and Linux servers and monitor 100+ infrastructure systems, helping maintain operational stability through proactive monitoring, alert investigation, troubleshooting, and incident resolution.

My experience covers server provisioning, resource management, OS patching, backup and restoration, network monitoring, and infrastructure maintenance. I also work with technologies involving firewalls, VPNs, SSL certificate lifecycle management, Active Directory, and virtualization.

Beyond my day-to-day responsibilities, I build hands-on home labs to deepen my understanding of infrastructure, networking, systems administration, and cybersecurity. I enjoy experimenting with technologies, troubleshooting technical challenges, documenting implementations, and turning what I learn into practical projects.


**What I bring:** operational discipline under pressure, a habit of verifying fixes instead of assuming they worked, and the curiosity to rebuild what I monitor so I actually understand how it breaks.

📌 Explore my [portfolio website](https://your-username.github.io) for more about my professional experience, technical projects, achievements, and certifications. 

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

<p align="center"><sub>⚡ Uptime is a team sport.</sub></p>
