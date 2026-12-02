# TS-001 — Multiple Failed Logon Attempts

> **Document status:** Scenario prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Metadata

| Field | Value |
|---|---|
| Test ID | TS-001 |
| Scenario | Multiple failed logon attempts against a single lab account |
| ATT&CK | T1110 — Brute Force |
| Detection | DET-001 |
| Risk | Low |
| Execution status | Not executed |
| Evidence prefix | `TASK-02-detection-test-001` |

## 2. Objective

Generate a controlled series of failed authentication attempts against a dedicated
local lab account and verify that the SIEM detects the threshold and produces an
actionable alert.

## 3. Preconditions

- Windows lab endpoint is running and forwarding Security events.
- Splunk receives Event ID 4625.
- Local account `soclab-target` exists and is not used by any service.
- Account lockout policy is documented. If lockout would interfere with the test,
  temporarily raise the threshold in the lab and record the change.
- Snapshot `pre-ts-001` exists.
- Lab network is isolated.

## 4. Procedure

Run from an elevated Command Prompt on the Windows endpoint. Replace `<hostname>` with
the actual computer name.

```cmd
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-target WRONG_PASSWORD_PLACEHOLDER 2>&1
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-target WRONG_PASSWORD_PLACEHOLDER 2>&1
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-target WRONG_PASSWORD_PLACEHOLDER 2>&1
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-target WRONG_PASSWORD_PLACEHOLDER 2>&1
net use \\127.0.0.1\IPC$ /user:<hostname>\soclab-target WRONG_PASSWORD_PLACEHOLDER 2>&1
```

Record `t_start` immediately before the first command. Record `t_end` after the last
command.

Notes:

- The attempts are local SMB authentication attempts (logon type 3). They are benign
  and target only the lab host.
- Five attempts are a lab threshold. DET-001 should use a documented threshold and
  time window; do not assume five is appropriate for production.
- If the account locks, unlock it with `net user soclab-target /active:yes` and record
  the lockout as an observation.

## 5. Expected telemetry

| Source | Event | Key fields |
|---|---|---|
| Windows Security | 4625 | `TargetUserName=soclab-target`, `IpAddress=127.0.0.1`, `LogonType=3`, `Status` |
| Windows Security | 4634 or 4647 (optional) | Session end |
| Splunk | Indexed 4625 events | `_time`, `host`, `EventCode` |

## 6. Detection under test

DET-001 — multiple failed logons for one account. See
[`../../04-tool-mastery/detection-rules/failed-logons.md`](../../04-tool-mastery/detection-rules/failed-logons.md).

Expected behaviour: the alert fires after the configured count within the configured
window. Record the actual count and window.

## 7. Evidence checklist

- [ ] Snapshot confirmation.
- [ ] Command window showing the attempts and timestamps.
- [ ] Splunk search showing the 4625 events.
- [ ] Alert screenshot with alert time.
- [ ] Investigation note with triage decision.
- [ ] KPI timing record.
- [ ] Cleanup confirmation.

Suggested file names:

```text
TASK-02-detection-test-001-commands.png
TASK-02-detection-test-001-events.png
TASK-02-detection-test-001-alert.png
```

## 8. Cleanup

```cmd
net use * /delete /y
```

If the account was locked, re-enable it. Restore the `pre-ts-001` snapshot if the
system state changed.

## 9. Result

> **Status:** Pending. Complete only after execution.

| Field | Value |
|---|---|
| Execution date and time (UTC) | `<record>` |
| Analyst | `<record>` |
| Number of attempts | `<record>` |
| Detection fired | `<yes/no>` |
| Alert time (UTC) | `<record>` |
| Count and window observed | `<record>` |
| Triage outcome | `<record>` |
| Evidence IDs | `<record>` |
| Deviations | `<record>` |
| Observations | `<record>` |
| Result state | Not executed |

## 10. Analysis notes

Record:

- Whether the alert threshold matched the scenario.
- Whether any benign activity triggered the same rule.
- Whether the alert contained enough context to triage.
- Any missing field or parsing issue.
- Recommended tuning or investigation improvement.
