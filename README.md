# SOC Home Lab

This is my SOC home lab. I built it to practice how a SOC analyst actually works, not just read theory.

I simulate attacks on my Windows machine, send the logs to Wazuh, investigate what happened, and write down what I found. Some alerts are real attacks I did myself. Some are just normal Windows noise, and I have to learn how to tell the difference.

## My Lab Setup

I am running everything on an HP EliteDesk 705 G4 with 16 GB RAM using VirtualBox. Resources are limited, so I had to plan carefully. My Wazuh server alone needs 4 GB RAM, and the dashboard was very slow at first.

- **Wazuh-SIEM-Server** - Ubuntu Server, 10.0.2.5. This is where Wazuh Manager, Indexer and Dashboard are running.
- **Windows-Victim** - Windows 11 with Sysmon installed, 10.0.2.6. This machine sends Windows and Sysmon logs to Wazuh.
- **Kali-Attacker** - Kali Linux. I use this for attacks like SSH brute force.

I also made mistakes during setup. I mixed up IP addresses, copied commands with smart quotes that broke in terminal, and had to learn how to check if the agent was really connected. I documented those problems here: [01 - Lab Architecture](./01-LAB-ARCHITECTURE)

## Tools I Used

Wazuh, Sysmon, Wireshark, tcpdump, Kali Linux, PowerShell, and Windows Event Logs.

## Investigations I Did

### [02 - Malicious PowerShell Detection](./POWERSHELL-EXECUTION)
I ran encoded PowerShell to see if Wazuh would catch it. It did. Sysmon Event ID 1 showed the hidden process and Wazuh gave Rule 92057, Level 12.

I decoded the Base64 myself to confirm what the command was doing. I also did discovery commands like `whoami` and `net user`. In the same logs, I saw normal Windows activity from svchost and SearchIndexer. Those were false positives, so I closed them and explained why.

### [03 - Password Spraying](./%2303-PASSWORD%20SPRAYING)
I created four users, alice, bob, john and sarah, and tried one common password on all of them. This is password spraying. The attacker does not try many passwords on one account, so he avoids lockout.

Wazuh showed many Event ID 4625 failures. The sub-status 0xc000006a told me the usernames were correct but the password was wrong. Then sarah got Event ID 4624, meaning one login succeeded. I used the Logon ID to track that session. That was the account compromise.

### [04 - SSH Brute Force with Wireshark](./04-SSH-BRUTE-FORCE-WIRESHARK)
I did a fast SSH brute force against port 22 and captured the traffic with tcpdump at the same time.

Wazuh showed 12 sshd alerts. Then I opened the capture in Wireshark and filtered only SYN packets to see the connection attempts clearly. I could also see the client was Windows OpenSSH from the fingerprint. No login succeeded, so this was an attempted attack, not a compromise.

### [05 - Malware Persistence Hunt](./05-MALWARE-PERSISTENCE)
I added a fake registry Run Key called `WindowsSecurityUpdater` to simulate malware persistence. The name looks legitimate, but it was launching hidden PowerShell.

I hunted it in Wazuh using Sysmon Event ID 13 and found the exact registry path and the user it was running under. Then I wrote how to remove it and check if it comes back.

## What I Learned

Building the lab was hard because of limited RAM and many small errors. But investigating the logs taught me more than just watching videos.

I learned how to follow a process chain, how to read Event IDs, how to correlate Wazuh alerts with Wireshark packets, and how to not panic over every alert. Some alerts are attacks. Some are just Windows being Windows.

## My Certifications

- CompTIA Security+
- Google Cybersecurity Certificate

I am still learning and I will keep adding investigations to this lab.

