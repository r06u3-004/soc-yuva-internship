# Windows Security Event Reference

> **Document status:** Prepared reference — verify event details against the Windows version in use.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Authentication events

| Event ID | Name | Key fields | Security relevance |
|---|---|---|---|
| 4624 | An account was successfully logged on | `TargetUserName`, `LogonType`, `IpAddress`, `WorkstationName`, `LogonProcessName` | Successful access; baseline and correlation |
| 4625 | An account failed to log on | `TargetUserName`, `Status`, `SubStatus`, `LogonType`, `IpAddress` | Brute force, spraying, stale credentials |
| 4634 | An account was logged off | `TargetUserName`, `LogonType` | Session context |
| 4647 | User initiated logoff | `TargetUserName` | Session context |
| 4648 | A logon was attempted using explicit credentials | `SubjectUserName`, `TargetUserName`, `TargetServerName` | Lateral movement, credential use |
| 4672 | Special privileges assigned to new logon | `SubjectUserName`, `PrivilegeList` | Administrative activity |
| 4776 | The domain controller attempted to validate credentials | `TargetUserName`, `Status` | NTLM authentication |
| 4768 | A Kerberos authentication ticket was requested | `TargetUserName`, `ServiceName`, `IpAddress` | Kerberos activity |
| 4769 | A Kerberos service ticket was requested | `TargetUserName`, `ServiceName`, `IpAddress` | Service access, Kerberoasting indicators |
| 4771 | Kerberos pre-authentication failed | `TargetUserName`, `Status` | Password guessing |

## 2. Account management

| Event ID | Name | Security relevance |
|---|---|---|
| 4720 | A user account was created | Unauthorized persistence |
| 4722 | A user account was enabled | Reactivation of dormant account |
| 4723 | An attempt was made to change an account password | Account takeover |
| 4724 | An attempt was made to reset an account password | Helpdesk or attacker activity |
| 4725 | A user account was disabled | Defence or attacker action |
| 4726 | A user account was deleted | Cleanup or sabotage |
| 4738 | A user account was changed | Attribute or privilege change |
| 4740 | A user account was locked out | Brute force outcome |
| 4767 | A user account was unlocked | Helpdesk activity |

## 3. Group management

| Event ID | Name | Security relevance |
|---|---|---|
| 4728 | Member added to a global security group | Privilege escalation |
| 4729 | Member removed from a global security group | Privilege change |
| 4732 | Member added to a local security group | Local administrator escalation |
| 4733 | Member removed from a local security group | Privilege change |
| 4756 | Member added to a universal security group | Domain-wide privilege |
| 4757 | Member removed from a universal security group | Privilege change |

## 4. Process and service

| Event ID | Name | Security relevance |
|---|---|---|
| 4688 | A new process has been created | Execution, command line if enabled |
| 4689 | A process has exited | Process lifetime |
| 4697 | A service was installed in the system | Persistence |
| 7045 | A service was installed (System log) | Persistence |
| 4906 | The crash dump setting was changed | Defence evasion or diagnostics |

## 5. Policy and integrity

| Event ID | Name | Security relevance |
|---|---|---|
| 1102 | The audit log was cleared | Anti-forensics |
| 4719 | System audit policy was changed | Detection evasion |
| 4739 | Domain policy was changed | Policy tampering |
| 4907 | Auditing settings on an object were changed | Access control tampering |
| 6416 | A new external device was recognized | Data exfiltration or insider activity |

## 6. PowerShell

| Event ID | Channel | Name | Security relevance |
|---|---|---|---|
| 4103 | PowerShell/Operational | Module logging | Command and script visibility |
| 4104 | PowerShell/Operational | Script block logging | Deobfuscated script content |
| 400 | PowerShell/Operational | Engine state changed | Session start |
| 403 | PowerShell/Operational | Engine state changed | Session end |

Script block logging records script content after deobfuscation in many cases. It does
not record every interactive command, and it can contain sensitive data.

## 7. Logon types

| Type | Meaning | Typical scenario |
|---|---|---|
| 2 | Interactive | Local keyboard logon |
| 3 | Network | SMB, shared folder, remote access |
| 4 | Batch | Scheduled task |
| 5 | Service | Service account |
| 7 | Unlock | Workstation unlock |
| 8 | NetworkCleartext | Credentials sent in cleartext |
| 9 | NewCredentials | `runas /netonly` |
| 10 | RemoteInteractive | RDP |
| 11 | CachedInteractive | Cached domain credentials |

## 8. Status and substatus codes

Common 4625 status codes:

| Code | Meaning |
|---|---|
| `0xC000006D` | Bad username or password |
| `0xC000006A` | Correct username, bad password |
| `0xC0000064` | Username does not exist |
| `0xC000006F` | Logon outside authorized hours |
| `0xC0000070` | Logon from unauthorized workstation |
| `0xC0000071` | Password expired |
| `0xC0000072` | Account disabled |
| `0xC0000133` | Clock skew |
| `0xC000015B` | Logon type not granted |
| `0xC0000234` | Account locked out |

Codes can vary. Verify against Microsoft documentation and the event XML.

## 9. Investigation guidance

- Always confirm the event version and field names.
- Correlate 4625 with 4624 for the same account and source.
- Check `LogonType`; network logons have different meaning from interactive logons.
- Review account management events around the same time.
- Check for 1102 and 4719 when activity seems incomplete.
- Use Sysmon for process lineage that native logs may not provide.
- Do not assume a single event proves compromise.

## 10. References

- Microsoft Learn, Security auditing events:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/security-auditing-overview>
- Microsoft Learn, Event 4624:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4624>
- Microsoft Learn, Event 4625:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4625>
- Microsoft Learn, Event 4688:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4688>
- Microsoft Learn, Event 4720:
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4720>
- Ultimate Windows Security event reference:
  <https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/>
