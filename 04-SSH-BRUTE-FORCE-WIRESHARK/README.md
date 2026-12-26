# 04 - SSH Brute Force Detection & Wireshark Packet Correlation

## What I Did
I simulated a rapid SSH brute-force attack from my Windows 11 lab machine against my Ubuntu Wazuh SIEM server while capturing live network traffic on Port 22 with `tcpdump`. The goal was to correlate SIEM authentication alerts in Wazuh with raw packet captures in Wireshark to confirm the source, tool fingerprint, and scope of the attack.

## What I Found
* **Wazuh SIEM Alerts (`sshd` Logs):**
* Wazuh triggered 12 rapid `sshd: connection reset` alerts targeting the `darlington` account from the same internal source IP within seconds.
* Checking subsequent logs confirmed that none of the 12 login attempts succeeded, ruling out an active account compromise.
* **Wireshark Packet Analysis (`tcp.flags.syn == 1 and tcp.flags.ack == 0`):**
* Filtering the `.pcap` file for initial `SYN` packets isolated 12 sequential connection requests climbing across ephemeral source ports (`55924` through `55935`) to Port 22.
* Inspecting the SSH protocol handshake banner revealed `SSH-2.0-OpenSSH_for_Windows_9.5`, identifying that the brute-force script originated from a Windows OpenSSH client before resetting on failed authentication (`[RST, ACK]`).

## How I Would Respond in a Real SOC
1. **Block the attacking source IP** at the host or perimeter firewall to stop the ongoing SSH connection flood.
2. **Verify no successful SSH logins occurred** from that source IP around the same timestamp before closing or escalating the alert.
3. **Harden SSH access** by disabling password authentication in favor of SSH key-based login and deploying automated brute-force blocking (such as Wazuh Active Response or Fail2Ban).
