
# Enterprise SOC Home Lab | Wazuh SIEM

![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Server](https://img.shields.io/badge/Server-Ubuntu-orange)
![Endpoint](https://img.shields.io/badge/Endpoint-Windows%2011-blue)
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

## Overview

A Security Operations Center (SOC) home lab built using Wazuh SIEM.

This project demonstrates centralized security monitoring, Windows endpoint integration, threat detection, and incident investigation.

## Technologies

- Wazuh 4.14
- Ubuntu Server
- Windows 11
- Wazuh Agent
- Git and GitHub

## Architecture

Ubuntu Server (Wazuh Manager)
        |
        |
Windows 11 (Wazuh Agent)
        |
        |
Security Event Monitoring

## Project Objectives

- Centralized log monitoring
- Endpoint security monitoring
- Threat detection
- Security event investigation
- Incident response

## Repository Structure

- architecture/ - SOC architecture
- docs/ - Installation and configuration
- screenshots/ - Lab screenshots
- detection-rules/ - Detection documentation
- incident-reports/ - Investigation reports
- scripts/ - Supporting scripts

## Project Status

In Progress

## Disclaimer

For educational purposes and authorized security monitoring only.

---

## SOC Lab Screenshots

### 1. Wazuh Services
Shows the status of Wazuh Manager, Indexer, and Dashboard.

![Wazuh Services](screenshots/01-wazuh-services.png)

### 2. Wazuh Dashboard
Security monitoring dashboard and alert overview.

![Wazuh Dashboard](screenshots/02-wazuh-dashboard.png)

### 3. Sysmon Alerts JSON
Sysmon events received and processed by Wazuh.

![Sysmon Alerts JSON](screenshots/03-sysmon-alerts-json.png)

### 4. Active Agents
Connected Wazuh agents and their status.

![Active Agents](screenshots/04-active-agents.png)

### 5. Windows Services
Wazuh Agent and Sysmon service status on Windows.

![Windows Services](screenshots/05-windows-services.png)

### 6. Sysmon Events
Windows Sysmon event monitoring, including process creation.

![Sysmon Events](screenshots/06-sysmon-events.png)
