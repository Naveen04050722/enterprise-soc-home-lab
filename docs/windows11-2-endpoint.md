# Windows 11 Endpoint Integration — Enterprise SOC Home Lab

## 1. Endpoint Overview

| Property | Details |
|---|---|
| Endpoint Name | windows11-2 |
| Operating System | Windows 11 |
| Agent ID | 002 |
| SIEM Platform | Wazuh 4.14 |
| Agent Status | Active |
| Deployment Type | Physical Windows 11 host |
| Monitoring | Windows Security Events and Sysmon |

## 2. Wazuh Agent Integration

The Windows 11 host was integrated with the centralized Ubuntu-based Wazuh server.

The Wazuh Agent communicates with the manager over TCP port 1514.

Agent connectivity was verified using:
- Windows Wazuh Agent service status.
- TCP connectivity testing.
- Wazuh agent registration and active status.
- Agent log confirmation of successful manager connection.

## 3. Security Event Collection

The endpoint collects:

### Windows Security Events
- Event ID 4624 — Successful logon.
- Event ID 4625 — Failed logon.

### Sysmon Events
- Event ID 1 — Process creation.
- Event ID 5 — Process termination.

Sysmon Operational events are collected through the Wazuh Agent event channel configuration.

## 4. Custom Detection Rules

| Rule ID | Description | Severity |
|---|---|---|
| 100100 | Windows authentication failure | Level 8 |
| 100101 | Repeated authentication failures | Level 10 |

Rule 100101 identifies five matching failed logons for the same target username within 120 seconds.

These detections indicate suspicious authentication patterns and require analyst investigation before malicious activity is confirmed.

## 5. Authentication Event Investigation

**Investigated event:** Windows Event ID 4625

| Property | Value |
|---|---|
| Wazuh Rule ID | 60122 |
| Target Username | User |
| Logon Type | 2 |
| Failure Status | 0xC000006D |
| Failure Substatus | 0xC000006A |
| Source Address | 127.0.0.1 |
| Process | svchost.exe |

The failure substatus indicates an incorrect password.

The loopback source address indicates local-origin event information and does not establish remote attack activity.

The original Wazuh rule generated six alert matches. This does not necessarily establish six distinct malicious attempts.

## 6. SOC Analyst Assessment

The investigation demonstrates successful collection and analysis of Windows authentication events.

Potential explanations include:
- Incorrect user credentials.
- An application or service using outdated credentials.
- Other suspicious authentication activity.

Further correlation is required before assigning a malicious classification.

## 7. Recommended Investigation

- Correlate Events 4624, 4625, 4740 and 4776.
- Review surrounding authentication activity.
- Investigate the process or service associated with the event.
- Check account lockout information.
- Document the final incident classification.

## 8. Evidence and Screenshots

### Agent Registration
![Agent Registration](../screenshots/windows11-2/agent-registration.png)

### Failed Login Alert
![Failed Login Alert](../screenshots/windows11-2/failed-login-alert.png)

### Windows Security Event 4625
![Windows Event 4625](../screenshots/windows11-2/windows-event-4625.png)

### Wazuh Agent Service
![Wazuh Agent Running](../screenshots/windows11-2/wazuh-agent-running.png)

## 9. Project Outcome

Successfully integrated the Windows 11 host with the centralized Wazuh SIEM environment.

Verified Windows authentication event collection, Sysmon telemetry ingestion, custom authentication detection rules, and endpoint monitoring.

The lab demonstrates practical SOC monitoring, detection engineering, alert investigation, and incident documentation.
