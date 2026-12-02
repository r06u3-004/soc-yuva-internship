# DET-004 — Suspicious Process Creation

> **Document status:** Documented — not deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Detection objective

Detect process creation patterns that are uncommon in normal user activity and are
frequently associated with execution, lateral movement or tool download. The detection
uses parent-child lineage and command-line context.

## 2. Data source

| Item | Value |
|---|---|
| Index | `sysmon` (confirm) |
| Sourcetype | Sysmon operational |
| Event ID | 1 (process creation) |
| Required fields | `Image`, `ParentImage`, `CommandLine`, `User`, `CurrentDirectory`, `Hashes` |
| Prerequisites | Sysmon with command line and parent process logging |

## 3. Query

### 3.1 Office or WMI spawning a shell

```spl
index=sysmon EventCode=1 earliest=-24h
| eval parent=lower(ParentImage), image=lower(Image)
| where (like(parent, "%\\winword.exe")
      OR like(parent, "%\\excel.exe")
      OR like(parent, "%\\powerpnt.exe")
      OR like(parent, "%\\outlook.exe")
      OR like(parent, "%\\wmiprvse.exe"))
     AND (like(image, "%\\cmd.exe")
      OR like(image, "%\\powershell.exe")
      OR like(image, "%\\pwsh.exe")
      OR like(image, "%\\wscript.exe")
      OR like(image, "%\\cscript.exe")
      OR like(image, "%\\mshta.exe")
      OR like(image, "%\\rundll32.exe"))
| table _time host User ParentImage Image CommandLine
| sort _time
```

### 3.2 Certutil download or decode

```spl
index=sysmon EventCode=1 Image="*\\certutil.exe" earliest=-24h
| eval cmd=lower(CommandLine)
| where like(cmd, "%-urlcache%")
     OR like(cmd, "% -split%")
     OR like(cmd, "%-decode%")
     OR like(cmd, "%-decodehex%")
| table _time host User ParentImage Image CommandLine
| sort _time
```

### 3.3 Script host spawning a shell

```spl
index=sysmon EventCode=1 earliest=-24h
| eval parent=lower(ParentImage), image=lower(Image)
| where (like(parent, "%\\wscript.exe") OR like(parent, "%\\cscript.exe") OR like(parent, "%\\mshta.exe"))
     AND (like(image, "%\\cmd.exe") OR like(image, "%\\powershell.exe") OR like(image, "%\\rundll32.exe"))
| table _time host User ParentImage Image CommandLine
| sort _time
```

## 4. Explanation

- Office applications spawning command interpreters is unusual in most environments and
  is a common phishing execution pattern.
- `WmiPrvSE.exe` spawning a shell may indicate WMI-based execution or lateral movement.
- `certutil.exe` is a legitimate certificate utility but is abused to download or decode
  files.
- Script hosts spawning shells can indicate malicious script execution.
- Parent-child relationships are more resilient than file hashes but still require
  environment context.

The queries are illustrative. Validate parent paths and add environment-specific
allow-lists.

## 5. Expected observable behaviour

During TS-004:

- Sysmon Event ID 1 with `ParentImage` ending in `WmiPrvSE.exe`.
- `Image` ending in `cmd.exe`.
- Command line containing `whoami` and `C:\SOCLab\ts004-whoami.txt`.
- The alert identifies the host, user, parent and child process.
- The file `ts004-whoami.txt` is created.

The Office and certutil branches are not validated by TS-004.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Execution | Windows Management Instrumentation | T1047 |
| Execution | Command and Scripting Interpreter | T1059 |
| Initial Access | Phishing | T1566 (Office parent context) |
| Command and Control | Ingress Tool Transfer | T1105 (certutil download) |
| Defense Evasion | System Binary Proxy Execution | T1218 |

## 7. False-positive considerations

| Source | Why it may trigger | Mitigation |
|---|---|---|
| Software deployment | WMI is used for legitimate remote management | Allow-list deployment hosts and service accounts |
| Office macros | Approved business macros may spawn processes | Baseline approved macros and sign them |
| Admin scripts | Certutil used for certificate operations | Exclude documented certificate workflows |
| Backup or monitoring tools | Script hosts spawn utilities | Document tool behaviour |
| Vulnerability scanners | Remote command execution checks | Allow-list scanner accounts |

Do not allow-list `WmiPrvSE.exe` globally; that would remove a valuable detection.

## 8. Investigation recommendations

1. Identify the parent process path and signature.
2. Inspect the full command line and user context.
3. Determine whether the parent is interactive or service-driven.
4. Check the process hash and signature.
5. Review network connections and file creation by the child process.
6. Check for persistence (services, scheduled tasks, registry).
7. Search other hosts for the same parent-child pair or command line.
8. Determine whether a change ticket or deployment explains the activity.
9. Isolate the host if malicious execution is confirmed.
10. Preserve process events and related files.

## 9. Validation status

| Field | Value |
|---|---|
| Test scenario | TS-004 |
| Status | Not validated |
| Last tested | — |
| Result | — |
| Evidence | — |
| Branches validated | None |

## 10. Tuning and limitations

- Parent-child relationships vary by Windows version and application.
- Sysmon must record parent image and command line.
- Attackers can use other parents or direct system calls.
- Legitimate management tools produce similar patterns.
- The rule does not assess the content or intent of the child process.
- Multiple branches require separate validation.

## 11. Evidence to collect

- Sysmon Event ID 1 for parent and child.
- Command line and user.
- Created file or network connection.
- Process hash and signature, if available.
- Alert screenshot and time.
- Triage decision.
- KPI timings.

## 12. References

- MITRE ATT&CK T1047:
  <https://attack.mitre.org/techniques/T1047/>
- MITRE ATT&CK T1059:
  <https://attack.mitre.org/techniques/T1059/>
- Microsoft Learn, Sysmon:
  <https://learn.microsoft.com/sysinternals/downloads/sysmon>
- Splunk `like` function:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Like>
