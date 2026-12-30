# Log Clearing Detection

<br>

| Category | Value |
| :--- | :--- |
| **MITRE ATT&CK** | [T1685.005: Disable or Modify Tools: Clear Windows Event Logs](https://attack.mitre.org/techniques/T1685/005/) |
| **Tactic** | Defense Evasion |
| **Attacker** | Kali Linux VM (`192.168.20.12`) via RDP session |
| **Target** | Windows 10 VM (`192.168.20.13`) |
| **Log Source** | Windows Security Log, `index=wineventlog` |
| **Main Event** | ID 1102 (**Windows Security audit log was cleared**) |

<br><br>

## Summary
As apart of a realistic attack chain, this exploit clears the Windows Security event log from a compromised account via a RDP session. This attempts to erase the Windows Security logs for all of the earlier detections (Nmap scan, brute force, suspicious PowerShell activity, and LOLBin abuse attempt)
* **This does not delete any logs Splunk has ingested** (SIEM ingests data that is separate from an endpoint's own log data)

<br><br>

## Before Running...
* Confirm that the cracked account is an admin/has admin rights
    * Go to **Settings → Accounts → Your Info**
![Cracked Account Privelege Status](../images/Admin-account-confirmation.png)
* Shows that `trant` is an **admin**

<br>

* Switch account to an admin in PowerShell:
```bash
net localgroup Administrators <Account> /add
```

<br><br>

## Attack Simulation

### First RDP into the cracked account in Kali Command Prompt:
```
xfreerdp3 /v:<Victim_IP> /u:<Victim Account Name> /cert:ignore +clipboard
```
* Press `Enter` when `Domain:` prompts
* Type in cracked password when `Password:` prompts

<br><br>

### Open Administrator Command Prompt on Remote Window, and Clear Security Logs:
* First `Win + R`, type `cmd`, hold down `Shift + Ctrl`, and press `Enter` to open **admin command prompt**
* In Command Prompt:
```
wevtutil cl Security
```
| Script | What it does |
| :--- | :--- |
| `wevtutil` | A built in Windows Command-Line Tool to be able to manage Windows event logs |
| `cl Security` | `cl` means "clear logs", and `Security` specifies the Windows Security Logs |

<br>

**Results:**
![Log Clearing Command Executed](../images/log-clear-command.png)
* **No output** on command means **success** in clearing Windows Security Logs

<br><br>

## Detection
* **In Splunk:**
```
index=wineventlog EventCode=1102 | table _time, user, Computer
```
| Line | What it does |
| :--- | :--- |
| `EventCode=1102` | Filters search down to events where a **Windows audit log was cleared** |
| `table _time, user, Computer` | Creates a table with columns of an event's **time of occurrence**, **the user created the event**, and **device name** |

<br>

**Results:**
![Log Clearing Splunk Detection Search](../images/log-clearing-splunkdetection.png)
* This search displays that there were actually 2 occurences of **audit log clearing** around the same time (`2026-12-28 14:30`), by the same device (`DESKTOP-JME75AT`)

<br><br>

## Investigation
* **In Splunk:**
```
index=wineventlog (EventCode=5152 OR EventCode=4625) OR (index=sysmon EventCode=1)
| stats count by index, EventCode
```
| Line | What it does |
| :--- | :--- |
| `index=wineventlog (EventCode=5152 OR EventCode=4625)` | Filters search for events of blocked network traffic or failed account logons (Nmap Scan/Brute Force Attempts) |
| `OR (index=sysmon EventCode=1)` | Also counts PowerShell/LOLBin process creation evidence from Sysmon |
| `stats count by index, EventCode` | Totals each event type separately, so nothing is double counted across indexes |