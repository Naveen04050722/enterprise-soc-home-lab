# Security Detection and Investigation Lab

## 1. Objective

Develop practical SOC skills through centralized Windows endpoint monitoring, security event detection, alert investigation, and incident documentation using Wazuh SIEM.

## 2. Lab Environment

| Component | Technology |
|---|---|
| SIEM | Wazuh 4.14 |
| Server | Ubuntu Server |
| Endpoints | Windows 11 host and Windows 11 VirtualBox VM |
| Endpoint Monitoring | Wazuh Agent |
| Process Monitoring | Sysmon |
| Detection | Built-in and custom Wazuh Rules |

## 3. Implemented Detection Scenarios

### Scenario 1 — Windows Failed Authentication

- Windows Event ID: 4625
- Built-in Wazuh Rule: 60122
- Custom Wazuh Rule: 100100
- Custom severity: Level 8
- Objective: Identify failed Windows authentication attempts.

### Scenario 2 — Repeated Authentication Failures

- Custom Wazuh Rule: 100101
- Severity: Level 10
- Threshold: Five matching events within 120 seconds.
- Correlation field: `win.eventdata.targetUserName`
- MITRE ATT&CK: T1110 — Brute Force

This rule identifies a possible brute-force pattern. Analyst investigation is required before confirming malicious activity.

### Scenario 3 — Sysmon Process Monitoring

Collected Sysmon Operational events include:

- Event ID 1: Process creation.
- Event ID 5: Process termination.

The collected telemetry supports investigation of process execution and parent-child process relationships.

### Scenario 4 — Suspicious Command Prompt Activity

Observed built-in Wazuh Sysmon detections:

- Rule 92032: Suspicious Windows cmd shell execution.
- Rule 92052: Windows command prompt started by an abnormal process.

These are built-in Wazuh rules, not custom rules created by this project.

Alert investigation included examining process paths, command lines, parent processes, and file signature information.

### Scenario 5 — Encoded PowerShell Execution

- Sysmon Event ID: 1 — Process Creation
- Built-in Wazuh Rule: 92057
- Severity: Level 12
- Detection: PowerShell process execution using a Base64-encoded command.
- MITRE ATT&CK: T1059.001 — PowerShell
- Endpoint: Windows 11-2 VirtualBox VM
- Agent ID: 002

A controlled lab simulation executed a harmless Base64-encoded PowerShell command containing the marker `SOC_LAB_POWERSHELL_TEST`.

Wazuh successfully generated an alert using built-in rule 92057. The event was investigated and documented in:

- `incident-reports/IR-006-Encoded-PowerShell-Execution.md`
- `evidence/IR-006-encoded-powershell-alert.json`
- `screenshots/08-IR-006-encoded-powershell-alert.png`

This was an authorized detection test, not a confirmed malicious incident. Rule 92057 is built into Wazuh and was not created by this project.

## 4. Investigation Methodology

For each detection:

1. Identify the alert and rule ID.
2. Identify the affected endpoint.
3. Examine event fields and timestamps.
4. Review related Windows and Sysmon events.
5. Correlate surrounding activity.
6. Assess whether activity is benign, suspicious, or malicious.
7. Record evidence and recommended actions.
8. Document the investigation in an incident report.

## 5. Investigation Evidence

Evidence is maintained in:

- `incident-reports/`
- `evidence/`
- `screenshots/`
- `detection-rules/`

## 6. Planned Improvements

- New local user account creation detection.
- Windows Defender event monitoring.
- Additional process and persistence detections.
- Detection tuning and false-positive reduction.
- Further MITRE ATT&CK coverage.

## 7. Outcome

The lab demonstrates practical Windows endpoint monitoring, Wazuh detection engineering, Sysmon telemetry analysis, authentication and process execution investigation, MITRE ATT&CK mapping, and incident documentation.
