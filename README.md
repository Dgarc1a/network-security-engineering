# Network Security Engineering

**Practical projects, automation, troubleshooting, and security engineering.**

This repository documents my technical development and hands-on experience in Network Security Engineering, focusing on firewall technologies, network automation, security operations, and infrastructure protection.

The goal is to build a practical knowledge base supported by technical documentation, real-world troubleshooting scenarios, laboratory experiments, and automation projects.

Rather than collecting theoretical notes, this repository focuses on understanding technical problems, investigating their causes, implementing solutions, and documenting the results.

---

## Objectives

- Develop practical Network Security Engineering skills.
- Document firewall administration, configuration, and troubleshooting.
- Build network automation tools to improve operational efficiency.
- Explore network security monitoring and threat detection.
- Design and document security architectures and laboratory environments.
- Maintain technical evidence of continuous learning and professional development.

---

## Technical Focus Areas

### 1. Firewall Engineering

Exploring firewall administration, security policies, advanced security features, and troubleshooting across different vendors.

**Technologies:**
- Fortinet FortiGate
- Check Point Security Gateway
- Check Point SmartConsole

**Topics:**
- Firewall policy management
- Network Address Translation (NAT)
- VPN technologies
- High Availability (HA)
- HTTPS Inspection
- URL Filtering
- Intrusion Prevention Systems (IPS)
- Security policy troubleshooting
- Security feature dependencies

### 2. Network Automation

Developing scripts and automation workflows to simplify network administration and reduce repetitive operational tasks.

**Technologies:**
- Python
- Ansible
- Bash
- PowerShell

**Areas of development:**
- Network device configuration backups
- Huawei switch automation
- Configuration management
- Infrastructure maintenance
- Operational task automation

### 3. Security Monitoring & Detection

Exploring security monitoring, centralized logging, event analysis, and threat detection.

**Technologies and tools:**
- Wazuh
- Suricata
- Elasticsearch
- Grafana

**Topics:**
- Security event analysis
- Log management
- Intrusion detection
- Vulnerability monitoring
- Security alert investigation
- Network visibility

### 4. Network Security Architecture

Studying and documenting secure network designs and infrastructure protection mechanisms.

**Topics:**
- Network segmentation
- VLAN architecture
- Access Control Lists (ACLs)
- Firewall architecture
- Secure remote access
- Network traffic control
- Infrastructure hardening

---

## Repository Structure

```text
network-security-engineering/
│
├── firewall/
│   ├── README.md
│   └── check-point/
│       ├── README.md
│       └── troubleshooting/
│           └── https-inspection-policy-installation/
│               ├── README.md
│               └── evidence/
│
├── automation/
│   └── (planned)
│
├── detection/
│   └── (planned)
│
├── networking/
│   └── (planned)
│
├── labs/
│   └── (planned)
│
└── architecture/
    └── (planned)
```

The repository structure will evolve as new projects, experiments, and technical documentation are added.

---

## Featured Case Studies

### Check Point — HTTPS Inspection Policy Installation Failure

**Platform:** Check Point R81.20

**Category:** Firewall Troubleshooting

**Problem:**

Security Policy installation failed after enabling HTTPS Inspection.

**Root Cause:**

The URL Filtering blade was not activated on the Security Gateway.

**Resolution:**

Activated the URL Filtering blade, re-enabled HTTPS Inspection, and successfully installed the Security Policy.

**Validation:**

Confirmed successful policy installation while keeping HTTPS Inspection enabled.

[View the complete troubleshooting documentation](firewall/check-point/troubleshooting/https-inspection-policy-installation/README.md)

---

## Engineering Approach

Each practical project or troubleshooting case follows a consistent engineering methodology:

| Phase | Description |
|---|---|
| Problem Identification | Understand the technical issue or operational requirement. |
| Investigation | Collect evidence and examine possible causes. |
| Root Cause Analysis | Identify the underlying cause. |
| Implementation | Apply the appropriate configuration or technical solution. |
| Validation | Verify that the solution works as expected. |
| Documentation | Record the process, results, and lessons learned. |

The objective is to develop a systematic approach to technical problem-solving rather than relying on trial and error.

---

## Technologies & Tools

| Category | Technologies |
|---|---|
| Firewall | Fortinet FortiGate, Check Point |
| Network Vendors | Huawei, Cisco, Aruba |
| Automation | Python, Ansible, Bash, PowerShell |
| Monitoring | Grafana, Elasticsearch, Wazuh |
| Detection | Suricata, Wazuh |
| Virtualization | VMware, Proxmox, VirtualBox |
| Operating Systems | Linux, Windows Server |

This list represents technologies explored through professional activities, practical projects, and laboratory environments. Not every technology currently has a dedicated project in this repository.

---

## Documentation Principles

- Prefer practical examples over purely theoretical explanations.
- Document the reasoning behind technical decisions.
- Include screenshots and other evidence when appropriate.
- Never expose production credentials, private keys, sensitive IP addresses, or confidential infrastructure information.
- Distinguish verified results from assumptions and recommendations.
- Keep documentation reproducible and technically accurate.

---

## Disclaimer

This repository is intended for educational, research, and professional development purposes.

All configurations, scripts, and examples must be adapted and validated before being used in production environments.

No confidential company information, customer configurations, credentials, or proprietary infrastructure data should be published here.

---

## Project Status

This is an evolving portfolio.

New projects, troubleshooting cases, automation scripts, and technical experiments will be documented as development progresses.

**Focus: Continuous learning, practical engineering, and network security improvement.**
