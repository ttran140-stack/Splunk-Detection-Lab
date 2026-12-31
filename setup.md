# Configuration and Setup Walkthrough

This guide documents how this lab was set up to collect detection logs from Splunk, and why they were set up in this way.
___

## 1. Lab Environment

| Item | Value |
|---|---|
| Hypervisor | VMware WorkStation Pro 17 |
| Network | LAN Segment (SOC1-network) ; temporary NAT access for Windows 10 VM |
| Victim / SIEM | `Windows10SOC1` VM: Windows 10, hostname `DESKTOP-JME75AT` |
| Victim specs | 2 cores, 4 GB RAM, 70 GB disk |
| Attacker | VM `Kali-Linux-SOC1`: Kali Linux `<version>` |
| Attacker specs | 2 cores, 4 GB RAM |
| Victim IP | `192.168.20.13` |
| Attacker IP | `192.168.20.12` |
| Splunk | Splunk Enterprise 10.6.1.1 |
| Forwarder | Splunk Universal Forwarder |

### Windows 10 Victim VM:
![Windows 10 Victim VM](images/vmware-victimvm.png)


### Kali LInux Attacker VM:
![Kali Linux Attacker VM](images/vmware-attackervm.png)


### Network LAN Segment for both VMs:
![LAN Segment](images/lan-segment-SOC1-network.png)


**Network isolation:** the goal is to keep attack traffic contained, so that there is no leakage to the host machine. A VMware LAN segment is VM-to-VM only (no internet, no host access), so Splunk is used from a browser inside the Windows VM (`http://localhost:8000`).

<br><br>


## 2. Moving files into an offline VM

A LAN segment has no internet, so this lab uses a **shared folder**:
 * VM Settings → Options → Shared Folders

Files needed: 
* Splunk Enterprise installer, Splunk Universal Forwarder installer, Sysmon, the SwiftOnSecurity config, Splunk Add-on for Microsoft Windows, Splunk Add-on for Sysmon. 

<br><br>

## 3. Windows 10 VM Configuration (Victim)

The victim is intentionally weak so there is something to attack. Record exactly what you changed:

| Setting | Value | Why |
|---|---|---|
| Local user password | `A very weak password` | Brute-force target | 
| RDP | `Enabled` | Port 3389 target |
| SMB file sharing | `Enabled` | Port 445 target |
| Windows Firewall | `On, with rules listed below` | Must be on to generate 5157/5152 events |
| Defender | `Enabled` | Windows Defender Logs used in LOLBin Abuse Attempt Detection (ID 1116/1117) |

<br><br>

## 4. Windows audit policy

Windows does not log network filtering decisions by default. These two subcategories produce the events that make port-scan detection possible.

Check the current state (record it as the "before"):

```powershell
auditpol /get /subcategory:"Filtering Platform Connection"
auditpol /get /subcategory:"Filtering Platform Packet Drop"
```

Enable both:

```powershell
auditpol /set /subcategory:"Filtering Platform Connection" /success:enable /failure:enable
auditpol /set /subcategory:"Filtering Platform Packet Drop" /success:enable /failure:enable
```

![Windows Audit Policy Config](images/filter-packetdrop.png)

* After checking the current state again, both subcategories should have a status of "Success and Failure"

| Event ID | Meaning |
|---|---|
| 5156 | Connection allowed |
| 5157 | Connection blocked |
| 5152 | Packet dropped |

Ensure that the firewall is on in powershell using:

```powershell
Get-NetFirewallProfile | Select Name, Enabled
```
* Output Display:\
![Windows Firewall Check](images/Windows-firewall-check.png)

<br><br>

## 5. Sysmon

Sysmon is a Microsoft Sysinternals service that logs process creation, network connections, file creation, and registry changes. We use Sysmon since Windows doesn't record these logs on its own.

Download Sysmon, and run this command in Administrator Powershell:

