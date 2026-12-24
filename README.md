# SentinelNet

**Enterprise Network Security Lab**

SentinelNet is a hands-on enterprise network security lab designed to simulate a segmented corporate network protected by a central OPNsense firewall.

The project focuses on practical network security engineering concepts, including network segmentation, firewall policies, secure remote access, intrusion detection, security monitoring, and controlled attack-and-detection exercises.

The objective is to understand how enterprise network security controls work, why they are implemented, and how their effectiveness can be validated.

All experiments are conducted exclusively within my own isolated virtual lab environment.

---

## Project Overview

SentinelNet simulates a small enterprise network divided into multiple security zones.

Each zone is designed to represent a different part of a corporate infrastructure, with network communication controlled through a central firewall.

The lab follows the principles of:

- Network segmentation
- Least-privilege access control
- Defense in depth
- Secure network administration
- Traffic monitoring and analysis
- Detection and response

---

## Network Architecture

The planned architecture consists of five independent firewall interfaces, with a dedicated interface for each network zone.

No VLAN trunking is planned for this design.

| Interface | Security Zone | VirtualBox Network | Planned Subnet |
|---|---|---|---|
| NIC 1 | WAN | NAT | DHCP |
| NIC 2 | Users | Internal Network | 192.168.10.0/24 |
| NIC 3 | Servers | Internal Network | 192.168.20.0/24 |
| NIC 4 | DMZ | Internal Network | 192.168.30.0/24 |
| NIC 5 | Management | Host-only | 192.168.99.0/24 |

**Note:** These are planned lab addressing details, not production network configurations. Interface mapping and zone configuration are being validated progressively.

### Planned Lab Hosts

| System | Purpose | Planned Address |
|---|---|---|
| Kali Linux | Security testing and network analysis | 192.168.10.10 |
| Ubuntu Server | Internal server environment | 192.168.20.10 |
| DMZ Web Server | Public-facing service simulation | 192.168.30.10 |
| Wazuh | Security monitoring and SIEM | 192.168.20.20 |

*Network architecture diagram will be added during the documentation phase.*

---

## Lab Environment

### Currently in Use

- Oracle VirtualBox 7.1
- Windows host operating system
- OPNsense firewall

### Planned Technologies

| Technology | Purpose |
|---|---|
| Kali Linux | Security testing |
| Ubuntu Server | Internal server simulation |
| OPNsense | Network firewall and routing |
| Suricata | Intrusion Detection System (IDS) |
| Wazuh | Security Information and Event Management (SIEM) |
| Python | Security automation |
| Netmiko | Network device automation |
| Ansible | Configuration and automation |

---

## Project Roadmap

| Phase | Focus Area | Status |
|---|---|---|
| 1 | Network foundation: installation, interfaces, DHCP and DNS | In Progress |
| 2 | Firewall policies, least privilege, DMZ isolation and logging | Planned |
| 3 | VPN implementation: WireGuard and IPsec | Planned |
| 4 | Detection and monitoring: Suricata and Wazuh | Planned |
| 5 | Security testing and attack detection | Planned |
| 6 | Documentation, network diagrams and demonstration | Planned |
| 7 | Python-based network security auditing tool | Planned |

---

## Project Structure

```text
SentinelNet/
│
├── Documentation/
│   ├── Architecture/
│   ├── Phase-Notes/
│   └── Troubleshooting/
│
├── Firewall-Configuration/
│
├── Network-Monitoring/
│
├── Screenshots/
│
├── Scripts/
│
├── Security-Testing/
│
├── LEARNINGS.md
│
└── README.md
```

---

## Learning Objectives

Through this project, I aim to:

- Understand enterprise firewall configuration and management.
- Implement network segmentation using independent security zones.
- Develop least-privilege firewall policies.
- Analyse network traffic and identify suspicious activity.
- Explore IDS and SIEM integration.
- Perform controlled network discovery and security testing.
- Automate basic network security auditing using Python.
- Document configurations, observations, findings and troubleshooting experiences.

---

## Current Project Status

**Phase 1 – Network Foundation (In Progress)**

### Completed

- OPNsense installation in VirtualBox.
- Initial firewall access and setup.
- Initial network connectivity testing.
- Verified WAN connectivity and management access to the firewall from the host.

### In Progress

- Firewall interface mapping.
- Network zone addressing.
- Network segmentation validation.
- Configuration documentation and evidence collection.

### Next Steps

- Finalise and validate firewall interfaces.
- Verify each zone reaches its gateway, DNS and the internet (inter-zone access is deliberately blocked until the Phase 2 policy).
- Configure DHCP and DNS services.
- Begin Phase 2: Firewall policy implementation.

---

## Security and Disclosure

Security is an important part of this project, including the way the project itself is documented and published.

- All testing is restricted to my own isolated virtual lab.
- Network addressing represents a simulated environment.
- No production infrastructure or third-party systems are targeted.
- Credentials, passwords, private keys, API tokens and VPN secrets are never included.
- Raw firewall configuration exports and sensitive backups are excluded.
- Screenshots and documentation are reviewed before public release.
- Only private lab addressing is published. No credentials, keys, or real network details.

---

## Author

**Shri Raksha K**

Cyber Security Student | Aspiring Network Security Engineer

Interested in enterprise network security, firewall technologies, network defense and security automation.

---

*SentinelNet is an ongoing hands-on learning project. Documentation and implementation will evolve as each phase is completed.*
