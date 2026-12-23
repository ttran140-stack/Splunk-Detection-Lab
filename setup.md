# Configuration and Setup Walkthrough

This guide documents how this lab was set up to collect detection logs from Splunk, and why they were set up in this way.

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
| Attacker IP | `192.168.20.13` |
| Splunk | Splunk Enterprise 10.6.1.1 |
| Forwarder | Splunk Universal Forwarder |

**Network isolation:** the goal is to keep attack traffic contained, so that there is no leakage to the host machine. A VMware LAN segment is VM-to-VM only (no internet, no host access), so Splunk is used from a browser inside the Windows VM (`http://localhost:8000`).


## 2. Moving files into an offline VM

A LAN segment has no internet, so this lab uses a **shared folder**:
 * VM Settings → Options → Shared Folders

Files needed: 
* Splunk Enterprise installer, Splunk Universal Forwarder installer, Sysmon, the SwiftOnSecurity config, Splunk Add-on for Microsoft Windows, Splunk Add-on for Sysmon. 


## 3. Windows 10 VM Configuration (Victim)

The victim is intentionally weak so there is something to attack. Record exactly what you changed:

| Setting | Value | Why |
|---|---|---|
| Local user password | `A very weak password` | Brute-force target |
| RDP | `Enabled` | Port 3389 target |
| SMB file sharing | `Enabled` | Port 445 target |
| Windows Firewall | `On, with rules listed below` | Must be on to generate 5157/5152 events |
| Defender | `Off` | Affects some scenarios |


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

Event Viewer path: **Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**.

**Why a config file:** without one Sysmon logs very little. The SwiftOnSecurity config is a well-known community baseline. It filters some events, which matters later when judging what Sysmon can and cannot detect.


## 6. Splunk Enterprise

