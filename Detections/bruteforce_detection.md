# Brute Force Attack Detection

<br>

| Category | Value |
| :--- | :--- |
| **MITRE ATT&CK** | [T1110.001: Brute Force, Password Guessing](https://attack.mitre.org/techniques/T1110/001/) |
| **Tactic** | Credential Access |
| **Attacker** | Kali Linux VM (`192.168.20.12`) |
| **Target** | Windows 10 VM (`192.168.20.13`), RDP on port 3389 |
| **Log Source** | Windows Security Log, `index=wineventlog` |
| **Main Events** | ID 4625 (Failed Login), ID 4624 (Successful Login) |

