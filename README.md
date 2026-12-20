# Splunk-Detection-Lab

## Purpose 📌
* Create a virtualized lab to be able to learn more about realistic cyber-attacks and to get hands-on experience with Splunk.

## Objectives 🎯
* **Splunk Deployment**: Configure/Deploy Splunk Enterprise for log ingestion on Windows and Sysmon Events.
* **Vulnerable Endpoint**: Windows 10 VM with Sysmon deployment to capture detailed network activity
* **Threat Simulation**: Perform common cyber attack techniques from an attacker VM to a monitored victim VM.
* **Detection**: Use refined SPL querying to detect valid attack logs, mapped to MITRE ATT&CK Framework.



## Project Architecture 🧱
* **Hypervisor**: VMWare Workstation Pro 17
* **Network Configuration**: Isolated LAN segment (SOC1-network, 192.168.1.x /24) for attack simulation, with temporary NAT for installation/baseline documentation
    * **Tools**: Splunk Enterprise, Sysmon, Splunk Universal Forwarder
    * **Indexes**: `wineventlog`, `sysmon`
    * **Virtual Machines**:
        * **Victim VM**: Monitored Windows 10 machine, with Splunk Enterprise server for log ingestion
        * **Attacker VM**: Kali Linux Machine
            * Tools: Nmap, Hydra, Metasploit



## Network Telemetry/Log Sources 🛜 
| Log Source | Index | Purpose |
| :--- | :--- | :--- |
| **Sysmon** | `sysmon` | Process creation (Event ID 1), network connections (Event ID 3) |
| **Windows Security Logs** | `wineventlog` | Authentication events (4624, 4625) and firewall/filtering platform connections (5156). | 



## Detection Instances 🔎

1. Nmap Scan

2. Brute Force Attack

3. Suspicious Powershell

4. 