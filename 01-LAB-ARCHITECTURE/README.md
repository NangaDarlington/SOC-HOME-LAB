 # 01 - SOC Home Lab Architecture & SIEM Deployment

## Overview
This project documents the design and deployment of an isolated virtualized Security Operations Center (SOC) lab built on a single workstation using **Oracle VirtualBox**. The environment is engineered to run SIEM log ingestion, endpoint telemetry, and attack simulations within a strict 16 GB host RAM budget.

## Host Hardware & Multi-Monitor Workstation
* **Host System:** HP EliteDesk 705 G4 (AMD Ryzen 5 PRO 2400GE, 16 GB RAM, 1.14 TB SSD)
* **Workstation Layout:** Three-monitor setup dedicated to alert triage (SIEM dashboard), target/attacker VMs, and incident documentation/threat intelligence.

## Virtual Network & Resource Allocation
All lab virtual machines operate inside an isolated VirtualBox **NAT Network (`10.0.2.0/24`)** to allow inter-VM communication while preventing exposure to the external home network.

| Virtual Machine | Operating System | RAM | vCPUs | Storage | Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Wazuh-SIEM-Server** | Ubuntu Server 26.04 LTS (Headless) | 4 GB | 2 | 60 GB | Central SIEM (Wazuh Manager, Indexer & Dashboard) at `10.0.2.5` |
| **Windows-Victim** | Windows 10/11 + Sysmon | 4 GB | 2 | 60 GB | Monitored endpoint generating Windows Event & Sysmon logs |
| **Kali-Attacker** | Kali Linux | 2 GB | 1 | 40 GB | Red-team machine for brute-force & payload simulations |

## Key Setup & Troubleshooting Milestones
1. Configured VirtualBox `NatNetwork` (`10.0.2.0/24`) with DHCP enabled.
2. Deployed a headless **Ubuntu Server** VM to conserve ~1.5 GB of RAM for log indexing.
3. Diagnosed an initial root partition capacity limit via `/var/log/wazuh-install.log`, expanded the LVM logical volume (`lvextend` + `resize2fs`) to utilize the full 60 GB virtual disk, and cleared orphaned service ports.
4. Completed **Wazuh 4.14 All-in-One** deployment (`wazuh-indexer`, `wazuh-manager`, `filebeat`, and `wazuh-dashboard`) and verified active web dashboard initialization.
