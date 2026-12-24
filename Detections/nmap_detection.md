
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

| Script | What it does |
| :--- | :--- |
| `-n` |  Turns off DNS name lookups for IPs, to make scan faster |
| `-Pn` | Perform the scan, even if there's no answer for ping |
| `-sS` | SYN scan; develop a connection to all ports without completing the full 3-Way TCP handshake |
* Since there's no `-p`, it scans the 1,000 most common ports

### Results:
![Final Nmap Scan](../images/actual-nmap-scan.png)
