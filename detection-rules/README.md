# Custom Wazuh Detection Rules

This directory documents custom detection rules deployed in the Enterprise SOC Home Lab.

## Windows Authentication Detection

**Configuration file:** `windows-authentication-rules.xml`

**Monitored endpoint:** `windows11-2`
**Agent ID:** `002`
**Operating system:** Windows 11

### Rule 100100 — Windows Failed Logon

| Property | Value |
|---|---|
| Rule ID | 100100 |
| Severity | Level 8 |
| Parent Rule | 60122 |
| Windows Event ID | 4625 |
| Purpose | Detect failed Windows authentication attempts |

**Detection logic:**
- Uses Wazuh rule 60122 as its parent.
- Generates a custom Level 8 alert when the parent rule matches.
- Categorizes the event as a Windows authentication failure.

**Validation evidence:**

A Level 8 alert was generated and verified in Wazuh for a Windows Event ID 4625 event.

Screenshot: `../screenshots/windows11-2/rule-100100.png`

### Rule 100101 — Repeated Authentication Failures

| Property | Value |
|---|---|
| Rule ID | 100101 |
| Severity | Level 10 |
| Frequency | 5 matching events |
| Timeframe | 120 seconds |
| Correlation Field | `win.eventdata.targetUserName` |
| MITRE ATT&CK | T1110 — Brute Force |

**Detection logic:**
- Correlates events matching custom rule 100100.
- Tracks repeated failures for the same target username.
- Identifies a possible brute-force pattern when the configured threshold is reached.

**Important:** This rule indicates possible brute-force activity. It does not independently confirm malicious intent.

**Validation evidence:**

Rule 100101 alert evidence and detailed event information are available:

- `../screenshots/windows11-2/rule-100101.png`
- `../screenshots/windows11-2/rule-100101-details.png`

## Analyst Investigation Notes

Windows Event ID 4625 indicates a failed logon.

The investigated event contained:
- Failure status: `0xC000006D`
- Failure substatus: `0xC000006A`
- Source address: `127.0.0.1`

The substatus indicates an incorrect password. The loopback source address does not establish a remote attack.

## Configuration Reference

The deployed rules are configured in the Wazuh server's:

`/var/ossec/etc/rules/local_rules.xml`

The XML file in this repository is a documentation copy of the two Windows rules, not a replacement for the active server configuration.

## Future Improvements

- Test repeated failed logons using controlled lab activity.
- Correlate failed and successful authentication events.
- Add PowerShell and suspicious process detections.
- Tune alert thresholds to reduce false positives.
- Document additional MITRE ATT&CK techniques.</Writing
