# Enterprise SOC Home Lab | Wazuh SIEM

![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Server](https://img.shields.io/badge/Server-Ubuntu-orange)
![Endpoint](https://img.shields.io/badge/Endpoint-Windows%2011-blue)
![Monitoring](https://img.shields.io/badge/Monitoring-Sysmon-informational)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

## 1. Executive Summary

An enterprise-style Security Operations Center (SOC) home lab built using **Wazuh SIEM, Ubuntu Server, Windows 11, and Sysmon**.

The project demonstrates how security analysts can collect endpoint telemetry, centralize security events, monitor Windows activity, investigate SIEM alerts, and document security incidents.

The lab is designed to demonstrate practical skills relevant to entry-level SOC Analyst and Security Operations roles.

### Key capabilities

- Centralized security event monitoring.
- Windows endpoint log collection.
- Sysmon process creation and termination monitoring.
- Wazuh alert generation and analysis.
- Windows authentication event investigation.
- Process lineage analysis.
- MITRE ATT&CK mapping.
- Incident documentation and investigation.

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

The Wazuh server runs inside an Ubuntu virtual machine. The Windows 11 host runs the Wazuh agent and Sysmon.

```mermaid
flowchart TD
    A["Windows 11 Endpoint"] --> B["Sysmon"]
    A --> C["Wazuh Agent"]
    B --> C
    C -->|"Security Events"| D["Ubuntu Server - Wazuh Manager"]
    D --> E["Wazuh Indexer"]
    E --> F["Wazuh Dashboard"]
    F --> G["Alert Monitoring"]
    G --> H["Investigation and Incident Reports"]
```

### Event collection workflow

1. Sysmon records Windows process and system activity.
2. The Wazuh agent collects configured Windows event channels.
3. The agent forwards events to the Wazuh server.
4. Wazuh analyzes incoming events and generates alerts when detection conditions match.
5. The Wazuh indexer stores alert data.
6. The Wazuh Dashboard provides security monitoring and investigation capabilities.

## 4. Implementation Details

### Wazuh server deployment

- Installed Ubuntu Server in Oracle VirtualBox.
- Deployed Wazuh Manager, Indexer, and Dashboard.
- Verified the Wazuh services.
- Accessed the Wazuh web dashboard.

### Windows endpoint integration

- Installed the Wazuh Windows agent.
- Configured communication with the Wazuh server.
- Verified agent connectivity and registration.
- Confirmed the endpoint appears as active in Wazuh.

### Sysmon integration

Configured Sysmon event collection through the Windows event channel:

`Microsoft-Windows-Sysmon/Operational`

Monitored event categories include:

- Process creation.
- Process termination.
- Windows security events.
- Application and system events.

### Additional monitoring

The Wazuh agent configuration also enables capabilities such as:

- File Integrity Monitoring (FIM).
- Security Configuration Assessment (SCA).
- Rootcheck.
- System inventory collection.

## 5. Detection Coverage

The following built-in Wazuh Sysmon rules have been investigated during lab testing.

| Rule ID | Detection | MITRE ATT&CK |
|---|---|---|
| 92032 | Suspicious Windows command-shell execution | T1059.003, T1087 |
| 92052 | Command Prompt started by an abnormal process | T1059.003 |
| 92057 | Encoded PowerShell execution | T1059.001 |

**Important:** These are existing Wazuh rules from its Sysmon ruleset. They are not custom rules created for this project.

Rule 92057 was also validated during a controlled encoded PowerShell test on Windows 11-2. It generated a Level 12 alert and is documented in IR-006. This is a built-in Wazuh rule, not a custom rule.

## 6. Incident Investigations

The following investigation reports document the alert analysis and evidence collected in the lab.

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
- Record findings and response recommendations.

## 7. Screenshots and Technical Evidence

Screenshots provide evidence of the deployed infrastructure and event collection.

### Wazuh infrastructure

**Wazuh services**

![Wazuh Services](screenshots/01-wazuh-services.png)

**Wazuh dashboard**

![Wazuh Dashboard](screenshots/02-wazuh-dashboard.png)

**Active agents**

![Active Agents](screenshots/04-active-agents.png)

### Windows endpoint monitoring

**Windows services**

![Windows Services](screenshots/05-windows-services.png)

**Sysmon events**

![Sysmon Events](screenshots/06-sysmon-events.png)

**Sysmon alert JSON**

![Sysmon Alerts JSON](screenshots/03-sysmon-alerts-json.png)

### Additional endpoint evidence

![IR-005 Brute-Force Detection Alert](screenshots/07-IR-005-brute-force-alert.png)

![IR-006 Encoded PowerShell Detection Alert](screenshots/08-IR-006-encoded-powershell-alert.png)

See the [Windows endpoint screenshot collection](screenshots/windows11-2/).

## 8. Challenges and Troubleshooting

During implementation, several practical configuration and troubleshooting tasks were addressed.

### Agent connectivity

- Verified network reachability between the Windows endpoint and Ubuntu server.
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
- Distinguished a likely benign administrative activity from a confirmed security incident.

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

- Develop and validate custom Wazuh detection rules.
- Expand PowerShell and Windows process monitoring.
- Perform controlled attack simulations in the isolated lab.
- Improve alert severity and false-positive handling.
- Create additional SOC dashboard visualizations.
- Expand MITRE ATT&CK detection coverage.
- Add threat-hunting exercises.
- Develop useful investigation and automation scripts.
- Improve incident response playbooks.

## 11. Project Status

**Current status: In Progress**

The Wazuh infrastructure, Windows agent connectivity, and Sysmon event collection have been implemented and tested. Custom Windows authentication rules 100100 and 100101 were validated using controlled failed-logon activity and documented in IR-005. Built-in Sysmon rule 92057 was validated using a controlled encoded PowerShell test and documented in IR-006 with supporting JSON evidence.

Remaining work includes collecting final screenshots, reviewing all documentation and evidence, checking repository consistency, and performing final project validation.

## 12. Disclaimer

This project is developed for educational purposes, cybersecurity skill development, and authorized security monitoring in a controlled home lab environment.

All security testing should be performed only on systems for which authorization has been obtained.

---

**Project:** Enterprise SOC Home Lab  
**Focus:** Security Operations | SIEM | Endpoint Monitoring | Detection Engineering | Incident Response
