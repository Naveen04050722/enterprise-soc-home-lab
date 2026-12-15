# SOC Lab Screenshots and Evidence

This directory contains visual evidence collected during the implementation and testing of the Enterprise SOC Home Lab.

## 1. Infrastructure Evidence

| Screenshot | Description |
|---|---|
| `01-wazuh-services.png` | Wazuh service status |
| `02-wazuh-dashboard.png` | Wazuh dashboard |
| `04-active-agents.png` | Connected Wazuh agents |
| `05-windows-services.png` | Windows service status |

## 2. Sysmon Evidence

| Screenshot | Description |
|---|---|
| `03-sysmon-alerts-json.png` | Wazuh alert JSON evidence |
| `06-sysmon-events.png` | Windows Sysmon event evidence |

## 3. Windows Endpoint Authentication Evidence

The `windows11-2/` directory contains endpoint-specific evidence:

- `agent-registration.png` — Wazuh agent registration.
- `wazuh-agent-running.png` — Windows Wazuh agent service.
- `4624-success.png` — Successful Windows logon event.
- `4625-failure.png` — Failed Windows logon event.
- `windows-event-4625.png` — Windows Event Viewer evidence.
- `failed-login-alert.png` — Wazuh failed-login detection.
- `rule-100100.png` — Custom authentication detection.
- `rule-100101.png` — Repeated authentication detection.
- `rule-100101-details.png` — Detection rule details.
- `authentication-timeline.png` — Authentication event timeline.

## 4. Evidence Handling

- Capture screenshots from the actual lab environment.
- Keep screenshots readable and relevant to the investigation.
- Remove passwords, tokens, private keys, and other sensitive information before publishing.
- Use screenshots alongside incident reports and detection documentation.
- Do not modify evidence in a way that misrepresents the original event.

## 5. Evidence Integrity

Screenshots support the technical documentation and incident reports. They should be consistent with the underlying Wazuh alerts, Windows events, and investigation findings.

## 4. Windows Brute-Force Detection Evidence

| Screenshot | Description |
|---|---|
| `07-IR-005-brute-force-alert.png` | Wazuh Level 10 alert confirming custom rule 100101 detected repeated failed Windows logons for the controlled `SOC_LAB_TEST` account. |


## 08 — IR-006 Encoded PowerShell Detection

Evidence of Wazuh built-in rule 92057 detecting encoded PowerShell execution on the `windows11-2` endpoint. The alert was generated at Level 12 and mapped to MITRE ATT&CK T1059.001.

File: `08-IR-006-encoded-powershell-alert.png`
