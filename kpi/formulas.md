# KPI Formulas and Calculation Rules

> **Document status:** Formulas prepared — no values calculated.
> **Owner:** r06u3-004
> **Related task:** Task 02, Task 04, Task 06
> **Last updated:** 2026-12-02

## 1. General rules

- Use UTC timestamps.
- Calculate durations in minutes.
- Keep at least two decimal places during calculation; round only for presentation.
- State the rounding convention.
- Use the same convention for every observation in a comparison.
- Do not mix scenario-based and telemetry-based MTTD in one average.
- Do not include unexecuted scenarios in a denominator.
- Report the sample size and missing observations.

## 2. Duration

```text
duration_minutes = (end_timestamp - start_timestamp) / 60
```

If timestamps are stored as epoch seconds:

```text
duration_minutes = (end_epoch - start_epoch) / 60
```

## 3. MTTD

```text
MTTD = sum(t_alert_i - t_first_event_i) / N_detected
```

Where `N_detected` is the number of scenarios with a valid alert and a valid
`t_first_event`.

Reporting:

```text
MTTD = <value> minutes (N = <count>, <detected>/<executed> scenarios detected)
```

## 4. MTTA

```text
MTTA = sum(t_ack_i - t_alert_i) / N_acknowledged
```

Where `N_acknowledged` is the number of alerts with a valid acknowledgement timestamp.

## 5. MTTR

```text
MTTR = sum(t_resolve_i - t_alert_i) / N_resolved
```

Where `N_resolved` is the number of cases with a documented resolution.

Optional containment variant:

```text
MTTC = sum(t_contain_i - t_alert_i) / N_contained
```

## 6. Detection Rate

```text
Detection Rate = (N_detected / N_executed) * 100
```

`N_executed` excludes scenarios marked "not executed" or "blocked". Report blocked
scenarios separately.

Detected means:

- The expected alert fired.
- The raw events exist.
- The alert was triaged as a true positive for the scenario.
- Evidence is recorded.

## 7. False Positive Rate

```text
False Positive Rate = (N_false_positive_alerts / N_total_alerts) * 100
```

Classification rules:

| Classification | Counts as false positive? |
|---|---|
| Alert fired on the authorized test scenario | No |
| Alert fired on benign control activity, contrary to rule intent | Yes |
| Alert fired on expected administrative activity covered by a documented exception | No, if the exception is part of the rule design |
| Duplicate alert from the same event | No, but deduplicate before counting |
| Alert with unknown disposition | Exclude and report separately |

Document the rule intent before classifying.

## 8. Incident Escalation Rate

```text
Incident Escalation Rate = (N_escalated / N_detected_incidents) * 100
```

`N_detected_incidents` is the number of validated incidents, not the number of alerts.
If a scenario is a benign true positive and is not treated as an incident, state whether
it counts as an escalation. Use a consistent definition.

## 9. Detection Coverage

```text
Detection Coverage = (N_techniques_validated / N_techniques_in_scope) * 100
```

Rules:

- Freeze the technique list before measurement.
- Count a technique as covered only if at least one detection is validated.
- If a detection maps to multiple techniques, count each technique once.
- If a technique has sub-techniques, decide whether to count at the parent or sub-technique
  level and state it.
- Do not count documented but untested rules.

## 10. Aggregation

| Measure | Use |
|---|---|
| Mean | Average performance across observations |
| Median | Resistant to outliers; report alongside mean when the sample is small |
| Minimum / maximum | Show the range |
| Count | Show the sample size |

For small samples (for example seven scenarios), report the mean and the individual
values. Do not present the mean as a stable estimate.

## 11. Missing data

| Situation | Rule |
|---|---|
| Scenario not executed | Exclude from denominator; report separately |
| Scenario executed but no alert | Include in Detection Rate denominator; exclude from MTTD |
| Alert time missing | Cannot calculate MTTD/MTTA/MTTR; report as missing |
| Acknowledgement missing | Exclude from MTTA; report |
| Resolution missing | Exclude from MTTR; report |
| Evidence missing | Mark result as unverified |

Do not impute missing timestamps without a documented method.

## 12. Worked symbolic example

Assume three detected scenarios with the following durations:

| Scenario | MTTD (min) | MTTA (min) | MTTR (min) |
|---|---|---|---|
| TS-001 | `a` | `d` | `g` |
| TS-002 | `b` | `e` | `h` |
| TS-003 | `c` | `f` | `i` |

```text
MTTD = (a + b + c) / 3
MTTA = (d + e + f) / 3
MTTR = (g + h + i) / 3
```

This is a template, not a result.

## 13. Presentation

Report values in a table:

| Metric | Value | Unit | N | Scope | Limitations |
|---|---|---|---|---|---|
| MTTD | `<value>` | minutes | `<n>` | `<scenarios>` | `<record>` |

Always include the unit and sample size.

## 14. Validation

Before publishing a KPI value:

- [ ] Raw timestamps are recorded.
- [ ] The formula and convention are stated.
- [ ] The sample size is stated.
- [ ] Missing observations are reported.
- [ ] The calculation is reproducible.
- [ ] Evidence IDs are linked.
- [ ] Limitations are stated.
- [ ] A reviewer has checked the calculation.
