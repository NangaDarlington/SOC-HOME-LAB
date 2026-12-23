# 03 - Password Spraying Investigation & Account Compromise

## What I Did
I simulated a password spraying attack against four local employee accounts (`alice`, `bob`, `john`, and `sarah`) on my Windows 11 lab machine and investigated the authentication logs in Wazuh SIEM. Unlike a standard brute-force attack that hammers one account with hundreds of guesses, password spraying tries a single common password (`Winter2026!`) across multiple accounts to avoid triggering account lockouts.

## What I Found in Wazuh
* **Failed Logons Across Multiple Accounts (`Event ID 4625`):**
* Filtering Windows Security logs for failed logons revealed repeated authentication failures targeting `bob`, `john`, and `alice` within seconds of each other from the same source workstation.
* Checking the failure sub-status code (`0xc000006a`) confirmed the attacker was guessing valid usernames with an incorrect password rather than hitting nonexistent accounts.
* **Compromised Account Identified (`Event ID 4624`):**
* Reviewing successful logons right after the failed attempts showed that `sarah` logged in successfully (`Logon ID: 0x6E283F`) because her account used the weak seasonal password `Winter2026!`.
* Using that unique `Logon ID`, I could track all activity tied specifically to the compromised session.

## How I Would Respond in a Real SOC
1. **Disable or lock `sarah`'s account immediately** and force a password reset to revoke active session access.
2. **Audit all actions tied to `Logon ID: 0x6E283F`** in Sysmon and Windows Security logs to verify whether any files were accessed or persistence was installed.
3. **Block the offending source IP** at the firewall and enforce stronger password policies and Multi-Factor Authentication (MFA) across all user accounts.
