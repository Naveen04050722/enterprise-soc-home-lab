
# Windows 11-2 Endpoint Integration – Enterprise SOC Home Lab

## 1. Endpoint Overview

| Property | Details |
|---|---|
| Endpoint Name | windows11-2 |
| Operating System | Windows 11 |
| Agent ID | 002 |
| Endpoint IP | 192.168.1.43 |
| SIEM Platform | Wazuh 4.14.11 |
| Agent Status | Active |
| Deployment Type | Remote Windows Endpoint |

## 2. Wazuh Agent Integration

The Windows 11-2 endpoint was successfully integrated with the centralized Wazuh Manager.

The endpoint communicates with the Ubuntu-based Wazuh server over the local network.

## 3. Security Event Detection

**Detected Event:** Windows Authentication Failure

| Property | Value |
|---|---|
| Windows Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Alert Level | 5 |
| Target Username | User |
| Logon Type | 2 |
| Failure Status | 0xC000006D |
| Failure SubStatus | 0xC000006A |
| Source Address | 127.0.0.1 |
| Process | svchost.exe |

## 4. Investigation

Windows Security Event ID 4625 indicates a failed logon attempt.

The substatus 0xC000006A indicates an incorrect password.

The source address 127.0.0.1 indicates that the event was recorded as originating locally. It does not establish remote attack activity.

The original Wazuh rule fired six times. This indicates repeated alert matches, not necessarily six distinct malicious attempts.

## 5. SOC Analyst Assessment

The alert demonstrates successful collection and analysis of Windows authentication events through Wazuh.

Further investigation is required to determine whether the event originated from user error, an application using outdated credentials, or suspicious activity.

## 6. Recommended Investigation

- Correlate Event IDs 4624, 4625, 4740 and 4776.
- Check nearby authentication events.
- Identify the process or service responsible.
- Review account lockout status.
- Document the final incident classification.

## 7. Project Outcome

Successfully integrated a second Windows 11 endpoint into the Enterprise SOC Home Lab and verified centralized Windows authentication-failure monitoring using Wazuh.

## 8. Evidence and Screenshots

### Agent Registration
![Agent Registration](../screenshots/windows11-2/agent-registration.png)

### Failed Login Alert
![Failed Login Alert](../screenshots/windows11-2/failed-login-alert.png)

### Windows Security Event 4625
![Windows Event 4625](../screenshots/windows11-2/windows-event-4625.png)

### Wazuh Agent Service
![Wazuh Agent Running](../screenshots/windows11-2/wazuh-agent-running.png)

## 9. Conclusion

The Windows 11-2 endpoint was successfully integrated into the centralized Wazuh SIEM environment.

Windows Security Event ID 4625 was collected and analyzed, demonstrating successful endpoint security monitoring and authentication-failure detection.

Further investigation is required before classifying the event as malicious.
