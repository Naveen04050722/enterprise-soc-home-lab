# Enterprise SOC Home Lab Architecture

## 1. Project Overview

This project implements a Security Operations Center (SOC) home lab using Wazuh SIEM to collect, analyze, and investigate security events from a Windows 11 endpoint.

## 2. Infrastructure Components

| Component | Platform | Responsibility |
|---|---|---|
| SOC Server | Ubuntu Server | Centralized security monitoring |
| SIEM Manager | Wazuh Manager 4.14 | Event analysis and detection rules |
| Data Storage | Wazuh Indexer | Security event indexing and searching |
| Visualization | Wazuh Dashboard | Alert monitoring and investigation |
| Endpoint | Windows 11 | Generates endpoint security events |
| Endpoint Monitoring | Wazuh Agent | Collects and forwards events |
| Telemetry | Sysmon | Process and system activity monitoring |
| Analyst | SOC Analyst | Alert triage and incident documentation |

## 3. Security Event Flow

1. Windows 11 generates Windows Security and Sysmon events.
2. The Wazuh Agent collects configured event channels.
3. The agent forwards events to the Ubuntu Wazuh server.
4. Wazuh Manager analyzes incoming events using its detection rules.
5. Matching events generate security alerts.
6. Alert data is indexed for searching and analysis.
7. The SOC analyst investigates alerts through the Wazuh Dashboard.
8. Findings and investigation evidence are documented in incident reports.

## 4. Detection Capabilities Implemented

### Windows Authentication Monitoring

- Windows Event ID 4625: Failed logon.
- Custom Rule 100100: Windows authentication failure.
- Custom Rule 100101: Repeated authentication failures.
- Threshold: Five matching failures within 120 seconds for the same target username.

### Sysmon Process Monitoring

- Sysmon Event ID 1: Process creation.
- Sysmon Event ID 5: Process termination.
- Wazuh built-in Sysmon detection rules.
- Investigation of suspicious parent-child process relationships.

## 5. Network Architecture

| Component | Network Configuration |
|---|---|
| Ubuntu Wazuh Server | VirtualBox VM |
| Windows Endpoint | Windows 11 host |
| Agent Communication | TCP 1514 |
| Address Assignment | DHCP / environment dependent |

IP addresses may change when DHCP leases are renewed. Record the current addresses during deployment rather than assuming they remain permanent.

## 6. SOC Analyst Workflow

1. Monitor incoming security alerts.
2. Identify the affected endpoint and event type.
3. Examine event details and associated fields.
4. Correlate related security events.
5. Assess whether activity is benign, suspicious, or malicious.
6. Record findings and supporting evidence.
7. Recommend appropriate remediation
