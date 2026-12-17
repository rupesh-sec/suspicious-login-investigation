# Incident Summary: Suspicious Authentication Activity

- **Affected User:** rthompson
- **Source IP 1:** 10.10.2.101 — 104 successful and 46 failed login events.
- **Source IP 2:** 203.0.113.50 — 314 failed and 6 successful login events.
- **Observation:** A high volume of failed authentication attempts was recorded from 203.0.113.50, along with a small number of successful logins. The activity may indicate a brute-force attempt followed by successful authentication.
- **Severity:** High
- **Priority:** High
- **MITRE ATT&CK:** T1110 — Brute Force (Credential Access)
- **Recommended Action:** Escalate for further investigation. Review authentication timelines, source IP activity and successful login events to determine whether the account was compromised.
- **Status:** Escalated for further investigation.
- **Note:** This investigation was performed using synthetic lab data. 203.0.113.50 is a documentation-only IP address.
