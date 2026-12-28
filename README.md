Failed Login Attempt Detection
About the Project

This project focuses on detecting suspicious login activities and potential brute-force attacks using IBM QRadar SIEM.

Project Objectives
Detect repeated failed login attempts.
Monitor Windows Event ID 4625.
Identify suspicious source IP addresses.
Analyze login timestamps and targeted usernames.
Check IP reputation using VirusTotal and AbuseIPDB.
Map attack behavior to MITRE ATT&CK.
Tools Used
IBM QRadar
Windows Security Logs
VirusTotal
AbuseIPDB
MITRE ATT&CK
Investigation Process
1. Log Monitoring

Monitored authentication logs in IBM QRadar to identify repeated failed login attempts.

2. Event Analysis

Analyzed Event ID 4625 and extracted source IP addresses, usernames, and timestamps.

3. Threat Intelligence

Investigated suspicious IP addresses using VirusTotal and AbuseIPDB.

4. MITRE ATT&CK Mapping
Tactic: Credential Access
Technique: Brute Force
Technique ID: T1110
5. Incident Reporting

Prepared an incident report containing investigation findings and recommended mitigation actions.

Recommended Security Measures
Block confirmed malicious IP addresses.
Enable Multi-Factor Authentication (MFA).
Configure account lockout policies.
Monitor suspicious authentication activities.
Review compromised accounts.
Project Purpose

Educational cybersecurity project demonstrating basic SOC Analyst investigation skills.

Disclaimer

This project is intended for educational and defensive cybersecurity purposes only.
