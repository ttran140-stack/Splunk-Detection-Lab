# LOLBin Abuse Attempt Detection
*  Using `certutil.exe`

<br><br>

| Category | Details |
| :--- | :--- |
| **MITRE ATT&CK** | [T1105: Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/) & [T1218: System Binary Proxy Execution](https://attack.mitre.org/techniques/T1218/) |
| **Tactic** | Defense Evasion / Command and Control |
| **Attacker** | Kali Linux VM (`192.168.20.12`) |
| **Target** | Windows 10 VM (`192.168.20.13`) |
| **Log Source** | Sysmon (`index=sysmon`), Windows Defender Operational Log (`index=wineventlog`) |
| **Main Events** | Sysmon ID 1 (Process Creation), ID 3 (Network Connection); Windows Defender ID 1116 (**Defender Detected a threat**), Windows Defender ID 1117 (**Defender Successfully Took Action on a threat**) |

<br><br>

## Summary
Continuing from the RDP session gained through the brute force and PowerShell attacks, used `certutil.exe` (a legitimate Windows certificate management tool) to download a file from the Kali Linux VM instead of a normal PowerShell or browser download.
* A "LOLBin" (Living-Off-the-Land Binary) is a trusted, built-in Windows tool that attackers repurpose to do something it wasn't designed for, in this case downloading a file. This is attractive to attackers because the tool is already present and trusted on nearly every Windows machine, so its use doesn't stand out the way custom malware would.
* The list of known Windows tools abused this way is catalogued by the public **LOLBAS project**, which real SOC analysts reference when building detections like this one.