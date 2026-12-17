# Suspicious Login Activity Investigation

A SOC L1 portfolio project investigating unusual authentication activity in Splunk using synthetic Windows Security event data.

## Investigation summary

The investigation focused on authentication events associated with user `rthompson`.

- `10.10.2.101`: 104 successful and 46 failed login events.
- `203.0.113.50`: 314 failed and 6 successful login events.
- The high volume of failures followed by a small number of successful logins from `203.0.113.50` may indicate a brute-force attempt followed by successful authentication.
- **Severity:** High
- **Priority:** High
- **MITRE ATT&CK:** T1110 — Brute Force (Credential Access)
- **Disposition:** Escalated for further investigation.

This project uses synthetic lab data. `203.0.113.50` is a documentation-only IP address, not a real attacker attribution.

## Repository contents

- [Incident summary](incident-summary.md)
- [Screenshots](screenshots/) — investigation evidence (to be added)
- [SPL queries](spl-queries/) — queries used during the investigation (to be added)
- [Logs](logs/) — sanitized synthetic lab data (to be added)

## Tools

- Splunk Enterprise
- Windows Security event logs
- Sysmon (supporting lab data)

## Scope and limitations

The observed authentication pattern warrants further review, but the available findings do not independently confirm account compromise. Process-creation events reviewed in the lab were not temporally correlated with the suspicious authentication activity.
