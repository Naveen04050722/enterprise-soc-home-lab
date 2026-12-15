# Enterprise SOC Home Lab | Wazuh SIEM

![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Server](https://img.shields.io/badge/Server-Ubuntu-orange)
![Endpoint](https://img.shields.io/badge/Endpoint-Windows%2011-blue)
![Monitoring](https://img.shields.io/badge/Monitoring-Sysmon-informational)
![Status](https://img.shields.io/badge/Status-Core%20Lab%20Implemented-yellow)

## 1. Executive Summary

An enterprise-style Security Operations Center (SOC) home lab built using **Wazuh SIEM, Ubuntu Server, Windows 11, and Sysmon**.

The project demonstrates how security analysts can collect endpoint telemetry, centralize security events, monitor Windows activity, investigate SIEM alerts, and document security incidents.

The lab is designed to demonstrate practical skills relevant to entry-level SOC Analyst and Security Operations roles.

### Key capabilities

- Centralized security event monitoring.
- Windows endpoint log collection.
- Sysmon process activity monitoring.
- Wazuh alert generation and analysis.
- Windows authentication event investigation.
- Process lineage analysis.
- MITRE ATT&CK mapping.
- Custom Windows authentication detection rules.
- Incident documentation and evidence analysis.

## 2. Technologies and Tools

| Component | Technology |
|---|---|
| SIEM | Wazuh 4.14 |
| Server OS | Ubuntu Server |
| Endpoint OS | Windows 11 |
| Endpoint monitoring | Wazuh Agent |
| System monitoring | Sysmon |
| Virtualization | Oracle VirtualBox |
| Log analysis | Wazuh Dashboard and JSON archives |
| Version control | Git and GitHub |

## 3. Network Architecture

The lab consists of an Ubuntu Server virtual machine hosting Wazuh Manager, Indexer, and Dashboard, with two registered Windows 11 endpoints connected through Wazuh agents.

Sysmon provides detailed process telemetry on endpoints where it is configured. Sysmon process creation telemetry (Event ID 1) was validated on the `windows11-2` endpoint.

```mermaid
flowchart TD
    A["Windows 11 Host - Alpha"] --> B["Wazuh Agent 001"]
    C["Windows 11 Endpoint 2 - DESKTOP-FHKDDVV"] --> D["Sysmon - Event ID 1"]
    D --> E["Wazuh Agent 002"]
    B --> F["Ubuntu Server - Wazuh Manager"]
    E --> F
    F --> G["Wazuh Indexer"]
    G --> H["Wazuh Dashboard"]
    H --> I["Alert Monitoring and Investigation"]
    I --> J["Incident Reports and Evidence"]
```

### Event collection workflow

1. Sysmon records configured Windows process and system activity.
2. Wazuh agents collect configured Windows event channels and endpoint telemetry.
3. Agents forward collected events to the Wazuh Manager.
4. Wazuh analyzes incoming events and generates alerts when detection conditions match.
5. The Wazuh Indexer stores alert data.
6. The Wazuh Dashboard supports monitoring and investigation.
7. Findings are documented in incident reports with supporting evidence.

## 4. Implementation Details

### Wazuh server deployment

- Installed Ubuntu Server in Oracle VirtualBox.
- Deployed Wazuh Manager, Indexer, and Dashboard.
- Verified Wazuh service operation.
- Accessed the Wazuh web dashboard.

### Windows endpoint integration

- Installed Wazuh Windows agents on two Windows 11 endpoints.
- Configured communication with the Wazuh server.
- Verified agent connectivity and registration.
- Confirmed both agents appear as active in Wazuh.

### Sysmon integration

Configured Sysmon event collection through the Windows event channel:

`Microsoft-Windows-Sysmon/Operational`

Sysmon provides detailed process telemetry on endpoints where it is configured. Sysmon process creation telemetry (Event ID 1) was validated on the `windows11-2` endpoint.

Windows Security authentication events are collected separately through configured Windows event channels.

### Additional monitoring

The Wazuh agent supports additional monitoring capabilities, subject to configuration and validation:
- File Integrity Monitoring (FIM).
- Security Configuration Assessment (SCA).
- Rootcheck.
- System inventory collection.

## 5. Detection Coverage

The lab includes testing of built-in Wazuh rules and custom Windows authentication detection rules.

### Built-in Wazuh rules investigated

| Rule ID | Detection | MITRE ATT&CK |
|---|---|---|
| 92032 | Windows command-shell-related activity investigated for noise and false positives | Further review required |
| 92052 | Command Prompt started by an abnormal process | T1059.003 |
| 92057 | PowerShell spawned PowerShell to execute a Base64-encoded command | T1059.001 |

These are existing Wazuh rules, not custom rules created for this project.

Rule 92032 produced noisy results during testing and requires further tuning. Its alerts should not automatically be treated as confirmed malicious activity.

### Custom Windows authentication rules

| Rule ID | Detection | Severity | Validation |
|---|---|---|---|
| 100100 | Windows authentication failure | Level 8 | Validated |
| 100101 | Repeated failed logons for the same account within 120 seconds | Level 10 | Validated |

Rule 100101 correlates events generated by rule 100100. The controlled test demonstrated detection of five failed logons for the same account within the configured 120-second window.

### Encoded PowerShell validation

Built-in rule 92057 generated a Level 12 alert during a controlled encoded PowerShell test on the `windows11-2` endpoint.

The event included Sysmon process creation details and a controlled test marker. The investigation is documented in IR-006 with supporting JSON evidence.

Detection of encoded execution is a reason to investigate, not proof of malicious activity.

## 6. Incident Investigations

The following investigation reports document alert analysis and evidence collected in the lab.

| Incident | Investigation |
|---|---|
| IR-001 | [Windows Failed Logins](incident-reports/IR-001-Windows-Failed-Logins.md) |
| IR-002 | [Windows Brute-Force Detection](incident-reports/IR-002-Windows-Brute-Force-Detection.md) |
| IR-003 | [Windows Authentication Activity Investigation](incident-reports/IR-003-Windows-Authentication-Activity-Investigation.md) |
| IR-004 | [RustDesk Process Detection](incident-reports/IR-004-RustDesk-Process-Detection.md) |
| IR-005 | [Windows Brute-Force Detection](incident-reports/IR-005-Windows-Brute-Force-Detection.md) |
| IR-006 | [Encoded PowerShell Execution Detection](incident-reports/IR-006-Encoded-PowerShell-Execution.md) |

### Investigation methodology

- Identify the triggering Wazuh rule.
- Review the affected endpoint and event details.
- Analyze process names, parent processes, and command lines.
- Validate executable metadata and digital signatures where appropriate.
- Map relevant behavior to MITRE ATT&CK.
- Record findings, evidence limitations, and response recommendations.

## 7. Screenshots and Technical Evidence

Screenshots and raw event files provide evidence of the deployed infrastructure and selected investigations.

### Wazuh Infrastructure

**Wazuh services**

![Wazuh Services](screenshots/01-wazuh-services.png)

**Wazuh dashboard**

![Wazuh Dashboard](screenshots/02-wazuh-dashboard.png)

**Sysmon alerts JSON**

![Sysmon Alerts JSON](screenshots/03-sysmon-alerts-json.png)

**Active agents**

![Active Agents](screenshots/04-active-agents.png)

### Windows Endpoint Monitoring

**Windows services**

![Windows Services](screenshots/05-windows-services.png)

**Sysmon events**

![Sysmon Events](screenshots/06-sysmon-events.png)

### Incident Evidence

**IR-005 — Brute-force detection**

![IR-005 Brute Force Alert](screenshots/07-IR-005-brute-force-alert.png)

[View IR-005 raw JSON evidence](evidence/IR-005-brute-force-alert.json)

**IR-006 — Encoded PowerShell detection**

![IR-006 Encoded PowerShell Alert](screenshots/08-IR-006-encoded-powershell-alert.png)

[View IR-006 raw JSON evidence](evidence/IR-006-encoded-powershell-alert.json)

See the [Windows endpoint screenshot collection](screenshots/README.md).

## 8. Challenges and Troubleshooting

During implementation, several practical configuration and troubleshooting tasks were addressed.

### Agent connectivity

- Verified network reachability between Windows endpoints and the Ubuntu server.
- Checked Wazuh agent communication over TCP port 1514.
- Investigated agent service startup and registration.
- Confirmed active agent status using Wazuh agent control.

### Sysmon event collection

- Verified that Sysmon was generating Windows events locally.
- Configured the Wazuh agent to collect the Sysmon Operational event channel.
- Confirmed Sysmon process events reached the Wazuh server.

### Alert investigation

- Investigated repeated command-shell detections.
- Reviewed parent-child process relationships.
- Examined a RustDesk-related alert.
- Checked executable signature, version metadata, and SHA256 hash.
- Distinguished suspicious-looking telemetry from a confirmed security incident.

### Raw event analysis

Enabled JSON archive logging for additional event investigation and verified that Windows endpoint events were being recorded.

## 9. Repository Structure

```text
enterprise-soc-home-lab/
│
├── architecture/
│   └── architecture.md
│
├── detection-rules/
│   └── README.md
│
├── docs/
│   ├── installation.md
│   ├── windows-agent-setup.md
│   ├── windows11-2-endpoint.md
│   ├── detection-lab.md
│   └── custom-wazuh-detection.md
│
├── incident-reports/
│   ├── IR-001-Windows-Failed-Logins.md
│   ├── IR-002-Windows-Brute-Force-Detection.md
│   ├── IR-003-Windows-Authentication-Activity-Investigation.md
│   ├── IR-004-RustDesk-Process-Detection.md
│   ├── IR-005-Windows-Brute-Force-Detection.md
│   └── IR-006-Encoded-PowerShell-Execution.md
│
├── evidence/
│   ├── IR-005-brute-force-alert.json
│   └── IR-006-encoded-powershell-alert.json
│
├── screenshots/
│   ├── 01-wazuh-services.png
│   ├── 02-wazuh-dashboard.png
│   ├── 03-sysmon-alerts-json.png
│   ├── 04-active-agents.png
│   ├── 05-windows-services.png
│   ├── 06-sysmon-events.png
│   ├── 07-IR-005-brute-force-alert.png
│   ├── 08-IR-006-encoded-powershell-alert.png
│   ├── windows11-2/
│   └── README.md
│
├── scripts/
│   └── README.md
│
├── .gitignore
└── README.md
```

## 10. Future Improvements

Planned enhancements:

- Review and tune noisy detections, including rule 92032.
- Expand custom Wazuh detection rules and validate additional use cases.
- Expand PowerShell and Windows process monitoring.
- Perform additional controlled simulations in the isolated lab.
- Improve alert severity and false-positive handling.
- Create additional SOC dashboard visualizations.
- Expand MITRE ATT&CK detection coverage.
- Add threat-hunting exercises.
- Develop useful investigation and automation scripts.
- Improve incident response playbooks.

## 11. Project Status

**Current status: Core lab implemented; documentation and validation ongoing.**

### Implemented and tested

- Wazuh Manager, Indexer, and Dashboard deployed on Ubuntu Server.
- Two Windows agents registered and shown as active.
- Windows Security telemetry collected from both registered endpoints.
- Sysmon process creation telemetry validated on the `windows11-2` endpoint.
- Sysmon process creation events collected and investigated.
- JSON archive logging enabled for event investigation.
- Custom Windows authentication rules 100100 and 100101 validated with controlled failed-logon activity.
- Built-in Sysmon rules 92052 and 92057 investigated.
- Controlled encoded PowerShell test detected by rule 92057.
- Six incident investigation reports documented.
- Supporting screenshots and raw JSON evidence committed to the repository.

### Remaining improvements

- Review and tune noisy detections, including rule 92032.
- Expand custom detection engineering with additional Windows, PowerShell, and endpoint security use cases.
- Review documentation, screenshots, and repository links.
- Improve dashboards, threat-hunting exercises, and response playbooks.
- Perform final end-to-end project validation.

## 12. Disclaimer

This project is developed for educational purposes, cybersecurity skill development, and authorized security monitoring in a controlled home lab environment.

All security testing should be performed only on systems for which authorization has been obtained.

---

**Project:** Enterprise SOC Home Lab  
**Focus:** Security Operations | SIEM | Endpoint Monitoring | Detection Engineering | Incident Response
