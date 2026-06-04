SOC Home Lab – Threat Detection with Splunk SIEM

Summary
I created this home lab to gain hands-on experience with technologies and workflows commonly used in a Security Operations Center (SOC) environment. So this was simple, we setup 2 kali linux VMs for this purpose, one to be a defender which uses splunk and other one to simulate the attacks. At that point I was curious to see if Splunk could understand what the attacker was doing live.
Two of the most common types of lab attacks are simulated: a Nmap port scan, and an SSH brute force. It will then use rsyslog to forward logs from the attacker machine into splunk for initial analysis.
________________________________________
Lab Environment
Module Data
Defender OS Kali Linux SIEM platform Splunk Enterprise 9.4
Attacker OS : Kali Linux VirtualizationVirtualBox by Oracle
Log Forwarding UDP 514 rsyslog
Premise Attacks(Nmap port scan, brute force SSH)
________________________________________
Splunk Configuration
Initially I downloaded Splunk Enterprise and then installed it onto the defender VM:
sudo dpkg -i splunk.deb
sudo /opt/splunk/bin/splunk start --accept-license
I made admin creds and then I navigated to the web interface at:
http://127.0.0.1:8000
________________________________________
Configuring Log Forwarding
I installed rsyslog and told it to send logs to the defender's IP on UDP port 514 to get logs flowing from the attacker VM into Splunk:
echo ". @10.0.2.10:514" | sudo tee -a /etc/rsyslog.conf
sudo systemctl restart rsyslog
I fired a test message to verify it is working:
logger "TEST: Port scan attack from Attacker VM 10.0.2.15"
This logged (processed) port scan attack from Attacker VM 10.0.2.15 which Splunk picked right away - it started telling me that the pipeline works!
________________________________________
Attack Simulation
Nmap Port Scan
From the attacker VM, I performed a SYN scan with service detection against the defender:
nmap -sS -sV 10.0.2.10
The Output from those results revealed the following open ports:
•	8000/tcp – Web Interface for Splunk
•	8089/tcp – Splunk management port
________________________________________
Brute Force Attack on SSH
I performed a credential stuffing attack against SSH using Hydra and the rockyou.txt wordlist:
hydra -l kali -P /usr/share/wordlists/rockyou.txt ssh://10.0.2.10 -t 2 -V -f -I
Hydra tried 14,344,399 password guesses. During the attack window splunk logged 106 failed login events.
________________________________________
Detection of queries
The following are the SPL queries I ran in Splunk to identify the attack activity:
View all incoming syslog event:
index=* sourcetype=syslog
Check the test message received:
index=* "TEST"
Find SSH brute force attempts:
index=* "Failed password"
Total failed attempts:
index=* "Failed password" | stats count as "Total Failed Attempts"
Timeline of the assault:
index=* "Failed password" | timechart count by host
________________________________________
Results
When fully operational, Splunk was ingesting the attack traffic instantaneously. Here is what I found:
•	In the logs of the attacker VM via rsyslog we saw that there were 106 SSH logins failed from ip:10.0.2.15
•	The event clearly pointed out the incoming source IP, port & timestamps
•	I created a custom dashboard to represent the brute force traffic on time
________________________________________
Skills Demonstrated
•	Splunk SIEM deployment and administration
•	SOC monitoring and alert triage
•	SPL queries and real time threat detection
•	Log collection and forwarding through rsyslog
•	Linux system administration
•	Nmap network reconnaissance analysis
•	SSH brute force detection
•	Security dashboard creation
•	Security event investigation and documentation
________________________________________


## Screenshots

### Splunk Installation
![Splunk Installation](screenshots/splunk-installation.png)

### Rsyslog Configuration
![Rsyslog Configuration](screenshots/rsyslog-configuration.png)

### Syslog Log Ingestion
![Syslog Log Ingestion](screenshots/syslog-log-ingestion.png)

### Nmap Scan Results
![Nmap Scan](screenshots/nmap-scan-results.png)

### Hydra SSH Brute Force Attack
![Hydra Attack](screenshots/hydra-bruteforce-attack.png)

### Failed Password Detection
![Failed Password Detection](screenshots/failed-password-detection.png)


