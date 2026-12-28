Source IP Analysis
Objective

To investigate suspicious source IP addresses associated with repeated failed login attempts.

Investigation Details
Event ID: 4625
Event Type: Failed Login Attempt
SIEM Tool: IBM QRadar
Threat Intelligence Tools: VirusTotal and AbuseIPDB
Analysis Performed
Reviewed failed login events in IBM QRadar.
Identified source IP addresses associated with repeated failures.
Analyzed usernames and event timestamps.
Checked suspicious IP reputation using VirusTotal and AbuseIPDB.
Documented findings for further investigation.
Findings

Suspicious login patterns were identified for further investigation. IP reputation checks can help determine whether the activity is potentially malicious or a false positive.

Recommended Actions
Monitor repeated failed login attempts.
Block confirmed malicious IPs according to security policy.
Enable MFA.
Review targeted user accounts.
