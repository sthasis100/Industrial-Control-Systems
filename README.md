# ICS / OT Security Lab: OpenPLC, FUXA SCADA & Docker

A working industrial control system built from scratch in an isolated virtual network, with a real PLC runtime, a real SCADA/HMI, and real Modbus TCP traffic between them. The lab follows the Purdue Model and is built to be attacked, monitored, and defended.

![OpenPLC](https://img.shields.io/badge/PLC-OpenPLC%20v3-0a7bbb)
![FUXA](https://img.shields.io/badge/SCADA-FUXA-4c1)
![Modbus](https://img.shields.io/badge/Protocol-Modbus%20TCP%20502-orange)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Host--Only-183A61?logo=virtualbox&logoColor=white)

![Secure OT remote access architecture](docs/images/banner.jpg)

## Overview

Industrial control systems run power plants, water treatment and factory lines, and they are prime targets for attackers. Reading about them is not enough, so this lab builds a complete, functioning ICS environment:

| Component | Role in the lab |
|---|---|
| **OpenPLC** (IEC 61131-3) | The PLC runtime: executes the control logic, listens for Modbus on port 502 |
| **FUXA SCADA** (in Docker) | Web-based SCADA/HMI that operators use to monitor and control the process |
| **Modbus TCP** | The industrial protocol between SCADA (client/master) and PLC (server/slave) |
| **Ubuntu Server VM** | A headless industrial gateway, managed only over SSH |
| **VirtualBox Host-Only network** | The isolated OT network, later fully air-gapped |

## Architecture

![ICS lab architecture: IT zone reaches the OT zone only via SSH and HTTP](docs/images/architecture.jpg)

The **IT zone** is the engineer's workstation, which reaches the OT zone only through a browser (OpenPLC on 8080, FUXA on 1881) and SSH. The **OT zone** is the control cabinet: a single Ubuntu Server VM running OpenPLC and the FUXA container, talking Modbus TCP on port 502. It never touches the internet once the lab is finished.

## How it was built

| Step | What was done | Why it matters |
|---|---|---|
| 1 | Created a VirtualBox **Host-Only network** (192.168.56.0/24) with DHCP **disabled** | OT devices live on their own segment and use fixed addresses |
| 2 | Installed **Ubuntu Server** with OpenSSH, no GUI | Real industrial gateways run headless |
| 3 | Gave the VM **two adapters**: NAT (temporary, for downloads) and Host-Only (OT traffic) | Internet access is removed later to air-gap the lab |
| 4 | Set a **static IP with Netplan** (192.168.56.50) and locked the config to `chmod 600` | Static addressing and root-only network config, as in real plants |
| 5 | Built and installed **OpenPLC v3** from source | PLC web UI on 8080, Modbus server on 502 |
| 6–8 | Installed **Docker**, wrote a `docker-compose.yml` for **FUXA**, started both services | Containerized SCADA with `restart: unless-stopped` for 24/7 operation |
| 9 | Uploaded a **Structured Text** program that drives a virtual pump (`%QX0.0`) | `pump_switch := pump_switch` keeps the output state between scan cycles |
| 10 | Connected FUXA to the PLC over **Modbus TCP** (192.168.56.50:502, slave ID 1) | Green status = SCADA can reach the PLC |
| 11 | Built the **HMI**: a `pump_status` tag on coil 0, a switch, and an LED indicator | Follows ISA-101 ideas: clear state, redundant indicators |
| 12 | **Tested end to end**: switch → Modbus write → PLC memory → Modbus read → LED | Proves the full control loop works |
| 13 | **Unplugged the NAT adapter** | The OT network is now truly air-gapped |

<table>
<tr>
<td><img src="docs/images/netplan-static-ip.png" alt="Netplan static IP configuration"><br><sub>Static IP for the OT interface with Netplan</sub></td>
<td><img src="docs/images/docker-compose-fuxa.png" alt="docker-compose.yml for FUXA"><br><sub>docker-compose.yml for the FUXA SCADA container</sub></td>
</tr>
<tr>
<td><img src="docs/images/fuxa-modbus-connection.png" alt="FUXA connected to the PLC over Modbus TCP"><br><sub>FUXA connected to the PLC over Modbus TCP</sub></td>
<td><img src="docs/images/system-test-pump-on.png" alt="PLC running and pump turned on from the HMI"><br><sub>PLC running; the pump turned ON from the HMI</sub></td>
</tr>
</table>

## The Modbus control loop

![Data flow from operator click to PLC and back](docs/images/modbus-data-flow.jpg)

| # | Phase | What happens |
|---|---|---|
| 1 | User action | Operator clicks the switch in FUXA |
| 2 | Protocol translation | FUXA turns the click into a Modbus **Write Coil** |
| 3 | Network transport | Modbus TCP packet crosses the host-only network on port 502 |
| 4 | PLC processing | OpenPLC updates memory at `%QX0.0` |
| 5 | Scan cycle | The PLC program picks up the new state on its next 20 ms scan |
| 6 | Feedback poll | FUXA sends Modbus **Read Coils** to confirm the state |
| 7 | UI update | The LED turns green and the switch shows ON |

The loop takes milliseconds, but every step crosses the network. Modbus has **no encryption and no authentication**, so each step is a point where an attacker could intercept, modify or replay commands. Mapping this flow is the first step to securing it.

## Security takeaways

- **Segment IT from OT.** The host-only network and the final air-gap show why control traffic should never reach the internet.
- **Change default credentials.** OpenPLC ships with `openplc / openplc`, which is publicly documented and an obvious attack vector.
- **Well-known ports get scanned.** 502 (Modbus) and 8080 are targets, so segmentation and firewall rules matter.
- **Docker group = root.** Adding a user to the `docker` group effectively grants root; treat it as a privileged role.
- **Pin image versions.** `fuxa:latest` is convenient in a lab; production should pin a tested version.
- **Lock down config files.** Network configuration is root-only (`chmod 600`).

## Skills demonstrated

ICS/OT architecture (Purdue Model) · PLC programming (IEC 61131-3 Structured Text) · SCADA/HMI design (ISA-101) · Modbus TCP · Docker & Docker Compose · Linux server administration over SSH · Netplan networking · network segmentation and air-gapping

## Next steps

Capture and baseline Modbus traffic with Wireshark, add `iptables` rules, test an IDS against the OT network, and experiment with encrypted tunnels and access management.

## Full report

The complete step-by-step report with all 37 screenshots is in [`ICS_Cybersecurity_Lab_Report.docx`](ICS_Cybersecurity_Lab_Report.docx).

---

**Author:** [Aashish Shrestha](https://github.com/sthasis100) · M.S. Cybersecurity & Digital Forensics, University at Albany (SUNY)
