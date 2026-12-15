# 🔍 Wireshark Network Analysis Lab

![Wireshark](https://img.shields.io/badge/Wireshark-Packet%20Analysis-blue)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Attacker-blue)
![Nmap](https://img.shields.io/badge/Nmap-Network%20Scanning-green)
![Security](https://img.shields.io/badge/Focus-Blue%20Team-red)

Hands-on network traffic analysis lab using **Wireshark** and **Nmap** against a deliberately vulnerable target (Metasploitable2) in an isolated VirtualBox environment.

This project demonstrates practical SOC analyst workflows, including port scan detection, service enumeration, vulnerability identification and structured security reporting.

---

## 🧪 Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux 2025 (VirtualBox VM) |
| Target | Metasploitable2 — `192.168.56.102` |
| Tools | Wireshark 4.6, Nmap 7.95 |
| Network | Isolated VirtualBox host-only network (`192.168.56.0/24`) |

**Network Configuration**

The Kali VM used two network interfaces:

- `eth0` — NAT (`10.0.2.0/24`) for general VM connectivity.
- `eth1` — Host-only (`192.168.56.0/24`) for communication with Metasploitable2.

All target findings are derived from Nmap enumeration of `192.168.56.102`. Wireshark captures demonstrate packet analysis workflows and protocol-level visibility.

---

## 📋 Executive Summary

Network traffic analysis against Metasploitable2 identified **21 open ports**, **3 critical findings** and **7 high-severity findings** across 2,626 captured packets.

Critical findings include a known backdoored FTP binary (CVE-2011-2523), an unauthenticated root shell service and multiple legacy plaintext remote access protocols exposing credentials to network observers.

| Metric | Value |
|---|---:|
| Total Packets Captured | 2,626 |
| Open Ports Discovered | 21 |
| Critical Findings | 3 |
| High Severity Findings | 7 |
| Overall Risk Rating | 🔴 CRITICAL |

---

## 🔵 SOC Analyst Workflow

This lab replicates a typical network security investigation:

1. Anomalous traffic detected in SIEM → analyst opens packet capture.
2. Wireshark filter applied → isolate relevant protocols (TCP SYN, ARP, DNS).
3. SYN packet pattern identified → port scan investigation opened.
4. ARP table reviewed → check for MAC-to-IP inconsistencies (MITM indicators).
5. Nmap service scan performed → identify exposed services and software versions.
6. CVEs researched → assess exploitability and business impact.
7. Risk ratings assigned → document findings with remediation steps.
8. Report submitted → attach findings to an incident ticket as evidence.

---

## 🔬 Service Enumeration Results

Command executed:

```bash
sudo nmap -sV 192.168.56.102
```

| Port | Service | Version | Risk |
|---|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 | 🔴 CRITICAL |
| 22/tcp | SSH | OpenSSH 4.7p1 | 🟡 MEDIUM |
| 23/tcp | Telnet | Linux telnetd | 🔴 HIGH |
| 25/tcp | SMTP | Postfix smtpd | 🟡 MEDIUM |
| 53/tcp | DNS | ISC BIND 9.4.2 | 🟡 MEDIUM |
| 80/tcp | HTTP | Apache 2.2.8 | 🔴 HIGH |
| 139/tcp | NetBIOS | Samba 3.X-4.X | 🔴 HIGH |
| 445/tcp | SMB | Samba 3.X-4.X | 🔴 HIGH |
| 512/tcp | rexec | netkit-rsh rexecd | 🔴 CRITICAL |
| 513/tcp | rlogin | rlogind | 🔴 CRITICAL |
| 514/tcp | rsh | rshd | 🔴 CRITICAL |
| 1099/tcp | Java-RMI | GNU Classpath | 🔴 HIGH |
| 1524/tcp | bindshell | Metasploitable root shell | 🔴 CRITICAL |
| 2049/tcp | NFS | 2-4 (RPC) | 🟡 MEDIUM |
| 3306/tcp | MySQL | 5.0.51a | 🔴 HIGH |
| 5432/tcp | PostgreSQL | 8.3.0-8.3.7 | 🔴 HIGH |
| 5900/tcp | VNC | Protocol 3.3 | 🔴 HIGH |
| 6000/tcp | X11 | access denied | 🟡 MEDIUM |
| 6667/tcp | IRC | UnrealIRCd | 🔴 HIGH |
| 8009/tcp | AJP13 | Apache Jserv | 🟡 MEDIUM |
| 8180/tcp | HTTP | Apache Tomcat | 🔴 HIGH |

---

## 📡 Wireshark Analysis

### Packet Capture Evidence

Add your screenshots to the `screenshots/` directory.

**ARP and DNS Capture**

![Wireshark ARP and DNS Capture](screenshots/wireshark-arp-dns.webp)

### Filters Applied

| Filter | Purpose |
|---|---|
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Isolate SYN packets — identifies port scan activity |
| `tcp.flags.reset == 1` | Identify TCP RST packets — closed port responses |
| `arp` | Inspect ARP traffic and check for cache poisoning indicators |
| `dns` | Inspect DNS queries and detect suspicious lookups |
| `ip.addr == 192.168.56.102` | Filter target-specific traffic |

### Observations

- TCP SYN packets to sequential destination ports confirmed a classic Nmap scan signature in the packet capture.
- SYN/ACK responses were visible on open ports, while TCP RST packets appeared on closed ports.
- ARP request/reply activity was observed. MAC-to-IP mappings remained consistent, with no spoofing detected.
- DNS PTR lookups were generated during Nmap service enumeration.
- ICMPv6 multicast traffic was observed as standard local network discovery activity.

---

## 🚨 Critical Findings

### Finding 1 — vsftpd 2.3.4 Backdoor (CVE-2011-2523)

**Severity:** 🔴 CRITICAL  
**Port:** `21/tcp`

vsftpd 2.3.4 was distributed after the official vsftpd download server was compromised in 2011. An attacker injected a backdoor that triggers an unauthenticated root shell on port 6200 when a specific smiley-face string is sent in the FTP username.

This is a supply-chain compromise embedded in the affected binary rather than a simple configuration issue.

**Remediation:**
- Remove vsftpd 2.3.4 immediately.
- Replace it with a supported and patched version.
- Alternatively, disable FTP and use SFTP over SSH.

### Finding 2 — Unauthenticated Root Shell (Port 1524)

**Severity:** 🔴 CRITICAL  
**Port:** `1524/tcp`

Metasploitable2 intentionally exposes a bindshell providing unauthenticated root access. Any host that can reach this port may obtain immediate full system access without credentials.

**Remediation:**
- Disable the service immediately.
- Block access to port 1524.
- Monitor for unexpected connections to this port.

### Finding 3 — Legacy Plaintext Remote Access Protocols

**Severity:** 🔴 CRITICAL  
**Ports:** `512`, `513`, `514`

rexec, rlogin and rsh transmit data, including authentication information, without modern encryption.

A network observer using Wireshark may capture sensitive information transmitted through these protocols.

**Remediation:**
- Disable rexec, rlogin and rsh.
- Enforce SSH for remote administration.
- Monitor for attempts to use legacy remote access protocols.

### Finding 4 — Telnet Enabled

**Severity:** 🔴 HIGH  
**Port:** `23/tcp`

Telnet transmits session data, including credentials, in plaintext. Credentials may be exposed through packet inspection and TCP stream analysis.

**Remediation:**
- Disable Telnet.
- Replace it with SSH.
- Enforce secure remote administration practices.

### Finding 5 — Network-Accessible Database Services

**Severity:** 🔴 HIGH  
**Ports:** `3306`, `5432`

MySQL and PostgreSQL were reachable from the scanning host without apparent network-level restrictions.

Database services should only be accessible to authorized systems that require database connectivity.

**Remediation:**
- Bind database services to localhost (`127.0.0.1`) when remote access is unnecessary.
- Restrict access through firewall rules.
- Allow connections only from trusted application servers.
- Enforce strong authentication.

---

## 🗺️ MITRE ATT&CK Mapping

| Technique | ID | Lab Relevance |
|---|---|---|
| Network Service Discovery | T1046 | Nmap port and service enumeration |
| Exploit Public-Facing Application | T1190 | vsftpd CVE-2011-2523 and legacy Apache |
| Valid Accounts | T1078 | Potential credential exposure through plaintext protocols |
| Network Sniffing | T1040 | Wireshark packet capture and analysis |
| Exploitation of Remote Services | T1210 | Metasploitable root shell and vulnerable remote services |

---

## 🛡️ Remediation Summary

| Finding | Priority | Recommended Action |
|---|---|---|
| vsftpd 2.3.4 backdoor | Immediate | Remove and replace or disable FTP |
| Root shell port 1524 | Immediate | Disable service and block access |
| rexec/rlogin/rsh | Immediate | Disable and replace with SSH |
| Telnet | High | Disable and replace with SSH |
| Exposed databases | High | Restrict access through firewall |
| Legacy Apache/Tomcat | Medium | Upgrade to supported versions |
| VNC exposed to network | Medium | Restrict access and require secure connectivity |

---

## 🏅 Skills Demonstrated

- Network packet capture and analysis using Wireshark.
- Network scanning and service enumeration using Nmap.
- Vulnerability identification and CVE research.
- Network traffic investigation and protocol analysis.
- TCP/IP fundamentals and packet-level troubleshooting.
- MITRE ATT&CK framework mapping.
- Security risk assessment and prioritization.
- Technical security reporting and remediation recommendations.

---

## 📁 Repository Structure

```text
Wireshark-Network-Analysis-Lab/
│
├── README.md
├── screenshots/
│   ├── nmap-scan-results.webp
│   ├── nmap-wireshark-sidebyside.webp
│   └── wireshark-arp-dns.webp
│
└── .gitignore
```

---

## ⚠️ Disclaimer

This lab was conducted in an isolated VirtualBox environment against a deliberately vulnerable target (Metasploitable2).

All activities were performed for educational purposes only.

Never perform network scanning, vulnerability testing or security assessments against systems you do not own or have explicit written permission to test.

---

**Project Focus:** Network Security | Blue Team | SOC Analysis | Vulnerability Assessment
