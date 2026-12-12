
# SOC Lab Architecture

## Components

### 1. Wazuh Server
- Operating System: Ubuntu Server
- Platform: Wazuh 4.14
- Role: Centralized security monitoring and event analysis.

### 2. Windows Endpoint
- Operating System: Windows 11
- Software: Wazuh Agent
- Role: Endpoint security event collection.

### 3. SOC Analyst
- Accesses the Wazuh Dashboard.
- Reviews security alerts.
- Investigates endpoint activity.
- Documents incidents.

## Event Flow

1. Windows generates security events.
2. Wazuh Agent collects configured events.
3. Events are forwarded to the Wazuh server.
4. Wazuh analyzes and processes events.
5. The SOC analyst investigates alerts through the dashboard.

## Network Information

Document the following during deployment:

| Component | IP Address |
|---|---|
| Ubuntu Wazuh Server | To be documented |
| Windows 11 Endpoint | To be documented |

