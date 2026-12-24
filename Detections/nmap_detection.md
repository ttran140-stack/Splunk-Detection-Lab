
# Nmap Scan Detection
<br>

| Category | Value |
| :--- | :--- |
| **MITRE ATT&CK** | [T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) |
| **Tactic** | Discovery |
| **Attacker** | Kali Linux VM (`<Attacker_IP>`) |
| **Target** | Windows 10 VM (`<Victim_IP>`) |
| **Log Source** | Windows Security Log, `index=wineventlog` |
| **Main Event** | 5152 (packet dropped by Windows Firewall) |

## Summary
I ran an Nmap port scan from Kali Linux to my Windows 10 VM, then detected it in Splunk. The search for the detection looks for the behavior of a scan; the search looks for a single source trying for many ports on the victim machine.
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

* **Next:**
```bash
sudo nmap -Pn -p 445 <Victim_IP>
```
This is a SYN port scan for TCP port 445 to check if SMB can be reached even without an ICMP ping.

<br>

* **If the last nmap SYN scan works, Search in Splunk:**
```
index=wineventlog SourceAddress="Attacker_IP" | table _time, EventCode, SourceAddress, DestPort
```
A row showing at least **one DestPort with 445** confirms that end-to-end network logging functions correctly.

<br>

### Results:
![Pre-scan Nmap Results](../images/nmap-windowsdetection.png)
* The first nmap ping scan shows that the ping went through successfully, with 1 IP scanned in 0.08 seconds
* The second SYN 445 port scan shows that port 445 is open

<br>

**Confirm End-to-End Logging Through Splunk:**
![Pre-scan 445 SPL search](../images/splunk-search-port445.png)

<br><br>

## Attack Simulation
* Actual Scan From Kali Linux VM to Windows VM:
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

### Results:
![Final Nmap Scan](../images/actual-nmap-scan.png)
* Open Ports:
    * 135/tcp → Remote Procedure Call
    * 139/tcp → NetBIOS Session Service
    * 445/tcp → HyperText Transfer Protocol Secure
    * 3389/tcp → Remote Desktop Protocol
    * 8000/tcp → HTTP Alternate

<br><br>

# Detection
```spl
index=wineventlog EventCode=5152
| stats dc(DestPort) as ports_tried by SourceAddress
| where ports_tried > 20
```
| Script | Purpose |
| :--- | :--- |
| `index=wineventlog EventCode=5152` | Captures traffic that Windows Firewall dropped|
| `stats dc(DestPort) as ports_tried by SourceAddress` | Counts **each different** port each IP source tried, but failed|
| `where ports_tried > 20` | Filters sources (IPs) that have 20+ attempted, but failed distinct port scans |

<br>

### Results:
![Splunk Nmap Detection](../images/spl-detection-search-nmap.png)
* Returns Kali Linux (Attacker) VM IP address (192.168.20.12) with 995 counted failed port scans

<br><br>

## Investigation:
Now that there's a suspicious IP source, the next issue is finding out what traffic Windows Firewall let through.

```spl
index=wineventlog EventCode=5156 SourceAddress="<Suspect_IP>"
| stats count by DestPort
```
| Script | Purpose |
| :--- | :--- |
| `index=wineventlog EventCode=5156` | Captures traffic with allowed connections|
| `SourceAddress="<Suspect_IP>` | Filters to capture traffic only from a specific suspected IP |
| `stats count by DestPort` | Lists distinct ports (DestPort) that the source connected to, and amount of times the IP connected to it (count) |

### Result:
![Splunk Search for Successful Port Scans](../images/nmap-detection-spl.png)

