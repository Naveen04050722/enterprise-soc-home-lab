# Enterprise SOC Home Lab Architecture

## 1. Project Overview

This project implements an Enterprise-style Security Operations Center (SOC) home lab using Wazuh SIEM. It centralizes security monitoring, endpoint telemetry collection, detection, alert analysis, and incident investigation across an Ubuntu-based Wazuh server and two Windows 11 endpoints.

The lab demonstrates Windows authentication monitoring, Sysmon process monitoring, custom Wazuh detection rules, alert correlation, and evidence-based incident documentation.

## 2. Infrastructure Components

| Component | Platform | Responsibility |
|---|---|---|
| SOC Server | Ubuntu Server (VirtualBox VM) | Centralized security monitoring |
| SIEM Manager | Wazuh Manager 4.14 | Event analysis and detection rules |
| Data Storage | Wazuh Indexer | Security event indexing and searching |
| Visualization | Wazuh Dashboard | Alert monitoring and investigation |
| Endpoint 1 | Windows 11 host (Alpha) | Windows security event generation |
| Endpoint 1 Monitoring | Wazuh Agent 001 (`windows11-host`) | Collects and forwards configured endpoint events |
| Endpoint 2 | Windows 11 (`DESKTOP-FHKDDVV`) | Additional endpoint monitoring and security testing |
| Endpoint 2 Monitoring | Wazuh Agent 002 (`windows11-2`) | Collects and forwards configured endpoint events |
| Telemetry | Sysmon | Process creation and system activity monitoring |
| Analyst | SOC Analyst | Alert triage, investigation, and incident documentation |

## 3. Endpoint Inventory

| Endpoint | Agent ID | Wazuh Agent Name | Hostname | Monitoring |
|---|---:|---|---|---|
| Windows 11 host | 001 | `windows11-host` | Alpha | Windows Security events |
| Windows 11 endpoint 2 | 002 | `windows11-2` | `DESKTOP-FHKDDVV` | Windows Security and Sysmon events |

Both Windows agents have been registered with the Wazuh Manager and verified as active.

Sysmon process monitoring and the encoded PowerShell detection test were validated on Endpoint 2. Do not assume that Sysmon telemetry is configured identically on both endpoints.

## 4. Security Event Flow

1. Windows endpoints generate Windows Security and, where configured, Sysmon events.
2. Each Wazuh Agent collects its configured event channels.
3. Agents securely forward collected events to the Ubuntu Wazuh server.
4. Wazuh Manager analyzes incoming events using built-in and custom detection rules.
5. Matching events generate security alerts.
6. Alert data is indexed by Wazuh Indexer.
7. The SOC analyst reviews and investigates alerts through Wazuh Dashboard.
8. Findings, timestamps, event details, and supporting evidence are documented in incident reports.

## 5. Detection Capabilities Implemented

### 5.1 Windows Authentication Monitoring

- Windows Event ID 4625: Failed logon.
- Windows Event ID 4624: Successful logon.
- Custom Rule 100100: Windows authentication failure detection.
- Custom Rule 100101: Repeated authentication failure correlation.
- Correlation threshold: Five matching failures within 120 seconds for the same target username.
- MITRE ATT&CK mapping for the custom repeated-failure detection: T1110 (Brute Force).

These rules were tested using controlled lab authentication activity. A detection indicates matching behavior, not proof of a successful compromise.

### 5.2 Sysmon Process Monitoring

- Sysmon Event ID 1: Process creation.
- Sysmon Event ID 5: Process termination.
- Wazuh built-in Sysmon detection rules.
- Investigation of suspicious parent-child process relationships.
- Encoded PowerShell execution detection using Wazuh built-in rule 92057.
- Windows command-prompt execution investigation using Wazuh built-in rule 92052.

Sysmon process monitoring and the encoded PowerShell test were validated on Endpoint 2.

## 6. Network Architecture

| Component | Network Configuration |
|---|---|
| Ubuntu Wazuh Server | VirtualBox Ubuntu VM |
| Windows Endpoint 1 | Physical Windows 11 host |
| Windows Endpoint 2 | Windows 11 endpoint |
| Agent Communication | TCP 1514 |
| Address Assignment | DHCP / environment dependent |

IP addresses may change when DHCP leases are renewed. Record the current addresses during deployment rather than assuming they remain permanent.

## 7. SOC Analyst Workflow

1. Monitor incoming security alerts.
2. Identify the affected endpoint and event type.
3. Examine event details, timestamps, and associated fields.
4. Correlate related security events.
5. Investigate process relationships and authentication activity.
6. Assess whether activity is benign, suspicious, or malicious.
7. Record findings, detection logic, and supporting evidence.
8. Recommend appropriate remediation and detection improvements.

## 8. Incident Investigation and Evidence

The lab includes documented investigations covering:

- Windows failed logon activity.
- Repeated authentication failures and brute-force detection.
- Windows authentication activity correlation.
- RustDesk process execution investigation.
- Encoded PowerShell execution detection.

Incident reports and supporting screenshots or raw alert JSON are maintained in the repository's `incident-reports/`, `screenshots/`, and `evidence/` directories.

## 9. Architecture Limitations and Scope

- This is a controlled home lab, not a production SOC deployment.
- Detection results depend on enabled event channels, agent configuration, and available telemetry.
- A Wazuh alert is an investigation lead and must be validated with supporting evidence.
- The two Windows endpoints do not necessarily have identical monitoring configurations.
- Network addresses are environment dependent.

## 10. Project Outcome

The lab demonstrates a functioning multi-endpoint Wazuh monitoring environment with centralized event collection, custom Windows authentication detection, Sysmon-based process investigation, alert correlation, and documented incident response exercises.
