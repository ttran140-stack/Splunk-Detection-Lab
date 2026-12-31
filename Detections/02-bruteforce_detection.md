# Brute Force Attack Detection

<br>

| Category | Details |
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
* **Make a test account to brute force** (in this case user `test` with password `testaccount9`)
<img src="../images/show_new_localacc.png" alt="Splunk Search Results" width="510" length="396">
<br>

* **Ensure RDP is enabled** while also making sure the test account is also on Remote Desktop Users localgroup
* **Logon Auditing is On** to ensure that logs for failed/successful logins will be recorded (should be *Success and Failure*)
    * Should be automatically on

<br>

![Add 'test' to RD localgrop/ensuring Logon Auditing is On](../images/add_rdp_localgroup.png)

<br><br>

## Attack Simulation

### First create a list of guessed password in a .txt file in Kali Linux:
```
cd ~
nano passwords.txt
```
![Guessed Passwords List](../images/kali_txt_passwords.png)
* And then `Ctrl+X`, then `Y` (yes), then `Enter` to **save**

<br>

### Confirm that RDP is reachable to Windows VM:
```bash
nmap -n -p 3389 <WINDOWS_IP>
```
* Should show that port 3389 is **open**

<br>

### Run the Hydra Command to test password list against the actual test account credentials:
```bash
hydra -t 4 -V -l <Target_Account_Name> -P ~/passwords.txt rdp://<Victim_IP>
```
* This goes through all of the passwords in the list of the .txt file, and will **show in green** if the right password is guessed.

| Script | What it does |
| :--- | :--- |
| `-t 4` | Lowers attempts at a time to 4, to prevent RDP connection drops |
| `-V` | Shows each attempt as it runs |
| `-l` | Attempted username |
| `-P` | The password list .txt file |
| `rdp://<Victim_IP>` | Targets RDP on a host's IP |

<br>

**Results:**

![Hydra Command Results](../images/hydra_bruteforce.png)
* This shows that the host with an IP of `192.168.20.13` and an account name of `test` is confirmed to have `testaccount9` as the password.

<br><br>

## Detection ✅🔍
* Time Range Picker in all of these Splunk Searches are set to **In the past 15 minutes**

### In Splunk:
```
index=wineventlog EventCode=4625
| stats count by IpAddress
```
* This search counts failed logins by each distinct IP Address that attempts to login
**Results:**
![Failed Logins by IP Analysis](../images/bruteforce_search1.png)
* In this instance, only **1 IP Address** (Kali Linux VM) `192.168.20.12`, is detected to have **5 failed logins**
    * Real brute force attacks would have dozens to hundreds of failed logins, not just a couple

<br>

### Search to Reveal Only Brute Force Attacks:
```spl
index=wineventlog EventCode=4625
| stats count by IpAddress, TargetUserName
| where count >= 5
```
* Counts failed login attempts based on IP Address and the UserName that's targetted (`trant`).

| Line | What it does |
| :--- | :--- |
| `index=wineventlog EventCode=4625` | Filters traffic to only failed logins |
| `stats count by IpAddress, TargetUserName` | Counts login failures by distinct source and account |
| `where count >= 5` | Only retains sources that have 5 failed logins or more  |

<br>

**Results:**
![Failed Login Detection](../images/bruteforce_search2.png)
* Again, this search detects only **1 IP Address** (Kali Linux VM) 192.168.20.12, that **targets user `trant`** and **failed to login 5 or more times**.
    * Due to the context of the lab, the threshold is 5 or more. For real SOC environments, the threshold would likely to be much higher than 5

<br><br>

## Investigation
* Confirm if this brute force attack **succeeded or not**

<br>

### In Splunk:
```spl
index=wineventlog (EventCode=4624 OR EventCode=4625) IpAddress="<SUSPECT_IP>"
| stats count(eval(EventCode=4625)) as failures, count(eval(EventCode=4624)) as successes by IpAddress, TargetUserName
```

| Line | What it does |
| :--- | :--- |
| `index=wineventlog (EventCode=4624 OR EventCode=4625) IpAddress="<Suspect_IP>` | Filters traffic to failed (4625) or successful (4624) logins by the suspect IP |
| `stats count(eval(EventCode=4625)) as failures, count(eval(EventCode=4624)) as successes by IpAddress, TargetUserName` | Counts failed logins by the suspect IP, and name the column '`failures`'. Do the same for successful logins, named '`successes`' |
* `eval()` is used to be able to run 2 different searches (`failures`/`successes`) at the same time, without having to run another search or tune a complex search

<br>

**Results:**
![Bruteforce Success Investigation](../images/bruteforce_search3.png)
* This search displays that **1 IP Address** (Kali Linux VM) `192.168.20.12`, detected to have **5 failed logins** with **1 successful login**

<br><br>

## Analyst Assessment
* **Who:** User `trant`
* **What happened:** A single source attempted 5 failed logins to user account `trant` before successfully logging in, which exhibits a brute force login.
* **When**: `17:46:25  2026-12-23` UTC
* **Severity:** High: Account with priveleges is potentially compromised since there is a successful login.
    * If there's no successful login, Severity is Medium
* **Verdict:** True positive: Since attack was simulated for project purposes

<br><br>

## Next Steps
* If the account is compromised, disable it. If not, then reset to a strong password.
* Block the suspected source IP
* End active sessions on the compromised account and escalate this issue as a compromised account
* Check if there was any damage done on the user account after successful login, and perform forensics to preserve digital evidence
* Use policies/implementations of stronger passwords, MFA, RDP restrictions, and account lockout to harden access to user accounts

<br><br>

## Limitations/False Positives
* **Attacker Using Many Different Source IPs**
    * Hides the actual source of the attack, which can prevents mitigation
* **Password Spraying**
    * The second search in detections to *only reveal brute force attacks* has a threshold of 5 or more failed logins. Password spraying can avoid this search.
* **Low-and-Slow Brute Force Attack**
    * Slower guessing can go over the "in the past 15 minutes" time range for searches, which stays under failed login count threshold (missed detection)
* **Saved and outdated automatic password attempts**
    * Some automated software/background sessions may attempt to login using old saved passwords which can result in back to back login failures.

<br><br>

## Lessons Learned
* Threshold of searches depends on the environment, and real SOC environments most likely need further tuning
* More sophisticated brute force attacks will most likely use different IP addresses, which creates more difficulty blocking the source IP.
* Always check if there was a success after detecting a likely brute force attack
* Expand time frame search window to search for low-and-slow brute force attacks