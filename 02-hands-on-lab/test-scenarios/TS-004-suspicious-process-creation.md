# TS-004 — Suspicious Process Creation

> **Document status:** Scenario prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Metadata

| Field | Value |
|---|---|
| Test ID | TS-004 |
| Scenario | WMI-spawned process creation with a benign command |
| ATT&CK | T1047 — Windows Management Instrumentation |
| Detection | DET-004 |
| Risk | Low |
| Execution status | Not executed |
| Evidence prefix | `TASK-02-detection-test-004` |

## 2. Objective

Create a process through WMI and verify that the SIEM detects the unusual parent-child
relationship between `WmiPrvSE.exe` and a command interpreter.

## 3. Preconditions

- Sysmon Event ID 1 is collected with parent image and command line.
- The Windows lab VM has WMI/CIM available.
- A writable lab directory exists, for example `C:\SOCLab\`.
- Splunk receives Sysmon events.
- Snapshot `pre-ts-004` exists.

Create the lab directory:

```powershell
New-Item -ItemType Directory -Path C:\SOCLab -Force | Out-Null
```

## 4. Procedure

Run in an elevated PowerShell session:

```powershell
$result = Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{
    CommandLine = 'cmd.exe /c whoami > C:\SOCLab\ts004-whoami.txt'
}
$result | Format-List *
```

Alternative if `wmic.exe` is present:

```cmd
wmic process call create "cmd.exe /c whoami > C:\SOCLab\ts004-whoami.txt"
```

Record `t_start` before execution and `t_end` after the command completes.

The spawned process only writes the current user name to a lab file. It does not
download, persist, escalate privileges or contact the network.

## 5. Expected telemetry

| Source | Event | Key fields |
|---|---|---|
| Sysmon | 1 | `ParentImage` ends with `WmiPrvSE.exe`; `Image` ends with `cmd.exe` |
| Sysmon | 1 | Command line contains `whoami` and the lab path |
| Security | 4688 (if enabled) | Process creation with command line |
| File system | N/A | `C:\SOCLab\ts004-whoami.txt` created |

## 6. Detection under test

DET-004 — suspicious process creation. See
[`../../04-tool-mastery/detection-rules/process-creation.md`](../../04-tool-mastery/detection-rules/process-creation.md).

Expected behaviour: the alert fires on the WMI parent-child relationship. Other branches
of DET-004 (Office spawning a shell, `certutil` download) are not validated by this
scenario and must be tested separately if claimed as covered.

## 7. Evidence checklist

- [ ] Command execution and result.
- [ ] Created file content.
- [ ] Sysmon Event ID 1 showing parent and child.
- [ ] Splunk search and alert.
- [ ] Triage note.
- [ ] KPI timing record.
- [ ] Cleanup confirmation.

## 8. Cleanup

```powershell
Remove-Item C:\SOCLab\ts004-whoami.txt -Force -ErrorAction SilentlyContinue
```

Restore the snapshot if required.

## 9. Result

> **Status:** Pending. Complete only after execution.

| Field | Value |
|---|---|
| Execution date and time (UTC) | `<record>` |
| Analyst | `<record>` |
| Method used | `<CIM / WMIC>` |
| Detection fired | `<yes/no>` |
| Alert time (UTC) | `<record>` |
| Parent process observed | `<record>` |
| Child process observed | `<record>` |
| Triage outcome | `<record>` |
| Evidence IDs | `<record>` |
| Deviations | `<record>` |
| Result state | Not executed |

## 10. Analysis notes

- Was the parent process actually `WmiPrvSE.exe`, or did the operating system report a
  different parent?
- Did the rule depend on a field that is not consistently populated?
- How would an analyst distinguish administrative WMI use from malicious use?
- Which other process-lineage branches remain untested?
