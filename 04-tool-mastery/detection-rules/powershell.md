# DET-003 — Suspicious PowerShell Execution

> **Document status:** Documented — not deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Detection objective

Detect PowerShell execution patterns commonly used to hide intent or execute encoded
content, while preserving context for triage. The detection combines process command
line evidence with script block logging.

## 2. Data source

| Item | Value |
|---|---|
| Index | `sysmon`, `wineventlog` (confirm) |
| Sourcetype | Sysmon operational; `WinEventLog:PowerShell` |
| Event IDs | Sysmon 1; PowerShell 4104 (optional 4103) |
| Required fields | `Image`, `ParentImage`, `CommandLine`, `User`, `ScriptBlockText` |
| Prerequisites | Sysmon process creation; PowerShell script block logging |

## 3. Query

### 3.1 Encoded or hidden PowerShell

```spl
index=sysmon EventCode=1 Image="*\\powershell.exe" earliest=-24h
| eval cmd=lower(CommandLine)
| where like(cmd, "%-encodedcommand%")
     OR like(cmd, "%-enc %")
     OR (like(cmd, "%-windowstyle hidden%") AND like(cmd, "%-noprofile%"))
| table _time host User ParentImage Image CommandLine
| sort _time
```

### 3.2 Suspicious script block content

```spl
index=wineventlog sourcetype="WinEventLog:PowerShell" EventCode=4104 earliest=-24h
| eval script=lower(ScriptBlockText)
| where match(script, "(downloadstring|invoke-expression|frombase64string|net[.]webclient|amsiutils|bypass)")
| table _time host ScriptBlockText
| sort _time
```

### 3.3 Combined context

```spl
(index=sysmon EventCode=1 Image="*\\powershell.exe")
OR (index=wineventlog sourcetype="WinEventLog:PowerShell" EventCode=4104) earliest=-1h
| eval indicator=case(
    EventCode=1 AND like(lower(CommandLine), "%-encodedcommand%"), "encoded_command",
    EventCode=1 AND like(lower(CommandLine), "%-windowstyle hidden%"), "hidden_window",
    EventCode=4104 AND like(lower(ScriptBlockText), "%downloadstring%"), "download_string",
    true(), null())
| where isnotnull(indicator)
| stats values(indicator) as indicators values(CommandLine) as command_lines
        values(ScriptBlockText) as script_blocks
        by host, User
```

## 4. Explanation

- `-EncodedCommand` hides the command text from casual inspection and is common in
  malicious scripts, but also used by legitimate software.
- `-WindowStyle Hidden` hides the console window and is suspicious when combined with
  other flags or unusual parent processes.
- Script block logging (4104) records script content and can reveal deobfuscated code.
- The combined query groups indicators by host and user to provide context.

The regex is illustrative. Validate field names and tune keywords to avoid matching
legitimate administration scripts.

## 5. Expected observable behaviour

During TS-003:

- Sysmon Event ID 1 for `powershell.exe` with `-EncodedCommand`, `-NoProfile`,
  `-NonInteractive` and `-WindowStyle Hidden`.
- PowerShell Event ID 4104 containing the benign marker string.
- The alert identifies the host, user, parent process and command line.
- The script block content is visible for analysis.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Execution | Command and Scripting Interpreter: PowerShell | T1059.001 |
| Defense Evasion | Obfuscated Files or Information | T1027 |
| Defense Evasion | System Binary Proxy Execution | T1218 (if a signed binary is used) |
| Command and Control | Application Layer Protocol | T1071 (if network activity follows) |

## 7. False-positive considerations

| Source | Why it may trigger | Mitigation |
|---|---|---|
| Software deployment | Encoded installers or management scripts | Allow-list signed deployment processes |
| Configuration management | Hidden background scripts | Baseline approved parent processes and paths |
| Monitoring agents | PowerShell-based checks | Document agent command lines |
| Administrative scripts | `Invoke-Expression` for legitimate automation | Require signed scripts and change records |
| Malware analysis tools | Intentional obfuscation | Exclude the isolated analysis environment |

Do not exclude all encoded PowerShell; attackers rely on that gap.

## 8. Investigation recommendations

1. Identify the parent process and whether it is expected.
2. Inspect the full command line and user context.
3. Decode Base64 only in a safe, non-executing way; never run decoded content.
4. Review 4104 script block content for downloads, persistence or credential access.
5. Check network connections from the same process (Sysmon 3, Suricata).
6. Review file creation, registry changes and scheduled tasks.
7. Determine whether the script is signed or matches an approved deployment.
8. Check other hosts for the same command line or script hash.
9. Escalate if the parent is Office, a browser, a script host or an unusual service.
10. Preserve the command line and script block as evidence.

## 9. Validation status

| Field | Value |
|---|---|
| Test scenario | TS-003 |
| Status | Not validated |
| Last tested | — |
| Result | — |
| Evidence | — |

## 10. Tuning and limitations

- Script block logging may be disabled or bypassed.
- 4104 content can be large and may contain sensitive data.
- Encoded commands are used by legitimate software.
- Command line logging depends on Sysmon or 4688 configuration.
- Attackers can use other interpreters (cmd, Python, WMI, .NET) not covered here.
- The keyword list requires maintenance and can create false positives.

## 11. Evidence to collect

- Sysmon Event ID 1 with the full command line.
- PowerShell 4104 script block.
- Parent process and user.
- Related network and file events.
- Alert screenshot and time.
- Triage decision and severity.
- KPI timings.

## 12. References

- MITRE ATT&CK T1059.001:
  <https://attack.mitre.org/techniques/T1059/001/>
- MITRE ATT&CK T1027:
  <https://attack.mitre.org/techniques/T1027/>
- Microsoft Learn, PowerShell logging:
  <https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_logging_windows>
- Microsoft Learn, Event 4104:
  <https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_logging_windows>
- Splunk `like` function:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Like>
