# IR-004: RustDesk Process Detection — Wazuh Rule 92052

## 1. Incident Overview

- **Incident ID:** IR-004
- **Detection Platform:** Wazuh SIEM
- **Agent:** windows11-2
- **Rule ID:** 92052
- **Severity:** Level 4
- **Detection:** Windows command prompt started by an abnormal process
- **Classification:** Likely benign activity (pending user confirmation)

## 2. Detection Details

Wazuh detected cmd.exe launched by:

`D:\RustDesk\rustdesk.exe`

Command executed:

`"cmd" /C "tasklist | findstr consent.exe"`

## 3. Investigation Evidence

**Executable information**
- Product: RustDesk
- Version: 1.4.9+67
- Company: Purslane Tech Pte. Ltd.
- File description: RustDesk Remote Desktop

**Digital signature**
- Status: Valid
- Signer: PURSLANE
- Issuer: Sectigo Public Code Signing CA EV R36

**SHA256**
`3CCD9D5E1F14D1013D12E79C8426A07CC057510FE6D6676309771F03DB2BFBDD`

**File metadata**
- Creation: 2025-10-11 21:25:28
- Last modified: 2026-08-26 22:51:48
- Size: 366,960 bytes

## 4. Analysis

The parent process is a digitally signed RustDesk executable. The command checks whether consent.exe is running, which is consistent with remote-support software checking for an authorization prompt.

The available evidence supports a likely benign explanation. A valid signature alone does not prove that a file is harmless.

## 5. Response

- Preserve the original Wazuh alert.
- Do not disable rule 92052.
- Confirm RustDesk was intentionally installed and authorized.
- Monitor future process execution from remote-support software.
- Investigate unexpected parent processes and unusual command lines.

## 6. Conclusion

**Provisional classification:** Likely Benign / Expected Administrative Activity.

This investigation demonstrates the importance of validating SIEM alerts using process lineage, executable metadata, digital signatures, and hashes.

## 7. MITRE ATT&CK

- T1059.003 — Windows Command Shell

## 8. Lessons Learned

- SIEM alerts require contextual investigation.
- Process lineage helps identify suspicious activity.
- Digital signatures and hashes support forensic analysis.
- Detection rules should be tuned carefully to preserve visibility.
