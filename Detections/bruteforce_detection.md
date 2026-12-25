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

<br><br>

## Summary
Used Hydra to guess password of a test account over **Remote Desktop** using a list of suspected passwords, then detected multiple failed logins (ID 4625) in Splunk
* Hydra **only guesses passwords** to find valid credentials. If found, then it can be used to login to the account using other methods

<br><br>

## Before Running...
* **Ensure RDP is enabled** while also making sure the test account is also on Remote Desktop Users localgroup
* **Logon Auditing is On** to ensure that logs for failed/successful logins will be recorded (should be *Success and Failure*)
    * Should be automatically on

<br>

![Add 'test' to RD localgrop/ensuring Logon Auditing is On](../images/add_rdp_localgroup.png)

<br><br>

## Attack Simulation

<br>

**First create a list of guessed password in a .txt file in Kali Linux:**
```
cd ~
nano passwords.txt
```
![Guessed Passwords List](../images/kali_txt_passwords.png)
* And then `Ctrl+X`, then `Y` (yes), then `Enter` **to save**

<br>



