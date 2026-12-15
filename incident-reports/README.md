# SOC Incident Reports

This directory contains security investigations performed in the Enterprise SOC Home Lab using Wazuh SIEM and Windows endpoint telemetry.

## Incident Report Index

| Report ID | Investigation | Evidence |
|---|---|---|
| IR-001 | Windows Failed Logins | Windows authentication events |
| IR-002 | Windows Brute-Force Detection | Repeated authentication detection |
| IR-003 | Windows Authentication Activity Investigation | Authentication event analysis |
| IR-004 | RustDesk Process Detection | Sysmon process investigation |
| IR-005 | Windows Brute-Force Detection (Custom Rule) | Wazuh rule 100101 — Level 10 alert |
| IR-006 | Encoded PowerShell Execution Detection | Wazuh rule 92057 — Level 12 alert |

## Reports

### IR-001 — Windows Failed Logins

[View IR-001](IR-001-Windows-Failed-Logins.md)

Investigation of failed Windows authentication events and related Wazuh alerts.

### IR-002 — Windows Brute-Force Detection

[View IR-002](IR-002-Windows-Brute-Force-Detection.md)

Investigation of repeated authentication failures and possible brute-force activity.

### IR-003 — Windows Authentication Activity Investigation

[View IR-003](IR-003-Windows-Authentication-Activity-Investigation.md)

Analysis of Windows authentication activity and supporting event evidence.

### IR-004 — RustDesk Process Detection

[View IR-004](IR-004-RustDesk-Process-Detection.md)

Investigation of a command prompt process launched by RustDesk, including process metadata and digital signature verification. The benign interpretation remains provisional pending user confirmation.

### IR-005 — Windows Brute-Force Detection

[View IR-005](IR-005-Windows-Brute-Force-Detection.md)

Controlled validation of custom Wazuh rules 100100 and 100101, including five failed Windows logons correlated within 120 seconds. Supporting JSON alert evidence is stored in `../evidence/IR-005-brute-force-alert.json`.

### IR-006 — Encoded PowerShell Execution Detection

[View IR-006](IR-006-Encoded-PowerShell-Execution.md)

Controlled validation of encoded PowerShell execution detection using Sysmon Event ID 1 and Wazuh built-in rule 92057. Supporting JSON evidence is stored in `../evidence/IR-006-encoded-powershell-alert.json`.

## Investigation Documentation Standards

Each incident report should include:

- Incident summary.
- Detection source and rule ID.
- Affected endpoint.
- Relevant event details.
- Investigation timeline.
- Evidence and screenshots.
- Analyst assessment.
- Recommended response or remediation.

## Classification Principle

A detection alert does not automatically confirm malicious activity. Incident classifications must be supported by collected evidence and investigation findings.
