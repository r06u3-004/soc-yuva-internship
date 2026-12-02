# TS-003 — Suspicious PowerShell Execution

> **Document status:** Scenario prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Metadata

| Field | Value |
|---|---|
| Test ID | TS-003 |
| Scenario | Encoded, hidden PowerShell execution with benign payload |
| ATT&CK | T1059.001 — PowerShell; T1027 — Obfuscated Files or Information |
| Detection | DET-003 |
| Risk | Low |
| Execution status | Not executed |
| Evidence prefix | `TASK-02-detection-test-003` |

## 2. Objective

Generate PowerShell telemetry containing an encoded command and a hidden window style,
then verify that the SIEM detects the behaviour and provides sufficient context for
triage.

## 3. Preconditions

- Sysmon Event ID 1 is collected with command lines.
- PowerShell Script Block Logging is enabled (Event ID 4104).
- Splunk receives Sysmon and PowerShell events.
- Snapshot `pre-ts-003` exists.
- Lab network is isolated.

## 4. Procedure

Generate a Base64-encoded benign command in PowerShell:

```powershell
$command = 'Write-Output "SOC-LAB-TS-003"'
$bytes = [System.Text.Encoding]::Unicode.GetBytes($command)
$encoded = [Convert]::ToBase64String($bytes)
$encoded
```

Run the encoded command with a hidden window:

```powershell
powershell.exe -NoProfile -NonInteractive -WindowStyle Hidden -EncodedCommand $encoded
```

Record `t_start` before execution and `t_end` after completion.

The payload only writes a marker string. It does not download, execute external code,
modify the system or contact the network.

Optional variant for script block content:

```powershell
powershell.exe -NoProfile -Command "Write-Output 'SOC-LAB-TS-003-SCRIPTBLOCK'"
```

## 5. Expected telemetry

| Source | Event | Key fields |
|---|---|---|
| Sysmon | 1 | `Image=powershell.exe`, `CommandLine` contains `-EncodedCommand` and `-WindowStyle Hidden` |
| PowerShell | 4104 | Script block text containing the benign marker |
| PowerShell | 4103 (optional) | Module logging if enabled |
| Splunk | Correlated events | Same host, close timestamps |

## 6. Detection under test

DET-003 — suspicious PowerShell execution. See
[`../../04-tool-mastery/detection-rules/powershell.md`](../../04-tool-mastery/detection-rules/powershell.md).

Expected behaviour: the alert fires on the combination of encoded command and hidden
window, or on a high-risk script block pattern. Document which branch fired.

## 7. Evidence checklist

- [ ] Encoded command generation and execution.
- [ ] Sysmon Event ID 1 showing the command line.
- [ ] PowerShell Event ID 4104 showing the script block.
- [ ] Splunk search and alert.
- [ ] Triage note explaining why the activity is suspicious in context.
- [ ] KPI timing record.
- [ ] Cleanup confirmation.

## 8. Cleanup

No persistent change is expected. Close the PowerShell session and restore the snapshot
if any configuration changed.

## 9. Result

> **Status:** Pending. Complete only after execution.

| Field | Value |
|---|---|
| Execution date and time (UTC) | `<record>` |
| Analyst | `<record>` |
| Encoded command used | `<record or reference>` |
| Detection fired | `<yes/no>` |
| Alert time (UTC) | `<record>` |
| Events observed | `<record>` |
| Triage outcome | `<record>` |
| Evidence IDs | `<record>` |
| Deviations | `<record>` |
| Result state | Not executed |

## 10. Analysis notes

- Did the alert rely on Sysmon, PowerShell 4104 or both?
- Was the script block content visible and decoded?
- Would the same rule fire on legitimate administrative scripts?
- What context (parent process, user, destination) would reduce false positives?
