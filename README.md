🔍 Wireshark Network Analysis Lab
Wireshark Kali Linux Nmap Security Blue Team

Hands-on network traffic analysis lab using Wireshark and Nmap against a deliberately vulnerable target (Metasploitable2) in an isolated VirtualBox environment. Demonstrates real SOC analyst workflows: port scan detection, service enumeration, vulnerability identification, and structured security reporting.

🧪 Lab Environment
Component	Details
Attacker	Kali Linux 2025 (VirtualBox VM)
Target	Metasploitable2 — 192.168.56.102
Tools	Wireshark 4.6, Nmap 7.95
Network	Isolated VirtualBox host-only network (192.168.56.0/24)
Network configuration: The Kali VM used two interfaces — eth0 (NAT, 10.0.2.0/24) for general VM connectivity and eth1 (host-only, 192.168.56.0/24) for communication with Metasploitable2. All target findings are derived from Nmap enumeration of 192.168.56.102. Wireshark captures demonstrate packet analysis workflow and protocol-level visibility.

📋 Executive Summary
Network traffic analysis against Metasploitable2 identified 21 open ports, 3 critical findings, and 7 high-severity findings across 2,626 captured packets. Critical findings include a known backdoored FTP binary (CVE-2011-2523), an unauthenticated root shell service, and multiple legacy plaintext remote access protocols exposing credentials to any network observer.

Metric	Value
Total Packets Captured	2,626
Open Ports Discovered	21
Critical Findings	3
High Severity Findings	7
Overall Risk Rating	🔴 CRITICAL
Nmap Scan Results

🔵 SOC Analyst Workflow
Typical network investigation scenario this lab replicates:

Anomalous traffic detected in SIEM → analyst opens packet capture
Wireshark filter applied → isolate relevant protocol (TCP SYN, ARP, DNS)
SYN packet pattern identified → port scan investigation opened
ARP table reviewed → check for MAC-to-IP inconsistencies (MITM indicator)
Nmap service scan run → identify exposed services and software versions
CVEs cross-referenced → assess exploitability and business impact
Risk ratings assigned → findings documented with remediation steps
Report submitted → attached to incident ticket as evidence
🔬 Service Enumeration Results
sudo nmap -sV 192.168.56.102
Port	Service	Version	Risk
21/tcp	FTP	vsftpd 2.3.4	🔴 CRITICAL
22/tcp	SSH	OpenSSH 4.7p1	🟡 MEDIUM
23/tcp	Telnet	Linux telnetd	🔴 HIGH
25/tcp	SMTP	Postfix smtpd	🟡 MEDIUM
53/tcp	DNS	ISC BIND 9.4.2	🟡 MEDIUM
80/tcp	HTTP	Apache 2.2.8	🔴 HIGH
139/tcp	NetBIOS	Samba 3.X-4.X	🔴 HIGH
445/tcp	SMB	Samba 3.X-4.X	🔴 HIGH
512/tcp	rexec	netkit-rsh rexecd	🔴 CRITICAL
513/tcp	rlogin	rlogind	🔴 CRITICAL
514/tcp	rsh	rshd	🔴 CRITICAL
1099/tcp	Java-RMI	GNU Classpath	🔴 HIGH
1524/tcp	bindshell	Metasploitable root shell	🔴 CRITICAL
2049/tcp	NFS	2-4 (RPC)	🟡 MEDIUM
3306/tcp	MySQL	5.0.51a	🔴 HIGH
5432/tcp	PostgreSQL	8.3.0-8.3.7	🔴 HIGH
5900/tcp	VNC	Protocol 3.3	🔴 HIGH
6000/tcp	X11	access denied	🟡 MEDIUM
6667/tcp	IRC	UnrealIRCd	🔴 HIGH
8009/tcp	AJP13	Apache Jserv	🟡 MEDIUM
8180/tcp	HTTP	Apache Tomcat	🔴 HIGH
📡 Wireshark Analysis
Wireshark ARP DNS Capture

