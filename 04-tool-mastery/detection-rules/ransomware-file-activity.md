# DET-007 — Ransomware-Like File Activity

> **Document status:** Documented — not deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Detection objective

Detect mass file creation or renaming with ransomware-like extensions, and detect
commands associated with recovery inhibition, such as shadow copy deletion.

## 2. Data source

| Item | Value |
|---|---|
| Index | `sysmon`, `wineventlog` (confirm) |
| Sourcetype | Sysmon operational; `WinEventLog:Security` |
| Event IDs | Sysmon 1 and 11; Security 4688 |
| Required fields | `Image`, `TargetFilename`, `CommandLine`, `User`, `host` |
| Prerequisites | Sysmon file creation and process creation logging |

## 3. Query

### 3.1 Mass file creation with suspicious extensions

```spl
index=sysmon EventCode=11 earliest=-24h
| eval ext=lower(replace(TargetFilename, "^.*[.]", ""))
| eval ext=lower(ext)
| where ext IN ("locked", "encrypted", "crypt", "enc", "crypto")
| bin _time span=5m
| stats count as file_count
        values(TargetFilename) as sample_files
        by _time, host, Image, User
| where file_count >= 30
| sort - file_count
```

### 3.2 Shadow copy or backup deletion commands

```spl
index=sysmon EventCode=1 earliest=-24h
| eval cmd=lower(CommandLine)
| where like(cmd, "%vssadmin%delete%shadows%")
     OR like(cmd, "%vssadmin%resize%shadowstorage%")
     OR like(cmd, "%wbadmin%delete%catalog%")
     OR like(cmd, "%wbadmin%delete%backup%")
     OR like(cmd, "%bcdedit%recoveryenabled no%")
| table _time host User ParentImage Image CommandLine
| sort _time
```

### 3.3 Security log clearing

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=1102 earliest=-24h
| table _time host SubjectUserName
```

### 3.4 Ransom note file creation

```spl
index=sysmon EventCode=11 earliest=-24h
| where match(lower(TargetFilename), "(readme|restore|decrypt|recover).*[.](txt|html|hta)$")
| table _time host Image TargetFilename
| sort _time
```

## 4. Explanation

- Ransomware creates or renames many files in a short period, often with a new extension.
- A threshold of 30 files in five minutes is illustrative and must be baselined against
  normal application behavior.
- Deleting shadow copies or backups is a common precursor to encryption and is high
  severity.
- Log clearing may indicate anti-forensic activity.
- Ransom notes are a strong contextual signal but can be named differently.

The queries are examples and do not detect encryption itself. They detect observable
behaviour around it.

## 5. Expected observable behaviour

During TS-007:

- Sysmon Event ID 11 for 60 files ending in `.locked`.
- `Image` likely `powershell.exe`; `User` is the lab test account.
- The alert fires when the count threshold is met.
- `vssadmin list shadows` is read-only and should not trigger the deletion branch.
- No real file is encrypted.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|---|---|---|
| Impact | Data Encrypted for Impact | T1486 |
| Impact | Inhibit System Recovery | T1490 |
| Defense Evasion | Indicator Removal: Clear Windows Event Logs | T1070.001 |
| Impact | Service Stop | T1489 (related) |
| Impact | Data Destruction | T1485 (related) |

## 7. False-positive considerations

| Source | Why it may trigger | Mitigation |
|---|---|---|
| Software installers | Create many files quickly | Baseline installer processes and paths |
| Backup or archive tools | Create compressed or encrypted files | Allow-list backup processes |
| Disk encryption software | Legitimate encryption activity | Correlate with change records |
| File synchronization | Bulk file creation | Document sync clients |
| Log rotation | Many small files | Exclude known log paths |
| Test scenario | Intentional canary files | Mark as benign true positive |

Do not suppress file activity globally; that would remove a key ransomware detection.

## 8. Investigation recommendations

1. Identify the process and user creating the files.
2. Determine the file path and whether it is a user, shared or backup location.
3. Check the number and rate of file changes.
4. Look for ransom notes and renamed extensions.
5. Check for shadow copy or backup deletion.
6. Review authentication and lateral movement around the same time.
7. Check other hosts for the same process or extension.
8. Isolate the host immediately if malicious encryption is suspected.
9. Preserve evidence before cleanup; do not delete files needed for analysis.
10. Escalate to incident response and business owners.

## 9. Validation status

| Field | Value |
|---|---|
| Test scenario | TS-007 |
| Status | Not validated |
| Last tested | — |
| Result | — |
| Evidence | — |
| Branches validated | None |

## 10. Tuning and limitations

- Volume thresholds vary widely by environment.
- Encryption may happen without mass file creation events if telemetry is missing.
- Attackers may use intermittent or slow encryption to evade thresholds.
- Legitimate backup and encryption tools can trigger the rule.
- Sysmon file creation logging must include the target paths.
- Shadow copy deletion may require administrative privileges and specific commands.
- The scenario validates mass file creation only, not actual encryption.

## 11. Evidence to collect

- Sysmon Event ID 11 sample and count.
- Process and user context.
- File extension and path.
- Ransom note if present.
- Shadow copy or backup deletion events.
- Alert screenshot and time.
- Triage decision and severity.
- KPI timings.

## 12. References

- MITRE ATT&CK T1486:
  <https://attack.mitre.org/techniques/T1486/>
- MITRE ATT&CK T1490:
  <https://attack.mitre.org/techniques/T1490/>
- CISA #StopRansomware:
  <https://www.cisa.gov/stopransomware>
- Microsoft Learn, Sysmon:
  <https://learn.microsoft.com/sysinternals/downloads/sysmon>
- Splunk `mvindex`:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Mvindex>