```powershell
.\sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

Update the config later with `.\sysmon64.exe -c sysmonconfig-export.xml`.

Verify that Sysmon is working using Powershell:

```powershell
Get-Service Sysmon64
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```
* Outputs should return that Sysmon is running, and show that logs are being recorded:
![Verify that Sysmon is working](images/sysmon-verification.png)


Event Viewer path: **Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**.

**Why a config file:** without one Sysmon logs very little. The SwiftOnSecurity config is a well-known community baseline. It filters some events, which matters later when judging what Sysmon can and cannot detect.

<br><br>

## 6. Splunk Enterprise

1. Install Splunk Enterprise on the Windows VM.
2. Open the web UI in a **modern browser** at `http://localhost:8000`. The default browser in some Windows images lacks `Object.hasOwn`, which blanks several Splunk pages (see troubleshooting page)
3. Allow app installs through the UI by adding `splunk_config_files/splunk/limits.conf` to `C:\Program Files\Splunk\etc\system\local\`.
4. Restart Splunk after configuration changes:

```powershell
"C:\Program Files\Splunk\bin\splunk.exe" restart
```

### Add-ons

An add-on teaches Splunk how to parse, ingest, and normalize raw data from Windows and Microsoft Sysmon.

Installed:
- Splunk Add-on for Microsoft Windows (`Splunk_TA_windows`)
- Splunk Add-on for Sysmon (`Splunk_TA_microsoft_sysmon`)

Install through **Apps → Manage Apps → Install app from file**, or from the command line (more reliable here):

```
cd "C:\Program Files\Splunk\bin"
splunk.exe install app "C:\Temp\<addon-file>.tgz" -auth <user>:<password>
splunk.exe restart
```

After installing, confirm both are enabled in Splunk Search:

```
| rest /services/apps/local | search title="*windows*" OR title="*sysmon*" | table title, version, disabled
```
* Output:
![Splunk Add-on search outputs](images/splunk-addons.png)


### Indexes
Create Indexes for Windows Events and Sysmon:

| Index | Contents |
|---|---|
| `wineventlog` | Security, System, Application, PowerShell logs |
| `sysmon` | Sysmon Operational log |

Confirm that both indexes are there (Settings → Data → Indexes):
![Confirm Indexes](images/splunk_indexes.png)



### Universal Forwarder

The forwarder is a lightweight agent that reads logs and sends them to Splunk Enterprise. It runs on the same VM as Splunk Enterprise, so the pipeline mirrors a real deployment (agent to indexer) and can later be pointed at a separate Splunk machine.

| Item | Value |
|---|---|
| Version | `10.9.0.3` |
| Install path | `C:\Program Files\SplunkUniversalForwarder` |
| Receiving port on Splunk Enterprise | `9997` (Settings → Forwarding and receiving → Configure receiving) |

<br>

Confirm that the file **`inputs.conf`** is exactly the same as in [this inputs.conf](splunk_config_files/splunk/inputs.conf)
* Add **Sysmon** and **Microsoft Defender** stanzas
* Add `index= <Correlating Index>` to each stanza

<br><br>

## 7. Verification checklist

| # | Check | Command / search | Pass |
|---|---|---|---|
| 1 | Connectivity | `ping <Windows_IP>` from Kali | Replies, or `nmap -Pn` shows host up |
| 2 | Disk space | `Get-PSDrive C` in PowerShell | 5 GB+ free |
| 3 | Splunk running | `cd Program Files/Splunk/bin/splunk.exe status` in CMD | `splunkd is running` |
| 4 | Indexes exist | `\| eventcount summarize=false index=* \| dedup index \| table index` in Splunk Search | `wineventlog`, `sysmon` listed |
| 5 | Add-ons enabled | `\|rest /services/apps/local \| search title="*windows*" OR title="*sysmon*" \| table title, version, disabled` in Splunk Search | `disabled=0` |
| 7 | Sysmon running | `Get-Service Sysmon64` in PowerShell | Running |
| 8 | Sysmon data in Splunk | `index=sysmon \| head 5` in Splunk Search | Events with `Image`, `CommandLine` |
| 9 | Windows data in Splunk | `index=wineventlog \| stats count by sourcetype` in Splunk Search | Recent events |
| 10 | Network audit events | `index=wineventlog (EventCode=5156 OR EventCode=5157 OR EventCode=5152) \| head 5` in Splunk Search | Events present |
| 11 | Data is current | `index=sysmon OR index=wineventlog \| stats latest(_time) by index` in Splunk Search | Within the last minute or two |
| 12 | Forwarder connected | `index=_internal source=*metrics.log* group=tcpin_connections \| stats count by hostname` in Splunk Search | Forwarder host listed |

**Time range:** run these with a fixed range such as "Last 24 hours", not "All time (real-time)".

Take a **snapshot** of both VMs once everything passes for pre-attack baseline and backup



