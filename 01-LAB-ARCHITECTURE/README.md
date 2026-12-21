# 01 - SOC Home Lab Setup

## About This Lab
I built this virtual Security Operations Center (SOC) lab on my workstation using **Oracle VirtualBox** to practice monitoring logs, detecting attacks, and writing incident reports. Since my PC has 16 GB of RAM, I planned the resources carefully so all three virtual machines can run smoothly at the same time.

## My Workstation Setup
* **PC:** HP EliteDesk 705 G4 (AMD Ryzen 5 PRO 2400GE, 16 GB RAM, 1.14 TB SSD)
* **Monitors:** Three-screen setup—one for the Wazuh SIEM dashboard, one for the Windows and Kali VMs, and one for my notes and research.

## Network & Virtual Machines
All virtual machines are connected to an isolated VirtualBox **NAT Network (`10.0.2.0/24`)**. This keeps the lab traffic separated from my home network while letting the VMs talk to each other.

| Virtual Machine | OS | RAM | CPUs | Storage | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Wazuh-SIEM-Server** | Ubuntu Server 26.04 LTS | 4 GB | 2 | 60 GB | Runs Wazuh Manager, Indexer, and Dashboard (`10.0.2.5`) |
| **Windows-Victim** | Windows 11 Enterprise + Sysmon | 4 GB | 2 | 60 GB | Target machine sending Windows Event and Sysmon logs (`10.0.2.6`) |
| **Kali-Attacker** | Kali Linux | 2 GB | 1 | 40 GB | Attacker machine used to run brute-force and PowerShell tests |

## What I Did & Fixed Along the Way
1. Set up a VirtualBox `NatNetwork` (`10.0.2.0/24`) with DHCP enabled and configured port forwarding (`8443` and `2222`) so I can access the Wazuh web dashboard from my main browser.
2. Installed **Ubuntu Server** without a desktop interface to save around 1.5 GB of RAM for Wazuh.
3. Ran into a disk space error during the Wazuh install. I checked `/var/log/wazuh-install.log`, saw that Ubuntu only allocated half of the virtual drive by default, and expanded the partition (`lvextend` and `resize2fs`) to use all 60 GB.
4. Installed **Wazuh 4.14** (Indexer, Manager, Filebeat, and Dashboard) and logged into the web interface.
5. Built the **Windows 11 Enterprise** victim VM, installed **Sysmon** using SwiftOnSecurity's configuration, installed the **Wazuh Agent**, and configured `ossec.conf` to forward `Microsoft-Windows-Sysmon/Operational` logs to the SIEM.

