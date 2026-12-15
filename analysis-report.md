# 📊 Technical Analysis Report
## Network Traffic Analysis — Metasploitable2 Lab

| Field | Details |
|---|---|
| Date | March 22, 2026 |
| Analyst | Lovedip Singh |
| Environment | VirtualBox lab with host-only target network and NAT connectivity for the Kali VM |
| Classification | Educational — NOT Production |

---

## 1. Executive Summary

A network traffic analysis was conducted against a deliberately vulnerable target (Metasploitable2) using Wireshark and Nmap from a Kali Linux attack platform.

The assessment identified 21 open ports, 3 critical findings, 7 high-severity findings and captured 2,626 packets of network traffic demonstrating common network activity in a controlled lab environment.

**Overall Risk Rating: 🔴 CRITICAL**

### Assessment Metrics

| Metric | Value |
|---|---:|
| Total Packets Captured | 2,626 |
| Open Ports Discovered | 21 |
| Critical Findings | 3 |
| High Severity Findings | 7 |
| Overall Risk Rating | 🔴 CRITICAL |

### Top 5 Most Important Findings

1. vsftpd 2.3.4 backdoor — CVE-2011-2523.
2. Unauthenticated root shell service on port 1524.
3. Unencrypted remote shell protocols (rexec/rlogin/rsh).
4. Network-accessible database services (MySQL and PostgreSQL).
5. Telnet enabled — credentials transmitted in plaintext.

---

## 2. Scope

| Field | Details |
|---|---|
| Target | Metasploitable2 (`192.168.56.102`) |
| Scope | Single host — all ports and services |
| Authorization | Isolated lab environment — no third-party systems involved |
| Excluded | Exploitation, credential access and post-exploitation |
| Test Type | Black-box service enumeration and traffic analysis |

---

## 3. Methodology

### 3.1 Network Discovery

| Field | Details |
|---|---|
| Tool | Nmap 7.95 |
| Command | `sudo nmap -sn 192.168.56.0/24` |
| Purpose | Identify live hosts on the host-only lab network |
| Result | Live hosts discovered, including Metasploitable2 at `192.168.56.102` |

### 3.2 Service Detection

| Field | Details |
|---|---|
| Tool | Nmap 7.95 |
| Command | `sudo nmap -sV 192.168.56.102` |
| Purpose | Identify open ports and service versions on the target |
| Result | 21 open ports identified |

### 3.3 Traffic Capture

| Field | Details |
|---|---|
| Tool | Wireshark 4.6 |
| Interface | `eth0` (NAT-facing) |
| Duration | Full lab session |
| Packets Captured | 2,626 |

**Network Configuration Note**

The Kali VM used two network interfaces:

- `eth0` — NAT (`10.0.2.0/24`).
- `eth1` — Host-only (`192.168.56.0/24`).

Wireshark capture was conducted on `eth0` and provides supplementary packet-analysis context.

Definitive target findings for `192.168.56.102` are derived from Nmap service detection output.

---

## 4. Findings

### 4.1 Port Scan Detection

During Nmap service enumeration, scan-related TCP SYN activity was observed during the lab session.

In standard TCP service detection:

- Open ports typically respond with SYN/ACK packets.
- Closed ports typically respond with TCP RST packets.
- DNS PTR reverse lookup queries may be generated during enumeration.

This is a common port-scanning pattern that many IDS/IPS rulesets are designed to detect and alert on.

### 4.2 Critical Services Identified

#### Finding 1: vsftpd 2.3.4 (CVE-2011-2523)

| Field | Details |
|---|---|
| Port | `21/tcp` |
| Risk | 🔴 CRITICAL |
| CVE | CVE-2011-2523 |
| Observed | FTP service identified as vsftpd 2.3.4 |

**Description**

This version is historically associated with CVE-2011-2523 — a backdoor introduced when the vsftpd download server was compromised.

The backdoor can trigger a root shell on port 6200 when a specific smiley-face character is sent in the FTP username.

**Validation Status:** Version-based identification only. The exploit was not executed in this lab.

**Remediation:** Remove the affected version immediately and replace it with a supported, patched alternative or disable FTP.

#### Finding 2: Metasploitable Root Shell

| Field | Details |
|---|---|
| Port | `1524/tcp` |
| Risk | 🔴 CRITICAL |
| Observed | Nmap identified the Metasploitable root shell service |

**Description**

In Metasploitable2, this service is intentionally exposed to provide unauthenticated root shell access.

**Validation Status:** Exploit validation was not performed in this lab.

