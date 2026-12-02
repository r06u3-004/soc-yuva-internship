# Result Record Template — Task 02

> **Document status:** Template — copy for each executed scenario.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Identification

| Field | Value |
|---|---|
| Test ID | `<TS-00X>` |
| Scenario | `<scenario name>` |
| Result file | `<TS-00X-result.md>` |
| Analyst | `<name>` |
| Reviewer | `<name>` |
| Execution date (UTC) | `<YYYY-MM-DDThh:mm:ssZ>` |
| Lab snapshot | `<snapshot name>` |

## 2. Environment

| Component | Version or configuration |
|---|---|
| Windows endpoint | `<record>` |
| Splunk | `<record>` |
| Sysmon and configuration | `<record>` |
| Suricata and rule set | `<record>` |
| Relevant audit policy | `<record>` |
| Known deviations | `<record>` |

## 3. Execution summary

| Field | Value |
|---|---|
| Objective | `<what the test intended to demonstrate>` |
| Procedure followed | `<yes/no; deviations>` |
| Start time (UTC) | `<record>` |
| End time (UTC) | `<record>` |
| Benign action performed | `<record>` |
| Expected detection | `<DET-00X>` |

## 4. Observations

### 4.1 Telemetry observed

| Source | Event or field | Observation | Evidence ID |
|---|---|---|---|
| `<source>` | `<event>` | `<fact>` | `<EV-...>` |

### 4.2 Detection outcome

| Field | Value |
|---|---|
| Detection fired | `<yes/no>` |
| Alert name and ID | `<record>` |
| Alert time (UTC) | `<record>` |
| Rule count and window | `<record>` |
| Alert fields present | `<record>` |
| Missing fields | `<record>` |

### 4.3 Investigation summary

| Field | Value |
|---|---|
| Triage decision | `<false positive / benign true positive / suspicious / incident>` |
| Scope | `<hosts, accounts, data>` |
| IOC identified | `<yes/no; reference>` |
| Severity | `<informational / low / medium / high / critical>` |
| Severity rationale | `<record>` |
| Containment action | `<none / simulated / other>` |
| Resolution | `<record>` |

## 5. Timing

| Milestone | UTC timestamp | Source |
|---|---|---|
| `t_start` | `<record>` | Test log |
| `t_first_event` | `<record>` | SIEM |
| `t_alert` | `<record>` | SIEM alert |
| `t_ack` | `<record>` | Analyst note |
| `t_contain` | `<record>` | Response log |
| `t_resolve` | `<record>` | Analyst note |

## 6. Evidence

| Evidence ID | File | Description | Hash (optional) |
|---|---|---|---|
| `<EV-...>` | `<file name>` | `<what it shows>` | `<sha256>` |

## 7. Analysis

### 7.1 What worked

`<record>`

### 7.2 What did not work

`<record>`

### 7.3 Root cause or explanation

`<record>`

### 7.4 Detection quality

`<true positive, false positive, false negative, tuning required>`

### 7.5 Recommended improvements

| Improvement | Owner | Priority | Status |
|---|---|---|---|
| `<record>` | `<record>` | `<high/medium/low>` | Open |

## 8. Cleanup

| Action | Performed | Evidence |
|---|---|---|
| Removed test artefacts | `<yes/no>` | `<record>` |
| Deleted test accounts | `<yes/no>` | `<record>` |
| Stopped listeners | `<yes/no>` | `<record>` |
| Restored snapshot | `<yes/no>` | `<record>` |

## 9. Conclusion

`<Concise factual conclusion. State whether the detection objective was met and what remains unverified.>`

## 10. Sign-off

| Role | Name | Date | Signature or reference |
|---|---|---|---|
| Analyst | `<name>` | `<date>` | `<record>` |
| Reviewer | `<name>` | `<date>` | `<record>` |
