# Vulnerability Assessment: Metasploitable 2 Home Lab

I scanned a deliberately vulnerable virtual machine, verified what the scanners reported, rated each finding and wrote up fixes in priority order. The full write-up is in [`report/`](report/).

**Skills shown:** network discovery, service enumeration, vulnerability scanning, verifying findings, CVSS-based risk rating, remediation advice, report writing.

## Lab

| Machine | Role | Address |
| --- | --- | --- |
| Kali Linux 2026.3 | Scanner | 10.0.5.3 |
| Metasploitable 2 | Target | 10.0.5.6 |

Both run in VirtualBox on an isolated NAT Network (`LabNet`, 10.0.5.0/24). Nothing outside the lab was tested.

## Tools

Nmap 7.99 (discovery, service versions, `vuln` and targeted scripts), Nikto 2.6.1, searchsploit, showmount. See [`commands.md`](commands.md) for every command, in order.

## Results

30 open TCP ports and 16 findings: 6 Critical, 3 High, 6 Medium, 1 Low.

The Critical findings:
- vsftpd 2.3.4 backdoor (CVE-2011-2523), confirmed by Nmap
- Root shell service on port 1524, identified by its banner (not connected to)
- UnrealIRCd backdoor (CVE-2010-2075), confirmed by Nmap's backdoor check
- distccd remote command execution (CVE-2004-2687), confirmed: a test command returned `uid=1(daemon)`
- Java RMI default configuration allowing remote code execution, confirmed by Nmap
- NFS exporting the whole filesystem to every host, confirmed with `showmount -e`

## Method notes

- No exploit was run. A finding is "confirmed" only when a scan or a safe check demonstrated it. Samba (CVE-2007-2447) is confirmed by version only.
- Scores are CVSS v2 base scores from the National Vulnerability Database. Findings without a CVE have no score, and their severity is a judgement of impact and exposure.
- Nmap's `vulners` CVE lists match version numbers and were not checked one by one.

## Repository layout

```
README.md      this file
commands.md    commands used, in order
evidence/      scan output and screenshots (see evidence/README.md)
report/        the assessment report (PDF)
```

## Safety

The target is intentionally insecure. Keep it on an isolated network and never expose it to the internet or a shared LAN.
