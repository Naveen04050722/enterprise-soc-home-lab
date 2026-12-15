# IR-005: Windows Brute-Force Detection — Custom Wazuh Rule

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | IR-005 |
| Title | Windows Repeated Failed Logon Detection |
| Severity | High — Wazuh Level 10 |
| Status | Detection validated — controlled lab simulation |
| Endpoint | windows11-host |
| Agent ID | 001 |
| Account | SOC_LAB_TEST |
| Detection Rule | 100101 |
| Windows Event ID | 4625 |
| MITRE ATT&CK | T1110 — Brute Force |
| Detection Time | 2026-12-14 21:43:18 UTC |

## 2. Executive Summary

A controlled authentication-failure simulation was performed against a temporary Windows local test account named `SOC_LAB_TEST`.

Repeated incorrect network authentication attempts generated Windows Security Event ID 4625. The Wazuh agent collected these events and forwarded them to the Wazuh manager.

Custom rule 100100 detected individual failed logons. Custom correlation rule 100101 identified five failed logons for the same account within a 120-second window and generated a Level 10 alert.

The detection was successfully validated end to end.

## 3. Technical Details

- Windows endpoint: `windows11-host`
- Computer name: `Alpha`
- Account tested: `SOC_LAB_TEST`
- Windows event: 4625
- Logon type: 3 (Network)
- Authentication package: NTLM
- Failure status: `0xC000006D`
- Failure substatus: `0xC000006A`
- Wazuh decoder: `windows_eventchannel`

## 4. Detection Logic

### Rule 100100 — Individual Failed Logon

- Parent rule: 60122
- Severity: Level 8
- Purpose: Detect individual Windows authentication failures.

### Rule 100101 — Repeated Failed Logons

- Parent matching rule: 100100
- Severity: Level 10
- Frequency: 5
- Timeframe: 120 seconds
- Correlation field: `win.eventdata.targetUserName`
- MITRE ATT&CK: T1110

Alert description:

> Possible brute-force activity: 5 failed Windows logons for the same account within 120 seconds.

## 5. Investigation Findings

The test generated multiple Windows Security Event ID 4625 records for `SOC_LAB_TEST`.

The Wazuh alert confirmed:

- Five matching failed authentication events were correlated.
- The same username was involved.
- The events were received from `windows11-host`.
- Wazuh generated rule 100101 at Level 10.
- The alert included MITRE ATT&CK technique T1110.

The captured events included loopback addresses (`127.0.0.1` and `::1`) and an IPv6 link-local address (`fe80::b088:9378:949:391c`). No public external source IP was shown in the captured records. This was an authorized lab simulation, not a confirmed external attack.

## 6. Evidence

- Windows Security Event ID 4625 records.
- Wazuh individual failure alerts (rule 100100).
- Wazuh correlation alert (rule 100101).
- JSON evidence: `IR-005-brute-force-alert.json`.

## 7. Response Recommendations

For a real-world investigation:

1. Identify the affected account and endpoint.
2. Review authentication activity and source addresses.
3. Check whether successful logons followed the failures.
4. Review related account and endpoint activity.
5. Escalate confirmed suspicious activity according to incident response procedures.
6. Consider account protection measures and access restrictions where justified.

## 8. Conclusion

The custom Wazuh Windows authentication detection rules were successfully validated.

The lab demonstrated Windows Security event collection, SIEM alert generation, multi-event correlation, severity assignment, and MITRE ATT&CK mapping.

**Final result: Custom brute-force detection rule 100101 successfully triggered during a controlled test.**
