# Windows Audit Policy and PowerShell Logging

> **Document status:** Procedure prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Purpose

Enable the Windows event sources required by the lab scenarios:

- Authentication success and failure.
- Account and group management.
- Process creation with command line.
- Policy and system integrity changes.
- PowerShell script block and module logging.

## 2. Audit policy

### 2.1 Configure with auditpol

Run in an elevated Command Prompt:

```cmd
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Logoff" /success:enable
auditpol /set /subcategory:"Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Process Creation" /success:enable
auditpol /set /subcategory:"Audit Policy Change" /success:enable /failure:enable
auditpol /set /subcategory:"System Integrity" /success:enable /failure:enable
```

Verify:

```cmd
auditpol /get /category:*
```

Subcategory names can vary by Windows language and version. Use the Advanced Audit
Policy interface if a command fails, and record the actual policy.

### 2.2 Enable command line in process creation events

Use Group Policy or the registry:

```text
Computer Configuration > Administrative Templates > System > Audit Process Creation
> Include command line in process creation events = Enabled
```

Registry equivalent:

```cmd
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
```

Verify by creating a process and checking Event ID 4688 for the command line.

### 2.3 PowerShell logging

Enable Script Block Logging and Module Logging through Group Policy:

```text
Computer Configuration > Administrative Templates > Windows Components
> Windows PowerShell
> Turn on PowerShell Script Block Logging = Enabled
> Turn on Module Logging = Enabled
```

Or via registry:

```cmd
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" /v EnableScriptBlockLogging /t REG_DWORD /d 1 /f
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging" /v EnableModuleLogging /t REG_DWORD /d 1 /f
```

Script block logging produces Event ID 4104 in
`Microsoft-Windows-PowerShell/Operational`. Module logging produces Event ID 4103.

### 2.4 Event log size

Increase the maximum size of the Security, System, PowerShell and Sysmon logs to avoid
rollover during tests. Record the configured sizes.

## 3. Required event IDs

| Event ID | Channel | Meaning | Scenario |
|---|---|---|---|
| 4624 | Security | Successful logon | TS-002 |
| 4625 | Security | Failed logon | TS-001, TS-002 |
| 4634 / 4647 | Security | Logoff / user-initiated logoff | Context |
| 4672 | Security | Special privileges assigned | TS-005 |
| 4688 | Security | Process creation | TS-004, TS-007 |
| 4720 | Security | User account created | TS-005 |
| 4726 | Security | User account deleted | TS-005 cleanup |
| 4728 / 4732 / 4756 | Security | Member added to security group | TS-005 |
| 1102 | Security | Audit log cleared | Tamper detection |
| 7045 | System | Service installed | Persistence detection |
| 4103 | PowerShell Operational | Module logging | TS-003 |
| 4104 | PowerShell Operational | Script block logging | TS-003 |

## 4. Verification

| Check | Action | Expected |
|---|---|---|
| Failed logon | Attempt a bad password for a lab account | 4625 in Security log |
| Successful logon | Log on with a lab account | 4624 in Security log |
| Process creation | Run `cmd.exe /c whoami` | 4688 with command line |
| PowerShell script block | Run `Write-Output "SOC-LAB-CHECK"` | 4104 in PowerShell log |
| Account creation | Create and delete a lab user | 4720 and 4726 |
| Group change | Add and remove a lab user from a group | 4732 / 4733 |
| Log clearing | Do not test on a production system | 1102 if tested in the lab |

## 5. Evidence

- `auditpol /get /category:*` output.
- Group Policy or registry settings.
- Sample 4625, 4624, 4688, 4104 and 4720 events.
- Event log size configuration.
- Splunk search showing the events.

## 6. Safety

- Do not change audit policy on production systems without change approval.
- Do not clear logs on production systems.
- Test log clearing only in the isolated lab, if required, and document it.
- Record every policy change so the environment can be reproduced.

## 7. References

- Microsoft Learn, Audit Policy:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/audit-policy>
- Microsoft Learn, Advanced Audit Policy Configuration:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings>
- Microsoft Learn, PowerShell logging:
  <https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_logging_windows>
- Microsoft Learn, Event 4688:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4688>
