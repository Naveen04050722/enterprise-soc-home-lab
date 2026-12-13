# Custom Wazuh Detection Rule – Windows Authentication Failure

## 1. Objective

Create and deploy a custom Wazuh detection rule to identify Windows authentication failures on a monitored endpoint.

## 2. Detection Configuration

| Property | Value |
|---|---|
| Custom Rule ID | 100100 |
| Parent Rule ID | 60122 |
| Severity Level | 8 |
| Endpoint | windows11-2 |
| Agent ID | 002 |
| Windows Event ID | 4625 |

## 3. Detection Evidence

The custom rule successfully generated an alert for a Windows failed logon event.

- Rule ID: 100100
- Rule fired times: 1
- Target username: User
- Logon type: 2
- Failure status: 0xC000006D
- Failure substatus: 0xC000006A
- Source address: 127.0.0.1

## 4. SOC Analyst Investigation

Windows Event ID 4625 indicates a failed logon attempt.

The substatus 0xC000006A indicates an incorrect password. The source address 127.0.0.1 indicates a local loopback address and does not establish remote attack activity.

The event was classified as an authentication failure requiring further investigation, not a confirmed brute-force attack.

## 5. Outcome

Successfully created, validated, and deployed a custom Wazuh rule. Verified that the rule generated a Level 8 alert from the Windows 11-2 endpoint.

## 6. Future Improvements

- Implement threshold-based detection for repeated failures.
- Correlate failed and successful logons.
- Improve alert triage and incident documentation.
- Develop custom detection rules for additional Windows security events.

## Detection Evidence

### Rule 100100 – Windows Failed Logon
![Rule 100100](../screenshots/windows11-2/rule-100100.png)

### Rule 100101 – Repeated Authentication Failures
![Rule 100101](../screenshots/windows11-2/rule-100101.png)

### Rule 100101 – Detailed Alert
![Rule 100101 Details](../screenshots/windows11-2/rule-100101-details.png)