Filters Applied
Filter	Purpose
tcp.flags.syn == 1 && tcp.flags.ack == 0	Isolate SYN packets — identifies port scan activity
tcp.flags.reset == 1	TCP RST packets — closed port responses
arp	ARP traffic — check for cache poisoning indicators
dns	DNS queries — detect tunneling or suspicious lookups
ip.addr == 192.168.56.102	Filter target-specific traffic
Observations
TCP SYN packets to sequential destination ports confirmed classic Nmap scan signature in packet capture
SYN/ACK responses visible on open ports; TCP RST on closed ports — consistent with expected scan behavior
ARP request/reply activity observed — MAC-to-IP mappings remained consistent, no spoofing detected
DNS PTR lookups generated during Nmap service enumeration — normal scan behavior
ICMPv6 multicast traffic observed as standard local network discovery behavior
🚨 Critical Findings
Finding 1 — vsftpd 2.3.4 Backdoor (CVE-2011-2523)
Severity: 🔴 CRITICAL | Port: 21/tcp

vsftpd 2.3.4 was distributed after the official vsftpd download server was compromised in 2011. An attacker injected a backdoor that triggers an unauthenticated root shell on port 6200 when a smiley face string is sent in the FTP username. This is a supply-chain compromise baked into the binary — not a misconfiguration.

Remediation: Remove vsftpd 2.3.4 immediately. Replace with a current patched version or disable FTP and use SFTP over SSH.

Finding 2 — Unauthenticated Root Shell (Port 1524)
Severity: 🔴 CRITICAL | Port: 1524/tcp

Metasploitable2 intentionally exposes a bindshell providing unauthenticated root access. Any host that can reach this port has immediate full system access with no credentials required.

Remediation: Disable immediately. This service has no legitimate production use case.

Finding 3 — Legacy Plaintext Remote Access Protocols
Severity: 🔴 CRITICAL | Ports: 512, 513, 514

rexec, rlogin, and rsh transmit all data — including credentials — in cleartext. Any network observer with Wireshark can capture usernames and passwords in real time. These protocols were deprecated in favor of SSH in the 1990s.

Remediation: Disable all three. Enforce SSH for all remote access.

Finding 4 — Telnet Enabled
Severity: 🔴 HIGH | Port: 23/tcp

Telnet transmits all session data including credentials in plaintext. Credentials are visible in a single Wireshark TCP stream follow.

Remediation: Disable Telnet. Replace with SSH.

Finding 5 — Network-Accessible Database Services
Severity: 🔴 HIGH | Ports: 3306, 5432

MySQL and PostgreSQL are reachable from the scanning host with no apparent network-level restriction. Database services should never be exposed beyond the application tier.

Remediation: Bind both services to localhost (127.0.0.1) or restrict via firewall to trusted application servers only.

🗺️ MITRE ATT&CK Mapping
Technique	ID	Lab Relevance
Network Service Discovery	T1046	Nmap port and service enumeration
Exploit Public-Facing Application	T1190	vsftpd CVE-2011-2523, Apache 2.2.8
Valid Accounts	T1078	Plaintext credential exposure via Telnet/rsh
Network Sniffing	T1040	Wireshark packet capture demonstration
Exploitation of Remote Services	T1210	Metasploitable root shell, rexec/rlogin/rsh
🛡️ Remediation Summary
Finding	Priority	Action
vsftpd 2.3.4 backdoor	Immediate	Remove and replace or disable FTP
Root shell port 1524	Immediate	Disable service
rexec/rlogin/rsh	Immediate	Disable — replace with SSH
Telnet	High	Disable — replace with SSH
Exposed databases	High	Bind to localhost or restrict by firewall
Legacy Apache/Tomcat	Medium	Upgrade to supported versions
VNC exposed to network	Medium	Restrict access or require VPN
🏅 Skills Demonstrated
Network packet capture and analysis with Wireshark
Service enumeration and vulnerability identification with Nmap
CVE research and risk rating
MITRE ATT&CK mapping
Structured security reporting with remediation recommendations
📁 Repository Structure
Wireshark-Network-Analysis-Lab/
├── README.md
├── screenshots/
│   ├── nmap-scan-results.webp
│   ├── nmap-wireshark-sidebyside.webp
│   └── wireshark-arp-dns.webp
└── .gitignore
⚠️ Disclaimer
This lab was conducted in an isolated VirtualBox environment against a deliberately vulnerable target (Metasploitable2). All activities were performed for educational purposes only. Never perform these activities against systems you do not own or have explicit written permission to test.
