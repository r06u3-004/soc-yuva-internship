# TS-007 — Ransomware-Like File Activity

> **Document status:** Scenario prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Metadata

| Field | Value |
|---|---|
| Test ID | TS-007 |
| Scenario | Mass creation of files with a ransomware-like extension in a canary directory |
| ATT&CK | T1486 — Data Encrypted for Impact; T1490 — Inhibit System Recovery (discovery only) |
| Detection | DET-007 |
| Risk | Medium |
| Execution status | Not executed |
| Evidence prefix | `TASK-02-detection-test-007` |

## 2. Objective

Generate a high volume of file creation events with a suspicious extension in a
dedicated canary directory, then verify that the SIEM detects the mass-file behaviour.

No file is encrypted. No real data is touched. The scenario uses a disposable directory
created for the test.

## 3. Preconditions

- Sysmon Event ID 11 is collected.
- Splunk receives Sysmon file creation events.
- The canary directory `C:\SOCLab\canary` does not contain real data.
- Snapshot `pre-ts-007` exists.
- The lab VM has enough disk space for small text files.
- Lab network is isolated.

## 4. Procedure

Record `t_start` before the first command.

```powershell
$dir = 'C:\SOCLab\canary'
New-Item -ItemType Directory -Path $dir -Force | Out-Null

1..60 | ForEach-Object {
    $name = 'document-{0:D3}.locked' -f $_
    Set-Content -Path (Join-Path $dir $name) -Value "SOC-LAB-TS-007 benign canary file $_"
}

Set-Content -Path (Join-Path $dir 'README_RESTORE.txt') `
    -Value 'Benign lab simulation. No data was encrypted and no real files were affected.'

# Read-only discovery of shadow copies. Does not delete or modify anything.
vssadmin list shadows
```

Record `t_end` after the commands complete.

Do **not** run `vssadmin delete shadows`, encrypt real files, disable recovery or modify
backups. Those actions are outside the scope of this benign scenario.

## 5. Expected telemetry

| Source | Event | Key fields |
|---|---|---|
| Sysmon | 11 | `TargetFilename` ends with `.locked`, `Image=powershell.exe` |
| Sysmon | 1 | PowerShell command line containing the canary path |
| Security | 4688 (if enabled) | PowerShell process creation |
| File system | N/A | 60 `.locked` files and one text note |

## 6. Detection under test

DET-007 — ransomware-like file activity. See
[`../../04-tool-mastery/detection-rules/ransomware-file-activity.md`](../../04-tool-mastery/detection-rules/ransomware-file-activity.md).

Expected behaviour: the alert fires when file creation events with a suspicious
extension exceed the configured threshold within the window. Document the actual count,
window and extension pattern.

The shadow copy discovery is not expected to trigger a deletion alert. DET-007 may
document a separate branch for shadow copy deletion, but that branch is **not validated**
by this scenario.

## 7. Evidence checklist

- [ ] Canary directory before the test (empty or absent).
- [ ] Command execution.
- [ ] Directory listing showing the `.locked` files.
- [ ] Sysmon Event ID 11 sample.
- [ ] Splunk count and alert.
- [ ] `vssadmin list shadows` output.
- [ ] Triage note and severity rationale.
- [ ] KPI timing record.
- [ ] Cleanup confirmation.

## 8. Cleanup

```powershell
Remove-Item C:\SOCLab\canary -Recurse -Force -ErrorAction SilentlyContinue
```

Confirm removal. Restore the snapshot if required.

## 9. Result

> **Status:** Pending. Complete only after execution.

| Field | Value |
|---|---|
| Execution date and time (UTC) | `<record>` |
| Analyst | `<record>` |
| Files created | `<record>` |
| Extension used | `<record>` |
| Detection fired | `<yes/no>` |
| Alert time (UTC) | `<record>` |
| Count and window observed | `<record>` |
| Triage outcome and severity | `<record>` |
| Evidence IDs | `<record>` |
| Deviations | `<record>` |
| Result state | Not executed |

## 10. Analysis notes

- Did the rule count file creation events by process, host and time window?
- Would normal application behaviour (installers, logs, backups) trigger it?
- Was the alert actionable without additional context?
- Which ransomware behaviours remain untested (encryption, shadow copy deletion,
  backup destruction, service stopping)?
