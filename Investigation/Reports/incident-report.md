Incident Investigation Report
1. Incident Overview

Incident Name: Failed Login Attempt Detection

Incident Type: Potential Brute-Force Attack

Severity: To be determined based on investigation

SIEM Tool: IBM QRadar

2. Detection Details

Windows Security Event ID 4625 was analyzed to identify repeated failed login attempts.

3. Investigation

The following details were considered during the investigation:

Source IP Address
Target Username
Event Timestamp
Number of Failed Login Attempts
IP Reputation
4. Threat Intelligence Analysis

VirusTotal and AbuseIPDB were used to investigate suspicious source IP addresses and assess their reputation.

5. MITRE ATT&CK Mapping
Tactic: Credential Access
Technique: Brute Force
Technique ID: T1110
6. Recommended Actions
Block verified malicious IP addresses according to security policy.
Enable Multi-Factor Authentication.
Review targeted user accounts.
Monitor repeated authentication failures.
Implement account lockout policies.
7. Conclusion

The investigation workflow demonstrates how SIEM monitoring and threat intelligence can help identify and investigate potential brute-force login activity.

