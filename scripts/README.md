# SOC Supporting Scripts

## 1. Purpose

This directory is reserved for supporting scripts used in the Enterprise SOC Home Lab.

Scripts may assist with:
- Security event collection.
- Log analysis.
- Detection validation.
- Incident investigation.
- SOC monitoring automation.

## 2. Current Status

No custom automation scripts have been published in this directory yet.

The current lab focuses on Wazuh SIEM deployment, Windows endpoint monitoring, Sysmon event collection, custom detection rules, and manual incident investigation.

## 3. Planned Scripts

| Script | Purpose | Status |
|---|---|---|
| Windows Event Collector | Collect selected Windows event information | Planned |
| Failed Login Analyzer | Summarize repeated authentication failures | Planned |
| Sysmon Process Analyzer | Assist with process event investigation | Planned |
| Alert Summary Generator | Generate investigation summaries | Planned |

## 4. Development Standards

Every published script should include:
- Purpose and functionality.
- Required dependencies.
- Usage instructions.
- Example output.
- Error handling.
- Testing evidence.

## 5. Security Guidelines

- Never store passwords, API keys, tokens, or private keys.
- Do not include sensitive endpoint information.
- Use scripts only on systems you own or are authorized to monitor.
- Review scripts before executing them.
- Document any changes that affect the lab environment.
