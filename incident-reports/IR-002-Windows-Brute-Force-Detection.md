# IR-002: Windows Brute-Force Detection and Incident Response

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | IR-002 |
| Incident Name | Windows Brute-Force Detection |
| Date | December 13, 2026 |
| Affected Endpoint | windows11-2 |
| Endpoint IP | 192.168.1.43 |
| Target Account | SOC-Test |
| SIEM Platform | Wazuh 4.14.11 |
| Detection Rule | 100101 |
| Alert Level | 10 |
| Windows Event ID | 4625 |
| MITRE ATT&CK | T1110 – Brute Force |
| Incident Classification | Simulated authentication attack |
| Investigation Status | Detection verified; no compromise established |

## 2. Executive Summary

A controlled authentication-failure simulation was performed against a Windows 11 endpoint monitored by Wazuh.

The endpoint generated multiple Windows Security Event ID 4625 records for the test account `SOC-Test`.

A custom Wazuh correlation rule (100101) detected five failed authentication events for the same account within the configured 120-second timeframe.

Wazuh generated a Level 10 alert identifying possible brute-force activity.

The detection was successfully verified. The observed source address was `::1` (IPv6 loopback), indicating local activity rather than evidence of a remote attacker.

No successful unauthorized login or system compromise is established by the evidence collected.

## 3. Detection Details

| Field | Observed Value |
|---|---|
| Wazuh Rule ID | 100101 |
| Rule Level | 10 |
| Rule Frequency | 5 |
| Rule Timeframe | 120 seconds |
| Agent Name | windows11-2 |
| Agent IP | 192.168.1.43 |
| Target Username | SOC-Test |
| Windows Event ID | 4625 |
| Logon Type | 2 |
| Source Address | ::1 |
| Status | 0xc000006d |
| Sub-status | 0xc000006a |
| Process | C:\Windows\System32\svchost.exe |
| Authentication Package | Negotiate |
| MITRE Technique | T1110 |

## 4. Event Analysis

### Windows Event ID 4625

Event ID 4625 indicates that an account failed to log on.

### Authentication status

- `0xc000006d`: Generic logon failure.
- `0xc000006a`: Incorrect password.

### Logon Type

Logon Type 2 represents an interactive logon.

### Source Address

The observed source address was `::1`, which is the IPv6 loopback address.

This indicates local activity on the endpoint and does not identify an external source IP.

### Process Information

The event identified `C:\Windows\System32\svchost.exe` as the caller process. This alone does not establish malicious process activity.

## 5. Detection Timeline

The Windows event records show five failed authentication events:

| Event | Windows event timestamp (UTC) |
|---|---|
| 1 | 16:51:01.994 |
| 2 | 16:51:05.939 |
| 3 | 16:51:08.782 |
| 4 | 16:51:17.481 |
| 5 | 16:51:20.860 |

All five events occurred within approximately 19 seconds.

The custom correlation rule detected the threshold and generated the Level 10 alert.

## 6. MITRE ATT&CK Mapping

| Attribute | Mapping |
|---|---|
| Tactic | Credential Access |
| Technique | T1110 – Brute Force |
| Detection Source | Windows Security Event ID 4625 |
| Detection Platform | Wazuh |
| Custom Rule | 100101 |

This mapping describes the behavior simulated in the lab. It does not prove an actual external brute-force attack.

## 7. Incident Response Procedure

### Phase 1: Identification

- Review the Wazuh Level 10 alert.
- Identify the affected endpoint and target account.
- Confirm the Windows Event ID 4625 records.
- Verify the frequency threshold and timeframe.

### Phase 2: Investigation

- Review the failed authentication events.
- Examine the target account and logon type.
- Inspect source address and process information.
- Check for related successful logons or additional suspicious activity.

### Phase 3: Containment Recommendations

If similar activity is detected in a real environment:

- Validate the activity with the endpoint owner.
- Consider temporarily disabling or restricting an affected account when justified.
- Investigate the originating endpoint or source.
- Apply account lockout and authentication protection policies where appropriate.

No containment action is claimed to have been performed during this lab simulation.

### Phase 4: Recovery and Monitoring

- Confirm the test activity has stopped.
- Review subsequent authentication events.
- Verify endpoint agent connectivity.
- Continue monitoring for repeated authentication failures.

## 8. Detection Evidence

### Rule 100100 – Windows Failed Logon

![Rule 100100](../screenshots/windows11-2/rule-100100.png)

### Rule 100101 – Brute-Force Correlation Alert

![Rule 100101](../screenshots/windows11-2/rule-100101.png)

### Rule 100101 – Detailed Alert

![Rule 100101 Details](../screenshots/windows11-2/rule-100101-details.png)

## 9. Conclusion

The Enterprise SOC Home Lab successfully detected repeated Windows authentication failures using a custom Wazuh correlation rule.

The test demonstrated:

- Windows endpoint log collection.
- Security Event ID 4625 monitoring.
- Custom Wazuh rule development.
- Frequency-based event correlation.
- MITRE ATT&CK mapping.
- Alert investigation and incident documentation.

The detection was successful in a controlled environment. No evidence in this alert establishes a successful compromise or remote attacker.

**Incident Outcome:** Detection verified – controlled lab simulation.

**Project:** Enterprise SOC Home Lab  
**SIEM:** Wazuh 4.14.11  
**Detection Rule:** 100101

## 10. Follow-up Validation – December 15, 2026

### Objective
To revalidate the Windows failed-logon detection and correlation rules using a controlled authentication-failure simulation.

### Test Details

| Field | Result |
|---|---|
| Test Date | December 15, 2026 |
| Endpoint | windows11-2 |
| Test Account | SOC-Lab-Test |
| Windows Event ID | 4625 |
| Custom Detection Rule | 100100 – Level 8 |
| Correlation Rule | 100101 – Level 10 |
| Detection Threshold | 5 failures within 120 seconds |
| MITRE ATT&CK | T1110 – Brute Force |
| Source Address | ::1 (local loopback) |
| Result | PASS |

### Validation Results

- Windows Security Event ID 4625 events were successfully collected by the Wazuh agent.
- Custom rule 100100 generated Level 8 alerts.
- Correlation rule 100101 detected five failed logons for the same account within the configured 120-second window.
- Wazuh generated a Level 10 correlation alert.
- The alert included MITRE ATT&CK technique T1110.
  
### Follow-up Evidence – December 15, 2026

![December 15 Rule 100101 Alert](../screenshots/windows11-2/brute-force-detection-100101.png)

### Conclusion

The December 15 follow-up test successfully revalidated the Windows failed-logon detection pipeline, including event collection, custom rule matching, and frequency-based correlation.

**Note:** The test originated from the local endpoint using the loopback address (::1). It demonstrates controlled local authentication-failure detection, not a confirmed remote brute-force attack.
