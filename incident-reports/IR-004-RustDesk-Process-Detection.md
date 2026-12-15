# IR-004: RustDesk Process Execution Investigation

## 1. Incident Overview

- **Incident ID:** IR-004
- **Detection Platform:** Wazuh SIEM
- **Endpoint:** windows11-2
- **Wazuh Rule:** 92052
- **Severity:** Level 4
- **Windows Event:** Sysmon Event ID 1 – Process Create
- **Classification:** Likely Benign – Pending Authorization Confirmation

## 2. Detection Details

Wazuh detected Windows command prompt execution initiated by a process associated with RustDesk.

**December 15, 2026 observation:**

- Parent process: `C:\Users\User\AppData\Local\rustdesk\rustdesk.exe`
- Child process: `C:\Windows\System32\cmd.exe`
- Command line:

`cmd /c "taskkill /F /IM RuntimeBroker_rustdesk.exe"`

- Wazuh rule: `92052`
- Rule description: Windows command prompt started by an abnormal process.
- MITRE ATT&CK: T1059.003

This event was observed on endpoint `windows11-2` at approximately 10:18:30 UTC.

## 3. Original RustDesk Investigation Evidence

The earlier investigation documented:

- Executable: `D:\RustDesk\rustdesk.exe`
- Product: RustDesk
- Version: 1.4.9+67
- Company: Purslane Tech Pte. Ltd.
- Digital signature: Valid
- Signer: PURSLANE
- Issuer: Sectigo Public Code Signing CA EV R36

**SHA256:**

`3CCD9D5E1F14D1013D12E79C8426A07CC057510FE6D6676309771F03DB2BFBDD`

**Original observed command:**

`cmd /C "tasklist | findstr consent.exe"`

The original observation and the December 15 event are documented as separate observations. Their executable paths and command lines must not be treated as the same event.

## 4. December 15 Process Investigation

PowerShell process investigation identified two running RustDesk processes:

| Process | PID | Parent PID |
|---|---:|---:|
| rustdesk.exe | 14228 | 10776 |
| rustdesk.exe --cm | 11576 | 14228 |

Executable path:

`C:\Users\User\AppData\Local\rustdesk\.\rustdesk.exe`

Observed process start times:

- PID 14228: December 15, 2026, 3:48:29 PM
- PID 11576: December 15, 2026, 3:49:26 PM

The parent-child relationship was consistent with the observed RustDesk process hierarchy.

Several Windows `RuntimeBroker.exe` processes were also present during the investigation. They were not named `RuntimeBroker_rustdesk.exe`, so they cannot be assumed to be the same process.

## 5. Analysis

Wazuh rule 92052 detected a command prompt started by an abnormal parent process.

The December 15 alert identified RustDesk as the parent process and recorded a command targeting `RuntimeBroker_rustdesk.exe`.

The observed process hierarchy and running RustDesk instances provide context for the alert.

The evidence is consistent with possible RustDesk process management. However, the available logs do not independently establish the intent of the command or prove that the activity was authorized.

A valid digital signature supports executable identity but does not independently establish that every action performed by the application is safe.

## 6. Response and Recommendations

- Preserve the original Wazuh alerts and Sysmon evidence.
- Confirm RustDesk installation and usage are authorized.
- Review remote-access activity and user authorization.
- Monitor unexpected process creation by remote-access applications.
- Investigate unusual command-line arguments and unexpected parent-child relationships.
- Avoid disabling rule 92052 solely because one event appears legitimate.

## 7. MITRE ATT&CK Mapping

- **T1059.003 – Windows Command Shell**
- Tactic: Execution

This mapping describes the command-shell execution behavior, not proof of malicious activity.

## 8. Conclusion

**Provisional classification:** Likely Benign – Pending Authorization Confirmation.

The investigation demonstrates how Wazuh and Sysmon can identify process execution and support investigation through parent-child relationships, command lines, executable metadata, and process information.

The available evidence does not establish malicious activity or unauthorized remote access.

## 9. Evidence Screenshots

![RustDesk processes](../screenshots/windows11-2/09-IR-004-rustdesk-processes.png)

![RustDesk Wazuh alert](../screenshots/windows11-2/10-IR-004-rustdesk-wazuh-alert.png)

![RustDesk process investigation](../screenshots/windows11-2/11-IR-004-process-investigation.png)

![RustDesk process start times](../screenshots/windows11-2/12-IR-004-rustdesk-start-times.png)

## 10. Lessons Learned

- Process lineage provides valuable investigation context.
- Sysmon Event ID 1 records process creation activity.
- Wazuh rules identify behavior that requires further investigation.
- Digital signatures and hashes help establish executable identity.
- Legitimate remote-access software can generate alerts requiring contextual analysis.
- SIEM alerts should be classified based on evidence rather than severity alone.
