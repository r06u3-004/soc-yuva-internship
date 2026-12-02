# Test Scenarios

> **Document status:** Scenarios prepared — none executed. All results are pending.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Purpose

Provide reproducible, benign test procedures that generate the telemetry required to
validate the detection catalogue and measure response performance.

## 2. Scenario catalogue

| ID | Scenario | ATT&CK | Risk | Detection | Status |
|---|---|---|---|---|---|
| [TS-001](TS-001-multiple-failed-logons.md) | Multiple failed logon attempts | T1110 | Low | DET-001 | Not executed |
| [TS-002](TS-002-brute-force-spraying.md) | Brute-force / password spraying | T1110.003 | Low | DET-002 | Not executed |
| [TS-003](TS-003-suspicious-powershell.md) | Suspicious PowerShell execution | T1059.001, T1027 | Low | DET-003 | Not executed |
| [TS-004](TS-004-suspicious-process-creation.md) | Suspicious process creation | T1047 | Low | DET-004 | Not executed |
| [TS-005](TS-005-privilege-escalation.md) | Privilege escalation indicators | T1136.001, T1098 | Medium | DET-005 | Not executed |
| [TS-006](TS-006-suspicious-outbound.md) | Suspicious outbound connection | T1071, T1095 | Low | DET-006 | Not executed |
| [TS-007](TS-007-ransomware-like-activity.md) | Ransomware-like file activity | T1486, T1490 | Medium | DET-007 | Not executed |

Risk reflects the potential for unintended impact if the procedure is followed outside
the isolated lab, not the likelihood of detection.

## 3. Execution rules

1. Confirm the lab is isolated and a snapshot exists.
2. Read the entire scenario before executing it.
3. Record the start time in UTC.
4. Execute only the documented benign actions.
5. Capture evidence as specified.
6. Record the alert time, acknowledgement time and resolution time.
7. Clean up and restore the snapshot.
8. Complete the result section and the test register.
9. Register evidence in `evidence/task-02/`.

## 4. Result states

| State | Meaning |
|---|---|
| Not executed | No execution record. |
| Executed — detected | The detection fired and was validated. |
| Executed — not detected | The scenario ran but the expected detection did not fire. |
| Executed — inconclusive | Telemetry or timing was insufficient to conclude. |
| Blocked | A control prevented the benign action; document the control. |

A "not detected" result is a valid finding and must not be hidden. It indicates a
detection or telemetry gap.

## 5. Timing capture

For each scenario record:

| Timestamp | Definition |
|---|---|
| `t_start` | Start of the benign action |
| `t_first_event` | First relevant event in the SIEM |
| `t_alert` | Alert creation time |
| `t_ack` | Analyst acknowledgement |
| `t_contain` | Start of containment or simulated containment |
| `t_resolve` | Resolution or scenario closure |

Use the same definitions as [`../../kpi/metrics-definition.md`](../../kpi/metrics-definition.md).

## 6. Safety

- Do not execute these procedures on production or third-party systems.
- Do not use real credentials.
- Do not use real malware.
- Do not encrypt real data.
- Do not delete shadow copies or backups.
- Stop if the lab network is not isolated.
- Restore the snapshot after each test.

## 7. Test register

The blank register is in [`../results/test-register.md`](../results/test-register.md).
Update it only after execution.

## 8. Detection references

Detection logic is documented in
[`../../04-tool-mastery/detection-rules/`](../../04-tool-mastery/detection-rules/README.md).
Deployment and validation status are tracked in
[`../detections/`](../detections/README.md).