**Remediation:** Disable the service and block network access to port 1524.

#### Finding 3: Unencrypted Remote Shell Protocols

| Field | Details |
|---|---|
| Ports | `512`, `513`, `514` |
| Services | rexec, rlogin, rsh |
| Risk | 🔴 CRITICAL |

**Description**

These protocols transmit data, including credentials, in plaintext. They are deprecated and should not be exposed on modern networks.

**Remediation:**
- Disable rexec, rlogin and rsh.
- Replace legacy remote administration with SSH.
- Monitor for attempts to use insecure remote access protocols.

#### Finding 4: Samba Vulnerability

| Field | Details |
|---|---|
| Ports | `139`, `445` |
| Risk | 🔴 HIGH |
| Observed | Legacy Samba 3.X service |

**Description**

Samba 3.X is a legacy software version associated with multiple CVEs. Version-specific validation is required to confirm exploitability.

**Remediation:** Upgrade to a supported Samba version and restrict SMB access to trusted hosts.

#### Finding 5: Network-Accessible Database Services

| Field | Details |
|---|---|
| Ports | `3306` (MySQL), `5432` (PostgreSQL) |
| Risk | 🔴 HIGH |

**Description**

Both database services were network-accessible from the scanning host.

Exposing database services increases the attack surface and may allow unauthorized access if weak credentials or legacy configurations exist.

**Remediation:**
- Restrict access through firewall rules.
- Allow connections only from trusted application servers.
- Enforce strong authentication.
- Disable unnecessary remote database access.

---

## 5. Wireshark Analysis

Wireshark captures in this lab were collected on the NAT-facing interface and are presented as supplementary packet-analysis context.

Target-host exposure findings are supported primarily by Nmap scan results.

### 5.1 ARP Traffic

**Observations:**

- ARP request/reply activity was observed on the local VM network.
- No ARP spoofing was detected.
- MAC addresses remained consistent throughout the observed session.

### 5.2 DNS Traffic

**Observations:**

- Multiple PTR (reverse DNS) lookups were observed during Nmap service enumeration.
- Service enumeration separately identified the target's DNS service as BIND 9.4.2, an outdated version.
- No evidence of DNS tunneling was identified in the packet capture.

### 5.3 TCP SYN Pattern

**Observations:**

- Multiple TCP SYN probes were observed across destination ports during service enumeration.
- The pattern is consistent with standard Nmap service detection behavior.
- This is a common port-scan signature that IDS/IPS systems are designed to detect.

---

## 6. Risk Summary

| Finding | Severity | CVE | Remediation |
|---|---|---|---|
| vsftpd 2.3.4 backdoor | CRITICAL | CVE-2011-2523 | Upgrade immediately |
| Root shell on port 1524 | CRITICAL | N/A | Remove immediately |
| rexec/rlogin/rsh | CRITICAL | N/A | Disable — use SSH |
| Samba 3.X | HIGH | Multiple | Upgrade |
| MySQL exposed | HIGH | N/A | Restrict to trusted hosts |
| PostgreSQL exposed | HIGH | N/A | Restrict to trusted hosts |
| Telnet enabled | HIGH | N/A | Disable — use SSH |
| Apache 2.2.8 | HIGH | Multiple | Upgrade |
| UnrealIRCd | HIGH | CVE-2010-2075 | Remove or upgrade |
| VNC exposed | HIGH | N/A | Restrict access |

---

## 7. Limitations

| Limitation | Impact |
|---|---|
| Version-based identification only | Some findings rely on banner data — exploit validation was not performed |
| Wireshark captured on NAT interface | Packet evidence is supplementary and does not directly show target-host traffic |
| Single scan session | Dynamic or intermittent services may not have been captured |
| Lab environment | Findings apply to Metasploitable2 specifically, not a production system |

---

## 8. Conclusion

The target system (Metasploitable2) demonstrates numerous legacy and insecure services that are historically associated with severe compromise risk, including potential unauthenticated root access and plaintext credential exposure.

In a real environment, systems with similar weaknesses would represent a critical security risk and require immediate remediation.

This analysis demonstrates the importance of:

1. Regular vulnerability scanning and patch management.
2. Network traffic monitoring using tools like Wireshark.
3. Service hardening and removal of legacy protocols.
4. Network segmentation and firewall rules.
5. The principle of least privilege.

All findings were identified in an isolated lab environment for educational purposes only.

---

**Report Classification:** Educational — NOT Production

**Project:** Wireshark Network Analysis Lab

**Tools:** Kali Linux | Nmap | Wireshark | Metasploitable2
