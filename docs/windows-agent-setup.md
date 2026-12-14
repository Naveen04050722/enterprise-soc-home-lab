# Windows 11 Wazuh Agent Setup

## 1. Endpoint Environment

| Property | Configuration |
|---|---|
| Operating System | Windows 11 |
| Agent Version | Wazuh Agent 4.14.11 |
| Agent Name | windows11-2 |
| Agent ID | 002 |
| Deployment | Physical Windows host |
| Manager Operating System | Ubuntu Server |

## 2. Agent Installation

The Wazuh Windows Agent MSI package was installed on the Windows 11 host.

The installation was performed using an elevated PowerShell session.

The Wazuh Agent Windows service was started and verified successfully.

## 3. Manager Configuration

The agent was configured to communicate with the Ubuntu Wazuh Manager.

| Property | Value |
|---|---|
| Manager Address | 192.168.1.48 |
| Communication Port | 1514 |
| Protocol | TCP |
| Agent Name | windows11-2 |

The manager address is the address used during this deployment and may change if DHCP assigns a different address.

## 4. Connectivity Verification

The following checks were performed:

- Confirmed the Wazuh Agent service was running.
- Tested TCP connectivity to the Wazuh Manager on port 1514.
- Verified successful agent connection in the agent log.
- Confirmed the endpoint appeared as Active in the Wazuh Dashboard.

## 5. Windows Event Collection

The Wazuh Agent was configured to collect Sysmon Operational events using the Windows event channel.

Example configuration:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Windows Security and Sysmon events were used for security monitoring and investigation.

## 6. Verification Evidence

Relevant evidence is available in:

- `../screenshots/04-active-agents.png`
- `../screenshots/05-windows-services.png`
- `../screenshots/06-sysmon-events.png`
- `../screenshots/windows11-2/agent-registration.png`
- `../screenshots/windows11-2/wazuh-agent-running.png`

## 7. Security Considerations

- Do not publish agent authentication passwords or private keys.
- Restrict Wazuh management access to authorized users.
- Keep the agent and manager updated.
- Monitor agent connectivity and service health.
