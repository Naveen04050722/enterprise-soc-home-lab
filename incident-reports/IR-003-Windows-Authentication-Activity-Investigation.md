# IR-003: Windows Authentication Activity Investigation

## 1. Incident Overview

**Incident Name:** Windows Authentication Activity Investigation  
**Endpoint:** windows11-2  
**Endpoint IP:** 192.168.1.43  
**Hostname:** DESKTOP-FHKDDVV  
**Test Account:** SOC-Test  
**Monitoring Platform:** Wazuh 4.14.11  
**Investigation Date:** December 13, 2026  
**Incident Classification:** Controlled authentication testing  
**Investigation Status:** Evidence collected

## 2. Objective

Investigate successful and failed Windows authentication events collected by Wazuh. Validate Windows Security Event IDs 4624 and 4625 and verify custom detection rules for authentication failures and repeated failed logons.

## 3. Evidence Collected

### Event ID 4624 — Successful Logon

- Target account: SOC-Test
- Logon type: 2 (Interactive)
- Source address: ::1
- Authentication package: Negotiate
- Logon process: seclogo
- Process: C:\Windows\System32\svchost.exe
- Target Logon ID: 0x9faccd4
- Wazuh rule ID: 60118
- Rule level: 3
- MITRE ATT&CK: T1078 — Valid Accounts

### Event ID 4625 — Failed Logon

- Target account: SOC-Test
- Logon type: 2 (Interactive)
- Source address: ::1
- Status: 0xc000006d
- Substatus: 0xc000006a
- Failure reason: Unknown user name or bad password
- Authentication package: Negotiate
- Process: C:\Windows\System32\svchost.exe
- Wazuh custom rule ID: 100100
- Rule level: 8

The substatus 0xc000006a indicates an incorrect password.

### Repeated Failed Logon Detection

- Custom rule ID: 100101
- Rule level: 10
- Detection threshold: 5 events within 120 seconds
- MITRE ATT&CK: T1110 — Brute Force

Wazuh generated the repeated-failure alert after five matching failed authentication events.

## 4. Event Timeline

| Time | Event |
|---|---|
| 08:25:29 | Successful logon (4624) |
| 08:50:55 | Successful logon (4624) |
| 08:51:01–08:51:20 | Repeated failed logons (4625) |
| 08:51:21 | Custom repeated-failure alert (100101) |
| 08:56:09 | Additional failed logon (4625) |

## 5. Analysis

The endpoint generated both successful and failed authentication events for the controlled test account SOC-Test.

The failed logon events contained status 0xc000006d and substatus 0xc000006a, indicating authentication failures associated with an incorrect password.

The repeated-failure rule successfully identified five matching events within its configured 120-second timeframe.

The source address was ::1, the IPv6 loopback address. Therefore, the supplied evidence does not establish a remote source or an external attack.

The successful authentication events demonstrate that Wazuh also collected successful logon activity. Their presence does not establish that the subsequent failures were caused by malicious activity.

## 6. MITRE ATT&CK Mapping

- T1110 — Brute Force: mapped to the repeated failed-logon detection.
- T1078 — Valid Accounts: mapped by Wazuh to the successful logon event.

These mappings describe detection classifications and do not independently prove malicious behavior.

## 7. Investigation Conclusion

The Wazuh SIEM successfully collected and correlated Windows authentication telemetry from the monitored endpoint.

Both built-in and custom detection rules generated alerts as expected during controlled testing.

No evidence supplied in this investigation establishes an external attacker or confirmed compromise.

## 8. Recommendations

1. Continue monitoring Windows authentication events.
2. Review repeated failed-logon alerts alongside successful authentication events.
3. Investigate unexpected account activity and unfamiliar source addresses.
4. Remove temporary test accounts after completing the lab.
5. Retain screenshots and event details as project evidence.

## 9. Evidence Screenshots

### 1. Successful Windows Logon — Event 4624
![Successful Logon](../screenshots/windows11-2/4624-success.png)

### 2. Failed Windows Logon — Event 4625
![Failed Logon](../screenshots/windows11-2/4625-failure.png)

### 3. Custom Detection — Rule 100100
![Rule 100100](../screenshots/windows11-2/rule-100100.png)

### 4. Repeated Failed Logon — Rule 100101
![Rule 100101](../screenshots/windows11-2/rule-100101.png)

### 5. Authentication Timeline
![Authentication Timeline](../screenshots/windows11-2/authentication-timeline.png)

## 10. Skills Demonstrated

- SIEM monitoring and investigation
- Windows Security Event Log analysis
- Authentication failure investigation
- Custom Wazuh detection engineering
- MITRE ATT&CK mapping
- Incident documentation and evidence handling
