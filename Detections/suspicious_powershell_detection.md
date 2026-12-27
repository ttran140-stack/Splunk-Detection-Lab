# Suspicious Powershell Detection

<br>

| Category | Details |
| :--- | :--- |
| **MITRE ATT&CK** | [T1059.001: Command and Scripting Interpreter, PowerShell](https://attack.mitre.org/techniques/T1059/001/) & [T1105: Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/) |
| **Tactic** | Execution |
| **Attacker** | Kali Linux VM (`192.168.20.12`) |
| **Target** | Windows 10 VM (`192.168.20.13`) |
| **Log Source** | Sysmon, `index=sysmon` |
| **Main Events** | ID 1 (Process Creation), ID 3 (Network Connection) |

<br><br>

## Summary
From initial brute force attack, used the RDP access to run a Base64-encoded PowerShell command which downloaded a script from the Kali Linux VM and executed it in the Windows 10 VM. Splunk was then used to detect the suspicious activity using sysmon process creation logs.
* Attackers encode PowerShell commands to prevent immediately noticing malicious activity, and use `DownloadString()` to be able to use more tools without saving a file to disk (A "download cradle")
**This attack continues directly from the brute force detection**: it uses the exploited Windows 10 VM credentials from the brute force attack to be able to run suspicious powershell scripts on it, which displays a realistic attack chain

<br><br>

## Before Running...
* **Ensure Sysmon is running** (`index=sysmon`, check [Project Setup](../setup.md), part 5)
    * In PowerShell:
 ```bash
        Get-Service Sysmon64
```
* **Confirm Sysmon is sending log data to Splunk**, (check [Project Setup](../setup.md), Add-ons/Splunk Universal Forwarder)
* **Confirm a working RDP session** to the Windows VM using the account cracked in the brute force detection

