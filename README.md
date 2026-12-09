# Cybersecurity Home Lab

A virtualized, segmented security lab for hands-on **detection engineering, incident response, and controlled offensive security**. The environment simulates a small corporate network where a Kali attacker, a monitored Windows endpoint, and a Splunk SIEM are used to run a full attack → detect → contain → recover cycle against a Meterpreter reverse shell.

[![pfSense](https://img.shields.io/badge/Firewall-pfSense-orange)](https://www.pfsense.org/)
[![Splunk](https://img.shields.io/badge/SIEM-Splunk%20Enterprise-green)](https://www.splunk.com/)
[![Sysmon](https://img.shields.io/badge/Telemetry-Sysmon-informational)](https://learn.microsoft.com/sysinternals/downloads/sysmon)
[![Kali](https://img.shields.io/badge/Offensive-Kali%20Linux-purple)](https://www.kali.org/)
[![VirtualBox](https://img.shields.io/badge/Hypervisor-VirtualBox-blue)](https://www.virtualbox.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Ethical use & safety notice**
> This lab is built entirely on an **isolated VirtualBox internal network** with no bridge to any production or home device. The offensive tooling and payloads here exist only to generate telemetry so the detection and response controls can be tested. Do not run any of this material against systems you do not own or lack explicit written permission to test.

---

## Table of Contents

- [Overview](#overview)
- [Skills Demonstrated](#skills-demonstrated)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Network Addressing](#network-addressing)
- [Repository Structure](#repository-structure)
- [The Attack → Detection → Response Scenario](#the-attack--detection--response-scenario)
- [Detection Examples](#detection-examples)
- [Getting Started](#getting-started)
- [Roadmap](#roadmap)
- [License](#license)
- [Author](#author)

---

## Overview

This project implements a self-contained cybersecurity lab for practicing both the offensive and defensive sides of a security operations workflow:

- **Network segmentation** — isolated LAN (trusted) and DMZ (untrusted) zones enforced by a pfSense firewall with an explicit default-deny ruleset.
- **SIEM & log aggregation** — Splunk Enterprise ingesting Windows Event Logs, PowerShell logs, and Sysmon telemetry into purpose-built indexes.
- **Endpoint telemetry** — Sysmon providing detailed process-creation and network-connection visibility on the Windows target.
- **Controlled offensive security** — a Kali host used to generate and deliver Meterpreter payloads so detections can be validated against real attacker behavior.
- **Incident response** — a documented playbook covering detection, containment, eradication, recovery, forensics, and prevention.

The goal is not just to build infrastructure, but to prove that each layer works: an attack is launched, the SIEM detects it, and the playbook drives the response.

---

## Skills Demonstrated

| Area | What this lab shows |
|------|---------------------|
| Network security | Firewall rule design, zone segmentation (LAN/DMZ), default-deny policy, NAT |
| Detection engineering | Writing Splunk (SPL) searches and alerts mapped to attacker techniques |
| Endpoint security | Deploying and tuning Sysmon; configuring Windows Defender / ASR rules |
| Incident response | Executing a structured IR lifecycle against a live reverse-shell scenario |
| Digital forensics | Collecting event logs, process, and network evidence for analysis |
| Offensive security | Payload generation and delivery with msfvenom / Metasploit (lab-only) |
| Automation | PowerShell and Bash scripts to harden, revert, and configure hosts repeatably |

---

## Architecture

```mermaid
flowchart TB
    subgraph Internet["Internet"]
        ISP[ISP Gateway]
    end

    subgraph Host["Host Machine (VirtualBox)"]
        subgraph pfSense["pfSense Firewall"]
            WAN[WAN Interface<br/>DHCP from NAT]
            LAN_IF[LAN Interface<br/>192.168.10.1/24]
            DMZ_IF[DMZ Interface<br/>192.168.20.1/24]
            WAN --> LAN_IF
            WAN --> DMZ_IF
        end

        subgraph LAN_Segment["LAN Segment (Trusted)"]
            WIN11[Windows 11 Pro<br/>192.168.10.10<br/>Splunk + Sysmon + Target]
        end

        subgraph DMZ_Segment["DMZ Segment (Untrusted)"]
            KALI[Kali Linux<br/>192.168.20.10<br/>Metasploit + Nmap]
        end
    end

    ISP -->|NAT| WAN
    LAN_IF -->|Internal Network| WIN11
    DMZ_IF -->|Internal Network| KALI

    KALI -->|Attack Traffic| WIN11
    WIN11 -->|Logs| SPLUNK[Splunk Enterprise<br/>localhost:8000]
```

---

## Technology Stack

| Component | Role | Zone |
|-----------|------|------|
| VirtualBox | Hypervisor hosting all VMs on isolated internal networks | Host |
| pfSense | Perimeter firewall, routing, and network segmentation | Gateway |
| Windows 11 Pro | Monitored target endpoint running the SIEM | LAN |
| Splunk Enterprise | Log aggregation, searching, and alerting | LAN (on target) |
| Sysmon | Deep endpoint telemetry (process + network events) | LAN (on target) |
| Kali Linux | Attacker host for payload generation and delivery | DMZ |

---

## Network Addressing

| Zone | Network | Host | Address | Role |
|------|---------|------|---------|------|
| WAN | DHCP (NAT) | pfSense WAN | DHCP | External access |
| LAN (trusted) | 192.168.10.0/24 | pfSense LAN | 192.168.10.1 | Gateway |
| LAN (trusted) | 192.168.10.0/24 | Windows 11 | 192.168.10.10 | Target + SIEM |
| DMZ (untrusted) | 192.168.20.0/24 | pfSense DMZ | 192.168.20.1 | Gateway |
| DMZ (untrusted) | 192.168.20.0/24 | Kali Linux | 192.168.20.10 | Attacker |

The DMZ is permitted to reach the LAN and the internet for the attack scenario, but is explicitly blocked from the pfSense management interface, and a default-deny rule terminates both rule chains. See [`docs/configurations/pfsense-rules.md`](docs/configurations/pfsense-rules.md) for the full ruleset.

---

## Repository Structure

```
Cybersecurity-Home-Lab/
├── docs/
│   ├── architecture/
│   │   └── network-diagram.md        # Topology, security zones, rule matrix
│   ├── setup-guides/
│   │   ├── pfsense-setup.md           # Firewall install & interface config
│   │   ├── windows-11-setup.md        # Target build, Sysmon & Splunk install
│   │   └── kali-setup.md              # Attacker build & network config
│   ├── configurations/
│   │   ├── pfsense-rules.md           # DMZ/LAN/NAT firewall rules
│   │   ├── firewall-rules.md          # Windows host firewall rules
│   │   └── splunk-config.md           # Indexes, inputs, and dashboard setup
│   └── incident-response/
│       └── ir_playbook.md             # Full IR lifecycle for reverse-shell detection
├── configs/
│   ├── splunk/inputs.conf             # Splunk data inputs
│   ├── sysmon/sysmonconfig.xml        # Sysmon configuration reference
│   └── firewall/windows-firewall-rules.txt
├── scripts/
│   ├── windows/                       # PowerShell: harden / revert / configure Splunk
│   ├── kali/                          # Bash: setup, payload generation, attack launch
│   └── pfsense/                       # Shell: firewall status & troubleshooting helper
├── LICENSE
└── README.md
```

---

## The Attack → Detection → Response Scenario

The lab is driven by one end-to-end scenario that exercises every control:

1. **Weaponize** — Kali generates a Meterpreter reverse-TCP payload disguised as a document (`resume.pdf.exe`), plus encoded and PowerShell variants, and serves them over a simple HTTP server.
2. **Deliver & execute** — the payload is run on the Windows target, opening a reverse shell back to the attacker on port 4444.
3. **Detect** — Sysmon records the process creation and outbound connection; Splunk alerts fire on the suspicious command line and the connection to port 4444.
4. **Contain** — the target is isolated, the malicious process is killed, and outbound traffic to the C2 port is blocked.
5. **Eradicate** — payload files and any persistence (scheduled tasks, services, Run keys) are removed.
6. **Recover** — Windows Defender, the host firewall, and signature updates are restored to a known-good state.
7. **Forensics & post-incident** — event logs, process lists, and network state are collected, and an incident report is written.

The full step-by-step procedure, including every SPL query and PowerShell command, is in the [incident response playbook](docs/incident-response/ir_playbook.md).

---

## Detection Examples

A few of the Splunk searches used to catch the scenario (full set in the playbook):

**Outbound reverse-shell connection**
```spl
index=endpoint EventCode=3 DestinationPort=4444
| table _time, User, SourceAddress, DestinationAddress, DestinationPort
| sort -_time
```

**Suspicious reconnaissance commands**
```spl
index=endpoint CommandLine="*whoami*" OR CommandLine="*net user*" OR CommandLine="*ipconfig*"
| stats count by _time, User, CommandLine
```

**Masqueraded payload execution**
```spl
index=endpoint NewProcessName="*.pdf.exe"
| table _time, User, CommandLine, NewProcessName
| sort -_time
```

---

## Getting Started

Build the environment in this order; each guide lists its own prerequisites and steps.

1. **[pfSense firewall](docs/setup-guides/pfsense-setup.md)** — stand up the gateway and segmentation first so the other hosts have a network.
2. **[Windows 11 target](docs/setup-guides/windows-11-setup.md)** — build the endpoint, then install Sysmon and Splunk.
3. **[Kali attacker](docs/setup-guides/kali-setup.md)** — build the attacker host in the DMZ.
4. **[Splunk configuration](docs/configurations/splunk-config.md)** — create indexes, apply inputs, and build the SOC dashboard.
5. Run the scenario and work through the **[IR playbook](docs/incident-response/ir_playbook.md)**.

> All credentials in this repository (e.g. Splunk and host passwords) are **throwaway lab values** for an isolated environment and must never be reused anywhere real.

---

## Roadmap

Planned extensions to deepen the lab:

- [ ] Add a Linux endpoint with auditd telemetry forwarded to Splunk
- [ ] Map detections to the MITRE ATT&CK framework
- [ ] Introduce a Splunk Universal Forwarder instead of local indexing
- [ ] Add detections for additional techniques (credential dumping, lateral movement)
- [ ] Automate the full build with Vagrant / Ansible

---

## License

Released under the [MIT License](LICENSE).

---

## Author

**Zybercay** — [GitHub](https://github.com/Zybercay)

Built to practice end-to-end security operations: segmenting a network, generating real attacker telemetry, detecting it with a SIEM, and responding with a documented playbook.
