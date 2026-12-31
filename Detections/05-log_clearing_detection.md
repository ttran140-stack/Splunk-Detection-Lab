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
* **In Splunk set to the last 15 minutes:**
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

### See if any of the Windows Security Logs were cleared In Splunk:
```
index=wineventlog (EventCode=5152 OR EventCode=4625) OR (index=sysmon EventCode=1)
| stats count by index, EventCode
```
| Line | What it does |
| :--- | :--- |
| `index=wineventlog (EventCode=5152 OR EventCode=4625)` | Filters search for events of blocked network traffic or failed account logons (Nmap Scan/Brute Force Attempts) |
| `OR (index=sysmon EventCode=1)` | Also filters to search for Sysmon process creation events (Suspicious PowerShell) |
| `stats count by index, EventCode` | Counts each event by `EventCode`, **to emphasize if logs have been cleared or not** |

<br>

**Results:**
![Post-Attack Check if Windows Security Logs were cleared in Splunk](../images/after-logclear-splunk-winevents.png)
* This confirms that there are still many process creation (Sysmon Event Code 1 had 37 events) and blocked network traffic events (Windows EventCode 5152 had 2140 events) still logged in Splunk, and that **Windows Security Logs in Splunk were NOT cleared alongside actual Windows Security Logs**.
    * NOTE EventCode 4625 loaded in after a couple minutes of letting the search idle 

<br><br>

## Analyst Assessment: 
* **Who:** User `trant`
* **What happened:** With compromised RDP access to `trant`, the attacker cleared the Windows Security Event Log on the victim machines to clear evidence of Nmap Scan, brute force attempts, and PowerShell and LOLBin Attempt detections
* **When:** `2026-12-28` 19:30:10` UTC 
* **Severity:** High: Log clearing is almost never done in any cases, and is a high indicator of an attacker trying to cover tracks of activity
* **Verdict:** True positive : Security Log was actually cleared for project purposes

<br><br>

## Next Steps
* Identify if there was any reason or authorization for clearing of these logs
* Confirm that the account is **most definitely compromised**, since clearing whole logs are almost never done, and is not just suspicious activity
* Disable the account and block access to it (change credentials)
* Analyze if the forwarder itself could be or was tampered with to stop/change any logs ingested.
* Escalate as a high priority alert, since the attacker can have access to other systems/possibly used lateral movement to other accounts
* Restore the account from a verified clean snapshot
*Limit admin rights/harden account settiings (harden ACL for RDP, upgrade to Windows 11, move Splunk to a separate server)

<br><br>

## Limitations/False Positives
* **Methods of Search only look for Windows Security Log Clearing**
    * If an attacker were to have gotten access to Splunk's forwarder configuration, they can disable logging which these methods of search would not be able to capture since Splunk was used to detect this defense evasion
* **Log clearing for maintenance is possible, but rare**
    * Some environments clear some logs, and in a real SOC environment there would be allow lists and planned/timed maintenance windows to prevent alerting of log clearing
* **Other logs other than Windows Security Logs are not included**
    * Clearing any other logs such as Application or System logs creates Event ID 104
* **Splunk runs on the victim machine within the lab**
    * This would not occur inside a real SOC environment, and whoever has access to the account can also tamper with Splunk logs

<br><br>

## Lessons Learned
* Clearing the Windows Event Logs does not further change Splunk logs, as they're already ingested as its own log data
    * Apart of the reason SIEMs are practical
* A detection of log clearing such as this one almost always means that an account/machine is compromised, and doesn't need further investigation once confirmed that there were no maintenance windows
* Being able to document an end-to-end attack chain (Nmap Scan → brute force exploit → Suspicious PowerShell/LOLBin Abuse attempt → log clearing) is more realistic and complete than individual random detections
* A SIEM should function on another machine, and not on a machine with admin privelege access where the SIEM's logs can be tampered

