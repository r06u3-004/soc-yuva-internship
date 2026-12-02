# KPI Baseline Template

> **Document status:** Template — copy for each baseline period.
> **Owner:** r06u3-004
> **Related task:** Task 02, Task 06
> **Last updated:** 2026-12-02

## 1. Identification

| Field | Value |
|---|---|
| Baseline ID | `BL-00X` |
| Environment | `<record>` |
| Period start (UTC) | `<record>` |
| Period end (UTC) | `<record>` |
| Duration | `<record>` |
| Captured by | `<record>` |
| Tool versions | `<record>` |

## 2. Environment state

| Component | Version or configuration |
|---|---|
| Windows endpoint | `<record>` |
| Splunk | `<record>` |
| Sysmon | `<record>` |
| Suricata | `<record>` |
| Audit policy | `<record>` |
| Detection rules | `<record>` |

## 3. Activity summary

| Metric | Value | Calculation | Source |
|---|---|---|---|
| Total events | `<record>` | `<record>` | Splunk |
| Events per hour | `<record>` | total / hours | Splunk |
| Failed logons | `<record>` | count 4625 | Security |
| Successful logons | `<record>` | count 4624 | Security |
| PowerShell executions | `<record>` | count Sysmon 1 | Sysmon |
| Suricata alerts | `<record>` | count event_type=alert | Suricata |
| SIEM alerts | `<record>` | count | Splunk |

## 4. Top entities

### 4.1 Top hosts

| Host | Event count | Notes |
|---|---|---|
| `<record>` | `<record>` | `<record>` |

### 4.2 Top accounts

| Account | Logon count | Notes |
|---|---|---|
| `<record>` | `<record>` | `<record>` |

### 4.3 Top destinations

| Destination | Port | Count | Notes |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` |

## 5. Known activity

| Activity | Time (UTC) | Source | Benign reason |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` |

## 6. Outliers

| Outlier | Observation | Explanation | Action |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` |

## 7. Queries used

```spl
<record the baseline queries and time ranges>
```

## 8. Limitations

- `<record>`

## 9. Review

| Role | Name | Date |
|---|---|---|
| Analyst | `<name>` | `<date>` |
| Reviewer | `<name>` | `<date>` |
