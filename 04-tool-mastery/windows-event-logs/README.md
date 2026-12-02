# Windows Event Logs

> **Document status:** Prepared reference — audit policy to be applied and verified in the lab.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Purpose

Windows Event Logs are the native auditing mechanism for Windows operating systems.
They record authentication, account management, process creation, policy changes,
service installation and system health. In the lab they provide authoritative identity
and operating system context for detection and investigation.

## 2. Architecture

```text
Windows components and applications
        |
        v
Event Tracing for Windows (ETW) and audit subsystem
        |
        v
Event logs (Security, System, Application, PowerShell, Sysmon)
        |
        v
Forwarder or agent
        |
        v
Splunk index and analysis
```

### 2.1 Channels

| Channel | Content | Lab relevance |
|---|---|---|
| Security | Authentication, authorization, account and policy events | Primary |
| System | Services, drivers, system events | Service installation (7045) |
| Application | Application errors and events | Context |
| PowerShell/Operational | Script block and module logging | Execution visibility |
| Sysmon/Operational | Endpoint telemetry | Process, network, file |
| Windows Defender/Operational | Defender activity | Context if enabled |

### 2.2 Audit policy

Windows auditing is controlled by:

- Local Security Policy or Group Policy.
- Advanced Audit Policy subcategories.
- Registry settings for specific features such as command-line logging.
- Object access auditing (SACL) for file and registry access.

Auditing must be explicitly enabled. Default settings may not record the events required
for detection.

## 3. Configuration

The lab procedure is in
[`../../02-hands-on-lab/installation/windows-audit-policy.md`](../../02-hands-on-lab/installation/windows-audit-policy.md).

Minimum configuration:

- Logon success and failure.
- Account management success and failure.
- Process creation success, with command line.
- Audit policy change.
- System integrity.
- PowerShell script block logging.
- Sufficient event log size.

## 4. Key event IDs

See [`key-events.md`](key-events.md) for the full reference.

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Logon using explicit credentials |
| 4672 | Special privileges assigned |
| 4688 | Process creation |
| 4720 | User account created |
| 4726 | User account deleted |
| 4728 / 4732 / 4756 | Member added to a security group |
| 1102 | Audit log cleared |
| 7045 | Service installed |
| 4104 | PowerShell script block |

## 5. Monitoring capabilities

- Authentication success and failure patterns.
- Account creation, deletion, enabling and disabling.
- Privileged group membership changes.
- Process creation with command line (when configured).
- Service installation.
- Audit policy changes and log clearing.
- PowerShell script execution.
- System and application health.

## 6. Analysis examples

### 6.1 Failed logons

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddHours(-24)} |
  Select-Object TimeCreated, @{n='User';e={$_.Properties[5].Value}}, @{n='Source';e={$_.Properties[19].Value}} |
  Format-Table -AutoSize
```

Property indexes vary by event version. Verify the event XML before relying on positional
access.

### 6.2 Account creation

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720; StartTime=(Get-Date).AddDays(-1)} |
  Format-List TimeCreated, Message
```

### 6.3 Service installation

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=7045; StartTime=(Get-Date).AddDays(-1)} |
  Format-List TimeCreated, Message
```

### 6.4 Splunk searches

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4625 earliest=-24h
| stats count by TargetUserName, IpAddress
| sort - count
```

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4688 earliest=-24h
| table _time host User NewProcessName CommandLine
| sort _time
```

## 7. Detection use cases

| Use case | Event | Detection |
|---|---|---|
| Failed logon burst | 4625 | DET-001 |
| Password spraying | 4625 | DET-002 |
| Suspicious PowerShell | 4104 | DET-003 |
| Process creation | 4688 | DET-004 |
| Account and group changes | 4720, 4732 | DET-005 |
| Log tampering | 1102 | Supporting detection |
| Service persistence | 7045 | Supporting detection |

## 8. Limitations

- Audit policy must be enabled; default settings are incomplete.
- Command line is not recorded by default in 4688.
- Event log size and retention are limited; logs can roll over.
- High-volume environments generate significant noise.
- Attackers with administrative access can clear or modify logs.
- Event schemas and property indexes vary by Windows version.
- Some activity is not audited without object access SACLs.
- Logs may contain personal or sensitive data.

## 9. Evidence to collect

- `auditpol /get /category:*` output.
- Group Policy or registry settings.
- Sample events for each required ID.
- Event log size and retention settings.
- Splunk search results.
- Any audit gap discovered.

## 10. References

- Microsoft Learn, Windows security auditing:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/>
- Microsoft Learn, Advanced Audit Policy:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings>
- Microsoft Learn, Event 4688:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4688>
- Microsoft Learn, Event 4625:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4625>
- Microsoft Learn, PowerShell logging:
  <https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_logging_windows>
