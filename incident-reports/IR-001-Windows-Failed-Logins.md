# IR-001: Windows Failed Login Detection

## 1. Incident Overview

- **Project:** Enterprise SOC Home Lab
- **Incident ID:** IR-001
- **Host:** Alpha (Windows 11)
- **Wazuh Agent:** `windows11-host`
- **Agent ID:** `001`
- **Windows Event ID:** `4625`
- **Wazuh Rule ID:** `60122`
- **Rule Level:** 5
- **Status:** Historical controlled-test detection documented

## 2. Detection Summary

During the original controlled lab test, four Windows Security Event ID 4625 records were observed.

Event ID 4625 indicates that a logon attempt failed. Wazuh rule `60122` identified the event with the description:

`Logon Failure - Unknown user or bad password`

The original report recorded successful collection and visualization of these events in the Wazuh Dashboard.

## 3. Evidence Collected

| Field | Recorded Value |
|---|---|
| Windows Event ID | 4625 |
| Source IP | 127.0.0.1 |
| Logon Type | 2 – Interactive |
| Subject Account | ALPHA$ |
| Target Account | Not provided in the retained record |
| Authentication Package | Negotiate |
| Process | svchost.exe |
| Failure Status | 0xC000006D |
| Wazuh Rule ID | 60122 |
| Wazuh Rule Level | 5 |

**Evidence note:** These values are transcribed from the original lab investigation. The original raw alert JSON is not currently available in the repository for independent revalidation.

## 4. Investigation

The original investigation documented the following workflow:

1. Windows generated failed authentication events.
2. The Wazuh Agent collected and forwarded the events.
3. The Wazuh Manager processed the records.
4. The Wazuh Dashboard displayed four detection records.
5. The recorded source address was `127.0.0.1`, a loopback address, indicating local-origin activity.

The recorded Logon Type 2 represents an interactive logon attempt.

The available historical details do not establish a remote source or unauthorized access.

## 5. MITRE ATT&CK Mapping

The installed Wazuh rule `60122` includes a built-in MITRE ATT&CK mapping to:

- **T1531 – Account Access Removal**

This mapping is present in the installed Wazuh ruleset, but it does not accurately describe an ordinary failed-logon event. It is documented here as the rule's supplied metadata, not as a confirmed behavioral classification.

- **T1110 – Brute Force** may be considered as an investigation hypothesis if repeated failed attempts indicate possible password guessing.
- The four historical failures alone do not establish brute-force activity.
- No adversarial technique is confirmed by this test.

## 6. Impact Assessment

No account compromise or unauthorized access was demonstrated.

This was a controlled authentication-monitoring exercise. The available evidence demonstrates failed-logon detection, not a successful intrusion.

## 7. Recommendations

1. Monitor repeated failed logons by account and endpoint.
2. Correlate failed logons with subsequent successful authentication events.
3. Investigate unusual source addresses and authentication patterns.
4. Review account activity when repeated failures occur.
5. Escalate only when additional evidence supports suspicious activity.

## 8. Conclusion

The original Enterprise SOC Home Lab test documented Windows Event ID 4625 collection and Wazuh rule `60122` alert visualization.

The exercise demonstrated the basic failed-login monitoring workflow. The original raw alert records and endpoint-specific screenshots were not retained in the current repository, so the historical event details cannot be independently revalidated.

**Result:** Historical basic failed-login detection documented; evidence-retention limitation acknowledged.

## 9. Evidence and Limitations

- The original report records four failed-login events.
- No dedicated Agent 001 screenshot or raw JSON alert for IR-001 is currently retained in the repository.
- Screenshots under `screenshots/windows11-2/` belong to Agent 002 and are not used as evidence for this incident.
- The raw JSON file `evidence/IR-005-brute-force-alert.json` belongs to IR-005 and must not be presented as IR-001 evidence.
- The built-in T1531 mapping is documented as Wazuh rule metadata, not as a validated MITRE classification for this event.
