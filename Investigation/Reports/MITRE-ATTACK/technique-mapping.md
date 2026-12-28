MITRE ATT&CK Technique Mapping
Project: Failed Login Attempt Detection
1. Tactic

Credential Access

2. Technique

Brute Force

3. Technique ID

T1110

4. Description

Brute Force is a technique where an attacker attempts to gain access to an account by repeatedly guessing passwords or credentials.

5. Detection Method
Monitor Windows Event ID 4625.
Identify repeated failed authentication attempts.
Analyze source IP addresses and targeted usernames.
Investigate suspicious login patterns using IBM QRadar.
6. Security Tools
IBM QRadar
VirusTotal
AbuseIPDB
Windows Security Logs
7. Recommended Mitigation
Enable Multi-Factor Authentication (MFA).
Implement account lockout policies.
Monitor unusual authentication activity.
Investigate suspicious source IP addresses.
Reference

MITRE ATT&CK: https://attack.mitre.org/techniques/T1110/
