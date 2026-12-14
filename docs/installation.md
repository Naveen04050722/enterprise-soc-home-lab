# Wazuh SIEM Installation and Verification

## 1. Server Environment

| Property | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| SIEM Platform | Wazuh 4.14 |
| Virtualization | Oracle VirtualBox |
| Server Hostname | soc-wazuh-server |
| Deployment Type | SOC Home Lab |

## 2. Wazuh Components

The lab uses the following Wazuh components:

- **Wazuh Manager:** Receives and analyzes endpoint events and applies detection rules.
- **Wazuh Indexer:** Stores and indexes security data.
- **Wazuh Dashboard:** Provides a web interface for monitoring and investigation.

## 3. Installation Overview

Wazuh was deployed on the Ubuntu Server virtual machine using the Wazuh installation assistant.

The deployment included:
1. Wazuh Manager installation.
2. Wazuh Indexer installation.
3. Wazuh Dashboard installation.
4. Service startup and verification.
5. Dashboard access and agent integration.

## 4. Service Verification

The following commands were used to verify service status:

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

All three services were successfully started and verified during lab deployment.

## 5. Dashboard Access

The Wazuh Dashboard was accessed through a browser using the configured server address and dashboard port.

Do not publish administrator passwords, private keys, certificates, or authentication tokens in this repository.

## 6. Endpoint Integration

The Ubuntu Wazuh server was integrated with a Windows 11 host through the Wazuh Agent.

The endpoint forwards configured Windows Security and Sysmon events for centralized monitoring.

## 7. Evidence

Related screenshots are available in the repository:

- `../screenshots/01-wazuh-services.png`
- `../screenshots/02-wazuh-dashboard.png`
- `../screenshots/04-active-agents.png`

## 8. Security Considerations

- Use strong administrator credentials.
- Restrict dashboard access to trusted users.
- Protect certificates and private keys.
- Monitor service health and available disk space.
- Avoid exposing management interfaces directly to the public internet.

## 9. Project Outcome

Successfully deployed a Wazuh SIEM environment on Ubuntu Server and integrated a Windows 11 endpoint for centralized security event collection, detection, and investigation.
