# Nmap Scan Detection

<br>
| Item | Value |
| :--- | :--- |
| **MITRE ATT&CK** | [T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) |
| **Tactic** | Discovery |
| **Attacker** | Kali Linux VM (`192.168.20.12`) |
| **Target** | Windows 10 VM (`192.168.20.12`) |
| **Log Source** | Windows Security Log, `index=wineventlog` |
| **Main Event** | 5152 (packet dropped by Windows Firewall) |
| **Result** | Detected |