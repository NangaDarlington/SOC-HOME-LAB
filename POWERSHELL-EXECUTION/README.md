# 02 - Malicious PowerShell Detection & Triage

## What I Did
I simulated suspicious PowerShell activity on my Windows 11 victim VM (`10.0.2.6`) and investigated the alerts in Wazuh SIEM (`10.0.2.5`) using Sysmon logs. The goal was to practice spotting real attacks, separating them from normal Windows background noise, and writing a clear escalation summary.

## Attacks Simulated
1. **Encoded PowerShell Command (`T1059.001` & `T1027`):** Ran a hidden PowerShell command encoded in Base64 to hide basic system discovery (`whoami`, `hostname`, `ipconfig`, `net user`).
2. **Policy Bypass & Web Request (`T1105`):** Bypassed execution policy restrictions to make an outbound HTTP web request.
3. **Command-Line Discovery (`T1082` & `T1087`):** Used PowerShell to launch Command Prompt and check local user accounts and administrator groups.

## What I Found in Wazuh
* **True Positives (Real Threats):**
* **Base64 PowerShell (`Rule 92057`, Level 12):** Sysmon Event ID 1 caught a hidden child PowerShell process running an encoded command with administrator privileges. I safely decoded the Base64 string without running it and confirmed it was performing host and account discovery.
* **Discovery Process Chain (`Rules 92004, 92031, 92036`, Levels 3–4):** Even though `whoami` and `net.exe` showed up as low-severity alerts on their own, tracing the parent process showed they were launched directly from my PowerShell session.
* **False Positives (Normal Windows Activity):**
* **Temp Script Policy Check (`Rule 92213`, Level 15):** Flagged a file dropped in `AppData\Local\Temp`, which turned out to be Windows PowerShell's normal `__PSScriptPolicyTest` startup check.
* **Service Host Alert (`Rule 61618`, Level 12):** Checked the file path (`System32`), parent process (`services.exe`), and command flags to confirm it was a normal Windows background service.

## How I Would Respond in a Real SOC
1. **Isolate the endpoint (`10.0.2.6`)** from the network so it cannot talk to an attacker's server.
2. **Reset the user's password** because the suspicious commands ran with administrator privileges.
3. **Escalate to Tier 2** with the decoded command, process chain, and alert timestamps attached.
