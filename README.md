# soc-threat-investigation-lab
Hands-on investigation of 12 simulated cybersecurity incidents using security logs and digital forensics techniques.
# SOC Threat Investigation Lab

## Overview
Completed 12 simulated cybersecurity incident investigations
using the CertInstructor SOC and Digital Forensics training lab.

## Environment
- CertInstructor SOC Log Analysis Lab
- Simulated security incidents
- Authentication, endpoint, firewall, DNS and web server logs

## Investigations

| Incident | Recommended Mitigation |
|---|---|
| SSH Brute Force | SSH keys and rate limiting |
| SQL Injection | Parameterized queries and WAF |
| ARP Spoofing | Dynamic ARP Inspection |
| Malware and C2 | Endpoint isolation and EDR |
| Port Scanning | IDS monitoring and firewall rules |
| DDoS Attack | Traffic filtering and rate limiting |
| Phishing | Email filtering and user awareness |
| Ransomware | System isolation and secure backups |
| Insider Threat | DLP and least privilege |
| Unauthorized USB | Device access controls |
| Web Shell and RCE | File upload restrictions and patching |
| DNS Tunneling | DNS monitoring and filtering |

## Key Findings

### SSH Brute Force
- Source IP: 203.0.113.160
- Failed authentication attempts: 25
- No successful authentication observed from the source.

### SQL Injection
- Source IP: 198.51.100.188
- Suspected tool: sqlmap
- Targeted parameter: id

### Malware Detection
- Malware family: Emotet
- Suspicious file: /tmp/update.exe
- Detection methods: ClamAV and YARA
- File quarantined by antivirus.

### Network Reconnaissance
- Source IP: 198.51.100.183
- Ports scanned: 1024
- Detection method: IDS SYN scan alert

### Ransomware
- Files encrypted: 1847
- File extension: .encrypted
- Ransom note: README_RESTORE.txt

## Skills Demonstrated
- Security log analysis
- Incident triage
- Indicators of compromise identification
- Network security monitoring
- Threat classification
- Digital forensics fundamentals
- Incident response recommendations

## Training Source
https://go.certinstructor.org/labs/soc-log-sim/

## Disclaimer
All investigations were conducted in a simulated training
environment with guided assistance. No production systems
or real organizational data were accessed.
