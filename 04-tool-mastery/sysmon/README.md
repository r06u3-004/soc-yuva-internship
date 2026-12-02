# Sysmon

> **Document status:** Prepared reference — not installed or validated in this repository.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Purpose

Microsoft Sysmon (System Monitor) is a Windows system service and device driver that
records detailed system activity to the Windows event log. In the lab it provides the
endpoint telemetry needed to detect process execution, network connections, file
creation and registry changes.

Sysmon is not an antivirus or EDR. It provides telemetry for analysis and detection by a
SIEM or other platform.

## 2. Architecture

```text
Windows kernel
    |
    v
Sysmon driver and service
    |
    v
Microsoft-Windows-Sysmon/Operational event log
    |
    v
Universal Forwarder
    |
    v
Splunk index and detections
```

### 2.1 Components

| Component | Function |
|---|---|
| Sysmon driver | Observes kernel and user-mode activity |
| Sysmon service | Writes events and applies configuration |
| Configuration file | Includes and excludes events and fields |
| Operational event log | Stores structured XML events |
| Forwarder | Sends events to the SIEM |

## 3. Installation and configuration

The lab procedure is in
[`../../02-hands-on-lab/installation/sysmon.md`](../../02-hands-on-lab/installation/sysmon.md).

Key configuration decisions:

- Which event IDs are enabled.
- Which processes and paths are included or excluded.
- Whether command lines and hashes are recorded.
- Whether network events are filtered by destination.
- How noisy events such as image loads are handled.
- How the configuration is versioned.

Record the configuration source, version, hash and date.

## 4. Data sources and key events

| Event ID | Event | Security value |
|---|---|---|
| 1 | Process creation | Process lineage, command line, user, hashes |
| 2 | File creation time changed | Timestomping |
| 3 | Network connection | Destination, port, process |
| 4 | Sysmon service state changed | Tampering |
| 5 | Process terminated | Context |
| 6 | Driver loaded | Vulnerable or malicious driver |
| 7 | Image loaded | DLL analysis |
| 8 | CreateRemoteThread | Process injection |
| 9 | RawAccessRead | Disk access |
| 10 | ProcessAccess | Credential access (for example LSASS) |
| 11 | FileCreate | Ransomware-like activity, drops |
| 12 | RegistryEvent (create/delete) | Persistence |
| 13 | RegistryEvent (set value) | Configuration changes |
| 14 | RegistryEvent (rename) | Persistence |
| 15 | FileCreateStreamHash | Downloaded files |
| 17 | PipeEvent (created) | Named pipe communication |
| 18 | PipeEvent (connected) | Named pipe communication |
| 22 | DNS query | Domain resolution |
| 23 | FileDelete (archived) | Deletion activity |
| 25 | ProcessTampering | Process hollowing or image modification |
| 26 | FileDeleteDetected | Deletion activity |

Event availability depends on the Sysmon version and configuration. Verify in the lab.

## 5. Monitoring capabilities

- Process execution with parent-child relationships.
- Command-line visibility for living-off-the-land activity.
- Network connections by process.
- File creation and deletion.
- Registry persistence locations.
- DNS queries.
- Driver and image loads.
- Process access and injection indicators.

## 6. Analysis examples

### 6.1 Process tree for a host

```spl
index=sysmon EventCode=1 host=<hostname> earliest=-1h
| table _time User ParentImage Image CommandLine
| sort _time
```

### 6.2 PowerShell network connections

```spl
index=sysmon EventCode=3 Image="*\\powershell.exe" earliest=-24h
| stats count by DestinationIp, DestinationPort
| sort - count
```

### 6.3 Files created in a user directory

```spl
index=sysmon EventCode=11 earliest=-24h
| where like(lower(TargetFilename), "%\\users\\%")
| stats count by Image, TargetFilename
| sort - count
```

### 6.4 LSASS process access

```spl
index=sysmon EventCode=10 earliest=-24h
| where like(lower(TargetImage), "%\\lsass.exe")
| stats count by SourceImage, GrantedAccess
| sort - count
```

`GrantedAccess` values require interpretation. Not every access is malicious; security
products and administrative tools may access LSASS.

## 7. Detection use cases

| Use case | Event | Detection |
|---|---|---|
| Encoded PowerShell | 1 | DET-003 |
| WMI-spawned process | 1 | DET-004 |
| Suspicious outbound connection | 3 | DET-006 |
| Mass file creation | 11 | DET-007 |
| Registry persistence | 12/13/14 | Supporting evidence |
| Credential access | 10 | Supporting evidence |
| DNS anomaly | 22 | Supporting evidence |

## 8. Limitations

- Windows-only.
- Highly dependent on configuration quality.
- Exclusions can create blind spots.
- High event volume if configured broadly.
- Command lines may contain sensitive data.
- Attackers with kernel-level access may tamper with Sysmon.
- Sysmon is not a full forensic acquisition tool.

## 9. Evidence to collect

- Sysmon version and configuration hash.
- Service status.
- Sample Event ID 1, 3, 11 and 22.
- Splunk search showing the events.
- Any configuration change and its reason.
- False positives observed.

## 10. References

- Sysmon documentation:
  <https://learn.microsoft.com/sysinternals/downloads/sysmon>
- Sysmon event reference:
  <https://learn.microsoft.com/sysinternals/downloads/sysmon#events>
- SwiftOnSecurity configuration:
  <https://github.com/SwiftOnSecurity/sysmon-config>
- Olaf Hartong modular configuration:
  <https://github.com/olafhartong/sysmon-modular>
- TrustedSec Sysmon Community Guide:
  <https://github.com/trustedsec/SysmonCommunityGuide>
