# KPI Definitions

> **Document status:** Definitions prepared — no values measured.
> **Owner:** r06u3-004
> **Related task:** Task 02, Task 04, Task 06
> **Last updated:** 2026-12-02

## 1. Notation

| Symbol | Meaning |
|---|---|
| `t_start` | Start of the authorized test scenario, recorded by the analyst |
| `t_first_event` | Timestamp of the earliest event attributable to the scenario in collected telemetry |
| `t_alert` | Timestamp when the SIEM creates the alert |
| `t_ack` | Timestamp when an analyst acknowledges the alert |
| `t_contain` | Timestamp when containment starts |
| `t_resolve` | Timestamp when the incident or test case is closed |
| `N` | Number of observations in the sample |

All timestamps are in UTC. Durations are calculated in minutes unless stated otherwise.

## 2. Mean Time to Detect (MTTD)

**Definition.** Average time between the first observable evidence of the scenario and
the creation of an alert.

**Formula.**

```text
MTTD = (1/N) * sum(t_alert_i - t_first_event_i)
```

**Required data.** `t_first_event` and `t_alert` for each detected scenario. The test log
must record `t_start` to bound the search.

**Unit.** Minutes.

**Interpretation.** Lower values indicate faster detection. A low MTTD can still be
misleading if the alert is a false positive or if the scenario was not detected at all.
Report the number of detected scenarios and the number of executed scenarios alongside
MTTD.

**Limitations.**

- `t_first_event` depends on the telemetry available and the search window.
- The actual attacker start may be earlier than the first collected event.
- A missing detection has no `t_alert` and must not be silently excluded.
- Lab scenarios are benign and known to the analyst, which may reduce triage time.
- A single scenario is not a stable average.

**Alternative.** If `t_first_event` cannot be established, use `t_start` and label the
result "scenario-based MTTD". Do not mix the two conventions in one average.

## 3. Mean Time to Acknowledge (MTTA)

**Definition.** Average time between alert creation and analyst acknowledgement.

**Formula.**

```text
MTTA = (1/N) * sum(t_ack_i - t_alert_i)
```

**Required data.** `t_alert` and `t_ack`.

**Unit.** Minutes.

**Interpretation.** Measures triage responsiveness. A low MTTA does not prove good
triage; the analyst may acknowledge and misclassify.

**Limitations.**

- Acknowledgement definitions vary: opening the alert, claiming it, or first action.
- Automated acknowledgement can artificially reduce MTTA.
- Off-hours and workload affect the value.
- Small samples are unstable.

## 4. Mean Time to Respond / Resolve (MTTR)

**Definition.** Average time between alert creation and case resolution. Resolution means
the investigation is closed and containment or recovery actions are documented, not
necessarily that the business service is fully restored.

**Formula.**

```text
MTTR = (1/N) * sum(t_resolve_i - t_alert_i)
```

**Required data.** `t_alert`, `t_resolve`, and a definition of resolution.

**Unit.** Minutes.

**Interpretation.** Measures end-to-end handling time. It combines detection,
acknowledgement, investigation, containment and recovery, so improvements in one area can
be hidden by delays in another.

**Limitations.**

- Resolution criteria vary by case.
- A fast MTTR can indicate premature closure.
- Business recovery may occur after case closure.
- The metric does not measure whether the incident was correctly handled.
- Small samples are unstable.

**Optional variant.** Mean Time to Contain (MTTC):

```text
MTTC = (1/N) * sum(t_contain_i - t_alert_i)
```

Report MTTC separately; do not substitute it for MTTR without stating so.

## 5. Detection Rate

**Definition.** Proportion of executed scenarios for which the expected detection fired
and was validated.

**Formula.**

```text
Detection Rate = (detected scenarios / executed scenarios) * 100
```

**Required data.** Scenario register with execution status and detection result.

**Unit.** Percent.

**Interpretation.** Measures detection coverage for the defined scenario set. A rate of
100% on seven known scenarios does not mean broad threat coverage.

**Limitations.**

- Depends entirely on the scenario set.
- A detection may fire for the wrong reason.
- Blocked or inconclusive scenarios must be reported separately.
- The denominator must exclude scenarios that were not executed.
- The rate does not measure false negatives outside the scenario set.

**Detected definition.** The expected alert fires, the raw events are present, the alert
is triaged as a true positive for the scenario, and evidence is recorded.

## 6. False Positive Rate

**Definition.** Proportion of alerts that are false positives among all alerts in the
observation period.

**Formula.**

```text
False Positive Rate = (false positive alerts / total alerts) * 100
```

**Required data.** Alert count and triage classification for every alert in the period.

**Unit.** Percent.

**Interpretation.** Measures alert fidelity. A low rate can be achieved by suppressing
alerts, which may increase false negatives. Report alert volume and the observation
period alongside the rate.

**Limitations.**

- Requires consistent triage classification.
- A benign true positive is not a false positive if the rule is designed to detect that
  activity; document the rule intent.
- Low-volume periods produce unstable rates.
- Suppressed alerts are invisible and can bias the result.
- The rate does not capture missed detections.

## 7. Incident Escalation Rate

**Definition.** Proportion of detected incidents that were escalated from alert triage to
the incident handling process.

**Formula.**

```text
Incident Escalation Rate = (escalated incidents / detected incidents) * 100
```

**Required data.** Detected incident count and escalation records with criteria.

**Unit.** Percent.

**Interpretation.** Indicates how often detected activity required incident-level
response. A high rate may indicate severe threats or over-escalation. A low rate may
indicate under-escalation or ineffective detection.

**Limitations.**

- Escalation criteria vary by organization.
- The metric does not measure whether escalation was correct.
- Lab exercises may simulate escalation, which differs from real response.
- Small samples are unstable.

## 8. Detection Coverage

**Definition.** Proportion of techniques in the defined scope that have at least one
validated detection.

**Formula.**

```text
Detection Coverage = (techniques with at least one validated detection
                      / techniques in scope) * 100
```

**Required data.** A defined technique scope, the ATT&CK mapping of each detection, and
validation records.

**Unit.** Percent.

**Interpretation.** Measures validated coverage against a declared scope. It does not
measure detection quality, latency or business relevance.

**Limitations.**

- The result depends on how scope is defined.
- A technique may have multiple sub-techniques; count consistently.
- A rule may map to several techniques; define whether to count each.
- A validated rule may still fail under different conditions.
- Coverage is not the same as protection.

**Lab scope.** The initial scope is the set of techniques mapped in DET-001 to DET-007.
The exact list must be frozen before measurement and recorded in
[`measurement-methodology.md`](measurement-methodology.md).

## 9. Supplementary metrics

These are optional and should not replace the seven primary metrics:

| Metric | Definition |
|---|---|
| Alert volume | Number of alerts per period |
| Mean time to contain | `t_contain - t_alert` |
| Detection precision | True positives / (true positives + false positives) |
| Scenario pass rate | Scenarios meeting all validation criteria / executed scenarios |
| Evidence completeness | Required evidence items present / required items |

## 10. Reporting rules

- Report the formula used.
- Report the sample size.
- Report missing or excluded observations.
- Report the observation period.
- Report limitations.
- Do not report a value with false precision.
- Do not compare values across different scopes without stating the difference.
