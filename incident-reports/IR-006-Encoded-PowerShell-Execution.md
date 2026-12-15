# IR-006: Encoded PowerShell Execution Detection

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | IR-006 |
| Title | Encoded PowerShell Execution Detection |
| Severity | High (Wazuh Level 12) |
| Status | Investigated - Controlled Lab Test |
| Endpoint | windows11-2 |
| Wazuh Agent ID | 002 |
| Detection Source | Sysmon Event ID 1 |
| Wazuh Rule ID | 92057 |
| MITRE ATT&CK | T1059.001 - PowerShell |

## 2. Executive Summary

A controlled test was performed to validate detection of encoded
PowerShell execution on the Windows 11-2 endpoint.

A harmless PowerShell command was Base64-encoded and executed using
the -EncodedCommand parameter. Sysmon recorded the process creation
event, and Wazuh successfully generated a Level 12 alert using its
built-in rule 92057.

The test command printed the marker:
SOC_LAB_POWERSHELL_TEST

This was an authorized lab simulation, not a confirmed malicious incident.

## 3. Technical Evidence

- Endpoint: windows11-2
- Agent ID: 002
- Windows event source: Microsoft-Windows-Sysmon
- Sysmon event ID: 1 (Process Create)
- Event record ID: 131184
- Process: powershell.exe
- Execution flags: -NoProfile -EncodedCommand
- Wazuh rule: 92057
- Wazuh severity: Level 12
- MITRE technique: T1059.001 (PowerShell)
- Alert timestamp: 2026-12-15T10:20:34.404+0000

## 4. Detection Analysis

Wazuh rule 92057 identified a PowerShell process spawning another
PowerShell process that executed a Base64-encoded command.

The event included process creation details, command-line arguments,
parent process information, user context, integrity level, and SHA256
file hash.

The alert was confirmed in:

- /var/ossec/logs/archives/archives.json
- /var/ossec/logs/alerts/alerts.json

## 5. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| PowerShell | T1059.001 | Command and Scripting Interpreter: PowerShell |

Encoded PowerShell is an execution pattern that can be abused by
attackers to obscure commands. Its presence alone does not prove
malicious activity.

## 6. Investigation and Response

Recommended analyst actions:

1. Review the complete PowerShell command line.
2. Decode the Base64 content in a safe analysis environment.
3. Verify the initiating user and parent process.
4. Review surrounding process creation and authentication events.
5. Check the executable path and file hash where relevant.
6. Correlate with network, persistence, and other endpoint activity.
7. Escalate only when additional evidence supports malicious activity.

## 7. Evidence Files

- evidence/IR-006-encoded-powershell-alert.json
- Sysmon Event ID 1 on windows11-2
- Wazuh Level 12 alert, rule 92057

## 8. Conclusion

The lab successfully demonstrated end-to-end detection of a controlled
encoded PowerShell execution test:

Windows 11-2 -> Sysmon -> Wazuh Agent -> Wazuh Manager -> Alert.

The built-in Wazuh rule 92057 detected the behavior without requiring
a duplicate custom rule.

This validates the encoded PowerShell detection scenario in the lab.
