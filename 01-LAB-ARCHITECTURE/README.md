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
| **Windows-Victim** | Windows 10/11 + Sysmon | 4 GB | 2 | 60 GB | Target machine sending Windows Event and Sysmon logs |
| **Kali-Attacker** | Kali Linux | 2 GB | 1 | 40 GB | Attacker machine used to run brute-force and PowerShell tests |

## What I Did & Fixed Along the Way
1. Set up a VirtualBox `NatNetwork` (`10.0.2.0/24`) with DHCP enabled.
2. Installed **Ubuntu Server** without a desktop interface to save around 1.5 GB of RAM for Wazuh.
3. Ran into a disk space error during the Wazuh install. I checked `/var/log/wazuh-install.log`, saw that Ubuntu only allocated half of the virtual drive by default, and expanded the partition (`lvextend` and `resize2fs`) to use all 60 GB.
4. Rebooted to clear leftover ports and finished installing **Wazuh 4.14** (Indexer, Manager, Filebeat, and Dashboard).