1. Install Splunk Enterprise on the Windows VM.
2. Open the web UI in a **modern browser** at `http://localhost:8000`. The default browser in some Windows images lacks `Object.hasOwn`, which blanks several Splunk pages (see troubleshooting page)
3. Allow app installs through the UI by adding `config/limits.conf` to `C:\Program Files\Splunk\etc\system\local\`.
4. Restart Splunk after configuration changes:

```powershell
"C:\Program Files\Splunk\bin\splunk.exe" restart
```

### Add-ons

An add-on teaches Splunk how to parse a data source (field extractions, sourcetypes, CIM field names). It does not collect data; `inputs.conf` does that.

Installed:
- Splunk Add-on for Microsoft Windows (`Splunk_TA_windows`)
- Splunk Add-on for Sysmon (5.0.1)

Install through **Apps → Manage Apps → Install app from file**, or from the command line (more reliable here):

```
cd "C:\Program Files\Splunk\bin"
splunk.exe install app "C:\Temp\<addon-file>.tgz" -auth <user>:<password>
splunk.exe restart
```

If the app already exists, add `-update 1`. Confirm both are enabled:

```
| rest /services/apps/local | search title="*windows*" OR title="*sysmon*" | table title, version, disabled
```

### Indexes

| Index | Contents |
|---|---|
| `wineventlog` | Security, System, Application, PowerShell logs |
| `sysmon` | Sysmon Operational log |

**Why separate indexes:** faster searches, cleaner organization, and independent retention. Create them under **Settings → Indexes**, or use `config/indexes.conf` in `etc\system\local`.

### Inputs

`config/inputs.conf` goes in `C:\Program Files\Splunk\etc\system\local\`. Edit it in an **Administrator** Notepad (right-click → Run as administrator) or Program Files will block the save. Check that the file name is not `inputs.conf.txt`.

Check what Splunk loaded:

```
"C:\Program Files\Splunk\bin\splunk.exe" btool inputs list WinEventLog --debug
```

Restart Splunk after saving.

### Universal Forwarder

The forwarder is a lightweight agent that reads logs and sends them to Splunk Enterprise. It runs on the same VM as Splunk Enterprise, so the pipeline mirrors a real deployment (agent to indexer) and can later be pointed at a separate Splunk machine.

| Item | Value |
|---|---|
| Version | `<version>` |
| Install path | `C:\Program Files\SplunkUniversalForwarder` |
| Receiving port on Splunk Enterprise | `9997` (Settings → Forwarding and receiving → Configure receiving) |
| Forwarder output | `config/outputs.conf` (sample) |
| Logs the forwarder collects | `<list the WinEventLog stanzas>` |
| Logs Splunk Enterprise collects directly | `<none, to avoid duplicates>` |

Rules that prevent common problems:

1. **Collect each log with one component only.** If both the forwarder and Splunk Enterprise read the Security log, every event is indexed twice and counts are inflated. Put the `WinEventLog` stanzas from `config/inputs.conf` in the **forwarder's** `etc\system\local\inputs.conf` and remove them from Splunk Enterprise's (or the reverse).
2. Receiving must be enabled on Splunk Enterprise or the forwarder's events go nowhere.
3. The forwarder service needs sufficient rights to read the Security log (Local System by default).

Verify the forwarder is connected and nothing is duplicated:

```
index=_internal source=*metrics.log* group=tcpin_connections | stats count by hostname, sourceIp
index=wineventlog earliest=-24h | stats count by host, source, EventRecordID | where count > 1
```

The first search should list the forwarder. The second should return no rows.

## 7. Verification checklist

Run these before any attack and screenshot the results.

| # | Check | Command / search | Pass |
|---|---|---|---|
| 1 | Connectivity | `ping <windows-ip>` from Kali | Replies, or `nmap -Pn` shows host up |
| 2 | Disk space | `Get-PSDrive C` | 5 GB or more free |
| 3 | Splunk running | `splunk.exe status` | `splunkd is running` |
| 4 | Indexes exist | `\| eventcount summarize=false index=* \| dedup index \| table index` | `wineventlog`, `sysmon` listed |
| 5 | Add-ons enabled | REST search above | `disabled=0` |
| 6 | Inputs loaded | `btool inputs list WinEventLog --debug` | All five stanzas present |
| 7 | Sysmon running | `Get-Service Sysmon64` | Running |
| 8 | Sysmon data in Splunk | `index=sysmon \| head 5` | Events with `Image`, `CommandLine` |
| 9 | Windows data in Splunk | `index=wineventlog \| stats count by sourcetype` | Recent events |
| 10 | Network audit events | `index=wineventlog (EventCode=5156 OR EventCode=5157 OR EventCode=5152) \| head 5` | Events present |
| 11 | Data is current | `index=sysmon OR index=wineventlog \| stats latest(_time) by index` | Within the last minute or two |
| 12 | Forwarder connected | `index=_internal source=*metrics.log* group=tcpin_connections \| stats count by hostname` | Forwarder host listed |
| 13 | No duplicate events | duplicate search in the Universal Forwarder section | No rows |
| 14 | Field names confirmed | `index=wineventlog EventCode=5156 earliest=-24h \| head 100 \| fieldsummary \| table field, count` | `SourceAddress`, `DestPort`, `Direction` present |

**Time range:** run these with a fixed range such as Last 24 hours, not "All time (real-time)". See [field-reference.md](field-reference.md) for field names.

Take a **snapshot** of both VMs once everything passes (for example `pre-scan-baseline`).


Other ways to reduce volume: disable the 5156 audit when not testing, set `current_only = 1` in `inputs.conf`, run `cleanmgr`, or expand the virtual disk in VMware.

## 9. Optional hardening

Splunk warns when `allowedDomainList` is empty in `alert_actions.conf` (it controls which email domains alerts may send to). It does not affect the lab. To silence it:

```
[email]
allowedDomainList = example.com
```

## 10. Snapshot log

| Snapshot | VM | Date | State |
|---|---|---|---|
| `<name>` | Windows | `<date>` | `<description>` |
| `<name>` | Kali | `<date>` | `<description>` |
