# KPI Measurement Methodology

> **Document status:** Methodology prepared — not applied.
> **Owner:** r06u3-004
> **Related task:** Task 02, Task 04, Task 06
> **Last updated:** 2026-12-02

## 1. Objective

Define a repeatable procedure for capturing timestamps, calculating KPI values and
recording results with evidence.

## 2. Measurement scope

### 2.1 Included

- Task 02 scenarios TS-001 to TS-007.
- Task 04 detection validation where timing is meaningful.
- Task 06 Capstone scenario.

### 2.2 Excluded

- Task 01 theoretical assessment.
- Task 03 documentary case study, unless a source provides its own incident timings
  (those are case-study metrics, not lab KPI).
- Task 05 report writing time, unless explicitly defined as a separate process metric.

### 2.3 Technique scope for Detection Coverage

The scope is frozen as the primary technique mapped to each detection:

| Detection | Technique | Technique ID |
|---|---|---|
| DET-001 | Brute Force | T1110 |
| DET-002 | Brute Force: Password Spraying | T1110.003 |
| DET-003 | Command and Scripting Interpreter: PowerShell | T1059.001 |
| DET-004 | Windows Management Instrumentation | T1047 |
| DET-005 | Create Account: Local Account | T1136.001 |
| DET-006 | Application Layer Protocol | T1071 |
| DET-007 | Data Encrypted for Impact | T1486 |

Count each technique once. If a future detection maps to an additional technique, update
the scope **before** calculating coverage and record the change. Do not expand the scope
after seeing the results.

## 3. Preparation

- [ ] Lab is isolated.
- [ ] Clock synchronization is verified on all hosts.
- [ ] Splunk, Sysmon and Suricata are healthy.
- [ ] Detections are deployed.
- [ ] Test accounts and assets are ready.
- [ ] Evidence folder is ready.
- [ ] Measurement sheet is open.
- [ ] Snapshot is taken.

## 4. Timestamp capture

| Milestone | How to capture | Recorded by |
|---|---|---|
| `t_start` | Analyst logs UTC time immediately before the first action | Analyst |
| `t_first_event` | Earliest matching raw event `_time` in Splunk | Analyst |
| `t_alert` | Alert creation time in Splunk | Analyst |
| `t_ack` | Time the analyst opens or claims the alert | Analyst |
| `t_contain` | Time containment starts | Analyst |
| `t_resolve` | Time the case is closed | Analyst |

Use a consistent clock. If the SIEM displays local time, convert to UTC and record the
conversion.

## 5. Execution procedure

1. Record `t_start`.
2. Execute the scenario exactly as documented.
3. Record `t_end`.
4. Search the SIEM for the scenario events.
5. Record `t_first_event` from the earliest relevant raw event.
6. Record `t_alert` from the alert metadata.
7. Acknowledge the alert and record `t_ack`.
8. Investigate and record findings.
9. Record `t_contain` if containment is simulated.
10. Close the case and record `t_resolve`.
11. Capture evidence.
12. Clean up and restore the snapshot.
13. Complete the measurement sheet and register.

## 6. Classification

Before calculating rates, classify every alert:

| Classification | Definition |
|---|---|
| True positive — scenario | Expected detection for the authorized scenario |
| True positive — other | Valid detection not part of the scenario |
| False positive | Alert does not correspond to the behaviour the rule intends to detect |
| Benign true positive | Alert correctly identifies activity that is authorized and expected |
| Unknown | Insufficient information |

Document the rule intent. A benign true positive is not automatically a false positive.

## 7. Calculation

Use [`formulas.md`](formulas.md). Record:

- The formula.
- The timestamps used.
- The sample size.
- Any excluded observation and the reason.
- The result before and after rounding.

## 8. Storage

| Record | Location |
|---|---|
| Raw timing sheet | `kpi/templates/scenario-measurement-sheet.md` copied per test |
| Per-test result | `kpi/results/` |
| Summary | `kpi/results/kpi-summary.md` |
| Evidence | `evidence/task-0X/` |
| Investigation | Task 02 or Task 06 investigations |

## 9. Review

A reviewer checks:

- Timestamps are plausible and in UTC.
- `t_first_event` matches raw evidence.
- `t_alert` matches the alert record.
- The sample size is correct.
- Exclusions are justified.
- The formula is applied correctly.
- Limitations are stated.
- The result is traceable to evidence.

## 10. Sources of error

| Source | Effect | Mitigation |
|---|---|---|
| Clock drift | Wrong durations | NTP and verification |
| Ingestion delay | Late `t_first_event` or alert | Record `_indextime` separately |
| Search window too narrow | Missed first event | Search from `t_start` minus a margin |
| Alert throttling | No alert for a repeated event | Document throttle settings |
| Manual timestamping | Human delay | Record immediately; use logs where possible |
| Small sample | Unstable averages | Report individual values and median |
| Known scenario | Artificially fast triage | State the limitation |
| Missing evidence | Unverifiable result | Mark as incomplete |

## 11. Reporting

Every reported KPI must include:

- Definition and formula.
- Value and unit.
- Sample size.
- Observation period.
- Scope.
- Missing or excluded data.
- Limitations.
- Evidence references.

## 12. Current state

No measurement has been performed. This methodology is ready to be applied during
Task 02 and Task 06.
