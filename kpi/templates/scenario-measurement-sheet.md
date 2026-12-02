# Scenario Measurement Sheet

> **Document status:** Template — copy for each executed scenario.
> **Owner:** r06u3-004
> **Related task:** Task 02, Task 04, Task 06
> **Last updated:** 2026-12-02

## 1. Identification

| Field | Value |
|---|---|
| Test ID | `<TS-00X>` |
| Scenario | `<record>` |
| Detection | `<DET-00X>` |
| Analyst | `<name>` |
| Date (UTC) | `<YYYY-MM-DD>` |
| Environment | `<record>` |
| Snapshot | `<record>` |

## 2. Timestamps

| Milestone | UTC timestamp | Source | Evidence |
|---|---|---|---|
| `t_start` | `<record>` | Test log | `<record>` |
| `t_first_event` | `<record>` | SIEM raw event | `<EV-...>` |
| `t_alert` | `<record>` | SIEM alert | `<EV-...>` |
| `t_ack` | `<record>` | Analyst note | `<EV-...>` |
| `t_contain` | `<record>` | Response log | `<EV-...>` |
| `t_resolve` | `<record>` | Case record | `<EV-...>` |

## 3. Durations

| Interval | Calculation | Minutes |
|---|---|---|
| Detection | `t_alert - t_first_event` | `<record>` |
| Acknowledgement | `t_ack - t_alert` | `<record>` |
| Containment | `t_contain - t_alert` | `<record>` |
| Resolution | `t_resolve - t_alert` | `<record>` |
| Scenario duration | `t_resolve - t_start` | `<record>` |

## 4. Detection result

| Field | Value |
|---|---|
| Expected alert | `<record>` |
| Alert fired | `<yes/no>` |
| Alert name and ID | `<record>` |
| Raw events present | `<yes/no>` |
| Classification | `<true positive / false positive / benign true positive / unknown>` |
| Valid for Detection Rate | `<yes/no>` |
| Reason if invalid | `<record>` |

## 5. False-positive control

| Field | Value |
|---|---|
| Control activity | `<record>` |
| Executed | `<yes/no>` |
| Alert fired | `<yes/no>` |
| Classification | `<record>` |
| Accepted | `<yes/no>` |
| Notes | `<record>` |

## 6. KPI values

| Metric | Formula | Value | Unit | Included |
|---|---|---|---|---|
| MTTD | `t_alert - t_first_event` | `<record>` | minutes | `<yes/no>` |
| MTTA | `t_ack - t_alert` | `<record>` | minutes | `<yes/no>` |
| MTTR | `t_resolve - t_alert` | `<record>` | minutes | `<yes/no>` |

## 7. Exclusions and missing data

| Item | Reason | Impact |
|---|---|---|
| `<record>` | `<record>` | `<record>` |

## 8. Evidence

| Evidence ID | File | Description |
|---|---|---|
| `<EV-...>` | `<file>` | `<record>` |

## 9. Review

| Role | Name | Date | Result |
|---|---|---|---|
| Analyst | `<name>` | `<date>` | `<record>` |
| Reviewer | `<name>` | `<date>` | `<record>` |

## 10. Notes

`<Record anomalies, deviations, tool issues and interpretation.>`
