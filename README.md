# Splunk-Detection-Lab

## Purpose 📌
* Create a virtualized lab to be able to learn more about realistic cyber-attacks and to get hands-on experience with Splunk.

<br><br>

## Repository Architecture
```
Splunk-Detection-Lab/
├── README.md                                   # Project Overview
├── setup.md                                    # Details on setting up/configuring the lab
├── troubleshooting_log.md                      # Issues ran into, and how it was fixed
│
├── Detections/                                 
│   ├── 01-nmap_detection.md                    # Nmap Scan Detection Report
│   ├── 02-bruteforce_detection.md              # Bruteforce Attack Detection Report
│   ├── 03-suspicious_powershell_detection.md   # Encoded PowerShell Execution Detection Report
│   ├── 04-LOLBin_detection.md                  # LOLBin Abuse Attempt using certutil Detection Report
│   └── 05-log_clearing_detection.md            # Windows Security Log Clearing Detection Report
│
├── splunk_config_files/                        # Splunk File Configuration used for this Lab
│   ├── splunk/
│   │   ├── indexes.conf                        # Creates both indexes (wineventlog and sysmon)
│   │   ├── inputs.conf                         # Filter out which events to ingest
│   │   └── limits.conf                         # Allows to install app within Splunk
│   └── splunkuniversalforwarder/
│       └── outputs.conf                        # Sends log data to Splunk through port 9997
│
└── images/                                     
```

<br><br>

## Objectives 🎯
* **Splunk Deployment**: Configure/Deploy Splunk Enterprise for log ingestion on Windows and Sysmon Events.
* **Vulnerable Endpoint**: Windows 10 VM with Sysmon deployment to capture detailed network activity
* **Threat Simulation**: Perform common cyber attack techniques from an attacker VM to a monitored victim VM.
* **Detection**: Use refined SPL querying to detect valid attack logs, mapped to MITRE ATT&CK Framework.
* **Learn**: Gain hands-on skills and knowledge to be able to use Splunk Enterprise/other tools and perform simple TTPs.

<br><br>

## Project Architecture 🧱
![Project Architecture](images/project-architecture.png)

* **Hypervisor**: VMWare Workstation Pro 17
* **Network Configuration**: Isolated LAN segment (SOC1-network, 192.168.20.x /24) for attack simulation, with temporary NAT for installation/baseline documentation
    * **Tools**: Splunk Enterprise, Sysmon, Splunk Universal Forwarder
    * **Indexes**: `wineventlog`, `sysmon`
    * **Virtual Machines**:
        * **Victim VM**: Monitored Windows 10 machine, with Splunk Enterprise server for log ingestion
        * **Attacker VM**: Kali Linux Machine
            * Tools: Nmap, Hydra, FreeRDP, Base64, Python, wevtutil

<br><br>

## Network Telemetry/Log Sources 🛜 
| Log Source | Index | Purpose |
| :--- | :--- | :--- |
| **Sysmon** | `sysmon` | Process creation (Event ID 1), network connections (Event ID 3) |
| **Windows Security Logs** | `wineventlog` | Authentication events (4624, 4625), firewall/filtering platform connections (5156), WFP packet drop (5152), and clearing of security logs (1102) |
| **Microsoft Defender Logs** | `wineventlog` | Threat Detection and Remediation Action to Threat events (1116, 1117) |

<br><br>

## Detection Instances 🔎
| # | Attack | MITRE ATT&CK | Main Events | Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [**Nmap Scan**](Detections/01-nmap_detection.md) | [T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) | Windows Security 5152, 5156 | ✅ Detected |
| 2 | [**Brute Force Attack**](Detections/02-bruteforce_detection.md) | [T1110: Brute Force](https://attack.mitre.org/techniques/T1110/) | Windows Security 4624, 4625 | ✅ Detected |
| 3 | [**Suspicious PowerShell**](Detections/03-suspicious_powershell_detection.md) | [T1059.001: PowerShell](https://attack.mitre.org/techniques/T1059/001/) | Sysmon 1, 3 | ✅ Detected |
| 4 | [**LOLBin Abuse Attempt (certutil.exe)**](Detections/04-LOLBin_detection.md) | [T1105](https://attack.mitre.org/techniques/T1105/), [T1218](https://attack.mitre.org/techniques/T1218/) | Sysmon 1, 3; Microsoft Defender 1116/1117 | ✅ Detected (blocked) |
| 5 | [**Log Clearing**](Detections/05-log_clearing_detection.md) | [T1685.005](https://attack.mitre.org/techniques/T1685/005/) | Windows Security 1102 | ✅ Detected |

<br><br>

## Skills Demonstrated 💡
* **Splunk Exposure/Deployment**: Installed Splunk Enterprise, created indexes, set up log collection with a Universal Forwarder, and got familiarized with Splunk Enterprise Environment
* **Windows Logging**: Enabled firewall auditing and deployed Sysmon
* **SPL Querying**: Used `stats`, `dc`, and `where` to find real detections from raw log data.
* **Attack Simulation**: Ran controlled, simulated scans/attacks through Kali Linux VM
* **Threat Mapping**: Mapped attack simulations to MITRE ATT&CK
* **Proper Documentation**: Wrote up walkthroughs/different reports for each detection (Attack Simulation, Analyst Assessment, Next Steps, etc.)
* **Troubleshooting**: Worked through missing data, incorrect field names, low disk space, and other problems

<br><br>

## Lessons Learned 📝
* **Windows doesn't log firewall activity by default.** Auditing has to be turned on via Admin PowerShell before logs can be seen.
* **Field names must match exactly.** A wrong name shows an empty result instead of an error in Splunk, such as `Source_Address` when the data uses `SourceAddress`.
* **Behavior is more reliable than an IP address when using Splunk Search.** An attacker can change their address, but a port scan still has to try many ports.
* **Thresholds need tuning.** More than 20 ports works as a starting point in a small lab, but vulnerability scanners or other regular tools could trigger it on a real enterprise network. This in return could cause many false-positives
* **No results from a search doesn't mean nothing happened.** In the LOLBin abuse attempt detection, there were no Sysmon logs found of the event. However, Microsoft Defender recorded the event in its logs
* **SIEM should be on a different machine.** Within a real enterprise environment, SIEMs are kept within a separate isolated network and machine than the rest of the environment to prevent tampering with logs/security operations.
* **More detailed learned lessons:**
    * [Nmap Scan Detection Lessons Learned](Detections/01-nmap_detection.md#lessons-learned)
    * [Brute Force Detection Lessons Learned](Detections/02-bruteforce_detection.md#lessons-learned)
    * [Suspicious PowerShell Detection Lessons Learned](Detections/03-suspicious_powershell_detection.md#lessons-learned)
    * [LOLBin Attempt Detection Lessons Learned](Detections/04-LOLBin_detection.md#lessons-learned)
    * [Log Clearing Detection Lessons Learned](Detections/05-log_clearing_detection.md#lessons-learned)