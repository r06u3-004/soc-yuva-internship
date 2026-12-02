# Sysmon Installation and Configuration

> **Document status:** Procedure prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Purpose

Install Microsoft Sysmon on the Windows lab endpoint to collect detailed process,
network, file and registry telemetry for detection and investigation.

## 2. Prerequisites

- Windows 10/11 lab VM with administrative access.
- Sysmon package from Microsoft Sysinternals.
- A reviewed Sysmon configuration file.
- Snapshot of the clean Windows VM.
- Splunk Universal Forwarder or another collection path for the Sysmon operational log.

## 3. Configuration source

Use a documented community or custom configuration, for example:

- SwiftOnSecurity Sysmon configuration.
- Olaf Hartong Sysmon modular configuration.
- A minimal custom configuration limited to the events required by the lab.

Record the exact source, version and date. Review the configuration before use; do not
assume a public configuration is appropriate for every environment.

The configuration should cover, at minimum:

| Event ID | Event | Lab use |
|---|---|---|
| 1 | Process creation | Process lineage, command lines |
| 3 | Network connection | Outbound connection scenarios |
| 7 | Image loaded | Optional DLL analysis |
| 8 | CreateRemoteThread | Optional injection analysis |
| 10 | Process access | Optional credential access analysis |
| 11 | File created | Ransomware-like file activity |
| 12/13/14 | Registry events | Persistence and configuration changes |
| 22 | DNS query | Domain analysis |

## 4. Installation

Open an elevated PowerShell or Command Prompt in the Sysmon directory:

```powershell
.\Sysmon64.exe -accepteula -i .\sysmonconfig.xml
```

Verify the service:

```powershell
Get-Service Sysmon64
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```

Update an existing configuration:

```powershell
.\Sysmon64.exe -c .\sysmonconfig.xml
```

Uninstall, if required:

```powershell
.\Sysmon64.exe -u
```

## 5. Configuration validation

| Check | Command | Expected result |
|---|---|---|
| Service status | `Get-Service Sysmon64` | Running |
| Event channel | `Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10` | Events present |
| Process event | Start `notepad.exe`, then search Event ID 1 | Event contains Image and CommandLine |
| Network event | `Test-NetConnection <lab-ip> -Port 80` | Event ID 3 recorded if configured |
| File event | Create a file in `C:\SOCLab\` | Event ID 11 recorded if configured |
| DNS event | `Resolve-DnsName <lab-host>` | Event ID 22 recorded if configured |

If events are missing, check the configuration exclusions and the Sysmon service log.

## 6. Forwarding to Splunk

Configure the Universal Forwarder to monitor:

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = sysmon
```

Verify that Sysmon events appear in Splunk with the expected fields (`Image`,
`CommandLine`, `ParentImage`, `User`, `DestinationIp`, `DestinationPort`,
`TargetFilename`).

## 7. Common issues

| Issue | Likely cause | Resolution |
|---|---|---|
| No Sysmon events | Service not running | Start the service and check the event log |
| Process events missing | Configuration excludes the process | Review include/exclude rules |
| No command line | Event ID 1 not configured with command line | Update configuration |
| Network events missing | Event ID 3 excluded | Review network filtering |
| Duplicate events | Multiple forwarders or inputs | Check forwarder configuration |

## 8. Evidence

- Sysmon version.
- Configuration source and hash.
- Service status.
- Sample Event ID 1, 3 and 11.
- Splunk search showing Sysmon events.
- Any configuration changes made during the lab.

## 9. References

- Sysmon documentation:
  <https://learn.microsoft.com/sysinternals/downloads/sysmon>
- Sysmon configuration guidance:
  <https://github.com/SwiftOnSecurity/sysmon-config>
- Olaf Hartong Sysmon modular:
  <https://github.com/olafhartong/sysmon-modular>
- Splunk Add-on for Microsoft Windows:
  <https://splunkbase.splunk.com/app/742>
