
# Nmap Scan Detection
<br>

| Category | Value |
| :--- | :--- |
| **MITRE ATT&CK** | [T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) |
| **Tactic** | Discovery |
| **Attacker** | Kali Linux VM (`<KALI_IP>`) |
| **Target** | Windows 10 VM (`<WINDOWS_IP>`) |
| **Log Source** | Windows Security Log, `index=wineventlog` |
| **Main Event** | 5152 (packet dropped by Windows Firewall) |

## Summary
I ran an Nmap port scan from Kali Linux to my Windows 10 VM, then detected it in Splunk. The search for the detection looks for the behavior of a scan; the search looks for a single source trying for many ports on the victim machine.
* This scan is more **reconnaissance**, for an attacker to gain a victim's network information before planning an attack

<br><br>

## Before Running...
* **Firewall auditing** enabled for **Filtering Platform Connection** and **Filtering Platform Packet Drop** (see [Project Setup](setup.md), part 4 to configure.)
* **Windows Firewall** turned on
* **LAN Segment** is chosen for both VMs
* Splunk time range picker set to the **last 15 minutes**, and not real-time

## Attack Simulation

