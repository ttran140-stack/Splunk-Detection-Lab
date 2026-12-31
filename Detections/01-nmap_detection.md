
# Nmap Scan Detection
<br>

| Category | Details |
| :--- | :--- |
| **MITRE ATT&CK** | [T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) & [T1595: Active Scanning](https://attack.mitre.org/techniques/T1595/)|
| **Tactic** | Discovery/Reconnaissance |
| **Attacker** | Kali Linux VM (`192.168.20.12`) |
| **Target** | Windows 10 VM (`<192.168.20.13>`) |
| **Log Source** | Windows Security Log, `index=wineventlog` |
| **Main Event** | ID 5152 (packet dropped by Windows Firewall) |

## Summary
Ran an Nmap port scan from Kali Linux to Windows 10 VM, then detected it in Splunk. The search for the detection looks for the behavior of a scan; the search looks for a single source trying for many ports on the victim machine.
* This scan is more **reconnaissance**, for an attacker to gain a victim's network information before planning an attack

<br><br>

## Before Running...
* **Firewall auditing** enabled for **Filtering Platform Connection** and **Filtering Platform Packet Drop** (see [Project Setup](setup.md), part 4 to configure.)
* **Windows Firewall** turned on
* **LAN Segment** is chosen for both VMs
* Splunk time range picker set to the **last 15 minutes**, and not real-time

<br><br>

## Pre-Scan Measures
* **Ensure that nmap actually reaches the victim machine:** 
```bash
sudo nmap -sn <Victim_IP>
```

This runs a basic ping scan without scanning any ports to check if the victim IP address is reachable from the attacker VM.

<br>

### Next:
```bash
sudo nmap -Pn -p 445 <Victim_IP>
```
This is a SYN port scan for TCP port 445 to check if SMB can be reached even without an ICMP ping.

<br>

### If the last nmap SYN scan works, Search in Splunk:
```
index=wineventlog SourceAddress="Attacker_IP" | table _time, EventCode, SourceAddress, DestPort
```
A row showing at least **one DestPort with 445** confirms that end-to-end network logging functions correctly.

<br>

**Results**:
![Pre-scan Nmap Results](../images/nmap-windowsdetection.png)
* The first nmap ping scan shows that the ping went through successfully, with 1 IP scanned in 0.08 seconds
* The second SYN 445 port scan shows that port 445 is open

<br>

### Confirm End-to-End Logging Through Splunk:
![Pre-scan 445 SPL search](../images/splunk-search-port445.png)

<br><br>

## Attack Simulation
### Actual Scan From Kali Linux VM to Windows VM:
```bash
sudo nmap -n -Pn -sS <Victim_IP>
```
* This script runs a no-DNS and no-ping SYN scan for 1,000 of the most common ports, seeking for open ports

| Script | What it does |
| :--- | :--- |
| `-n` |  Turns off DNS name lookups for IPs, to make scan faster |
| `-Pn` | Perform the scan, even if there's no answer for ping |
| `-sS` | SYN scan; develop a connection to all ports without completing the full 3-Way TCP handshake |
* Since there's no `-p`, it scans the 1,000 most common ports

**Results:**
![Final Nmap Scan](../images/actual-nmap-scan.png)
* Open Ports:
    * 135/tcp → Remote Procedure Call
    * 139/tcp → NetBIOS Session Service
    * 445/tcp → Microsoft-DS SMB (Server Message Block)
    * 3389/tcp → Remote Desktop Protocol
    * 8000/tcp → HTTP Alternate

<br><br>

## Detection ✅🔍
* Time Range Picker in all of these Splunk Searches are set to **In the past 15 minutes**

### In Splunk:
```spl
index=wineventlog EventCode=5152
| stats dc(DestPort) as ports_tried by SourceAddress
| where ports_tried > 20
```
| Script | Purpose |
| :--- | :--- |
| `index=wineventlog EventCode=5152` | Captures traffic that Windows Firewall **dropped**|
| `stats dc(DestPort) as ports_tried by SourceAddress` | Counts **each distinct** port each IP source tried, but failed|
| `where ports_tried > 20` | Filters sources (IPs) that have 20+ attempted, but failed distinct port scans |

<br>

**Results:**
![Splunk Nmap Detection](../images/spl-detection-search-nmap.png)
* Returns Kali Linux (Attacker) VM IP address (192.168.20.12) with 995 counted failed port scans

<br><br>

## Investigation:
Now that there's a suspicious IP source, the next issue is finding out what traffic Windows Firewall let through.

<br>

### In Splunk:
```spl
index=wineventlog EventCode=5156 SourceAddress="<Suspect_IP>"
| stats count by DestPort
```
| Script | Purpose |
| :--- | :--- |
| `index=wineventlog EventCode=5156` | Captures traffic with **allowed connections**|
| `SourceAddress="<Suspect_IP>` | Filters to capture traffic only from a specific suspected IP |
| `stats count by DestPort` | Lists distinct ports (DestPort) that the source connected to, and amount of times the IP connected to it (count) |

**Results:**
![Splunk Search for Successful Port Scans](../images/nmap-detection-spl.png)
* Shows that there were 5 distinct ports that were allowed connection coming from the suspect IP (192.168.20.12)
    *Are exactly the same port numbers as the **open ports** shown in the nmap scan results

<br><br>

## Analyst Assessment 
* **Who:** User "**trant**"
* **What happened:** A host within the lab scanned user trant's machine for 1,000 ports within a small amount of time, finding 5 that were open.
* **When**: `2026-12-23 01:15:18` UTC
* **Severity:** Medium: System not compromised, but a reconnaissance suggest an upcoming attack.
* **Verdict:** True positive: since attack was simulated for project purposes

<br><br>

## Next Steps
* Confirm if the source IP is an authorized scanner (not a false positive)
* Investigate if the source IP has done anything else, such as checking for a **brute force attack** 
    * Contain the source, and isolate trant's machine if the source has access to trant's machine
* Block open ports that don't need to be open
* Block the source IP if it's not authorized

<br><br>

## Limitations/False Positives
* **Vulnerability scanners and monitoring tools** 
    * These useful tools can look exactly like an unauthorized scan which can result in false positives. List of authorized scanners need to be gone over when detecting scans.
* **Filtering based on > 20 ports** 
    * For a small lab, this works. Tuning would be required for a real enterprise network.
* **A slow Nmap Scan can avoid detection** 
    * The search only counts ports inside a 15 minute time-frame. Time frame has to be extended.
* **Sysmon logs are not enough** 
    * Sysmon ties network events to processes which means dropped probes are not recorded. Searches using Windows Event Logs index (`wineventlog`) can detect dropped probes (Event ID 5157/5152)

<br><br>

## Lessons Learned
* Field names in SPL searches must match the raw data. Ex: "SourceAddress"
* Use effective behavioral searches for specific attacks
* More tuning for more searches is necessary for real enterprise networks
