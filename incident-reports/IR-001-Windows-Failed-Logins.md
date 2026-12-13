# IR-001: Windows Failed Login Detection

## 1. Incident Overview

- **Project:** Enterprise SOC Home Lab
- **Incident ID:** IR-001
- **Host:** Alpha (Windows 11)
- **Wazuh Agent:** windows11-host
- **Agent ID:** 001
- **Event ID:** 4625
- **Wazuh Rule ID:** 60122
- **Rule Level:** 5
- **Status:** Successfully detected

## 2. Detection Summary

Wazuh successfully detected Windows Security Event ID 4625, indicating a failed logon attempt.

Four failed-login events were observed during controlled testing.

Detection description: `Logon Failure - Unknown user or bad password`.

## 3. Evidence Collected

| Field | Value |
|---|---|
| Event ID | 4625 |
| Source IP | 127.0.0.1 |
| Logon Type | 2 |
| Subject Account | ALPHA$ |
| Target Account | Not provided |
| Authentication Package | Negotiate |
| Process | svchost.exe |
| Failure Status | 0xC000006D |
| Wazuh Rule | 60122 |
| Rule Level | 5 |

## 4. Investigation

- Windows generated failed authentication events.
- Wazuh Agent collected and forwarded the events.
- Wazuh Manager processed the records.
- Wazuh Dashboard displayed four detection records.
- The source address was loopback (127.0.0.1), indicating a local-origin event.

## 5. MITRE ATT&CK

- Potential area for further investigation: T1110 — Brute Force.
- No confirmed adversarial technique is assigned based on this controlled test alone.
- The original Wazuh rule displayed T1531; this mapping requires separate validation.

## 6. Impact Assessment

No compromise was demonstrated. This was a controlled failed-login monitoring exercise.

## 7. Recommendations

1. Monitor repeated failed logins.
2. Investigate unusual authentication patterns.
3. Correlate failed and successful login events.
4. Monitor suspicious account activity.
5. Configure escalation for repeated authentication failures.

## 8. Conclusion

The Enterprise SOC Home Lab successfully demonstrated Windows failed-login event collection, forwarding, processing, and alert visualization using Wazuh.

**Result:** Successful end-to-end detection validation.
