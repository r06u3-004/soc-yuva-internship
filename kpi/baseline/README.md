# KPI Baseline

> **Document status:** Baseline framework prepared — no baseline captured.
> **Owner:** r06u3-004
> **Related task:** Task 02, Task 06
> **Last updated:** 2026-12-02

## 1. Purpose

Record normal lab activity before executing scenarios. The baseline supports threshold
tuning and helps distinguish scenario activity from background noise.

## 2. Baseline periods

| Baseline ID | Period (UTC) | Duration | Environment | Purpose |
|---|---|---|---|---|
| BL-001 | `<record>` | `<record>` | `<record>` | Pre-scenario baseline |
| BL-002 | `<record>` | `<record>` | `<record>` | Post-change baseline |

No baseline has been captured.

## 3. Metrics

| Metric | Definition | Unit |
|---|---|---|
| Events per hour | Total events divided by hours | Events/hour |
| Events per host | Events by host | Count |
| Failed logons per hour | 4625 count divided by hours | Events/hour |
| Successful logons per hour | 4624 count divided by hours | Events/hour |
| PowerShell executions per hour | Sysmon 1 for powershell.exe | Events/hour |
| Network destinations | Distinct destinations per host | Count |
| Suricata alerts per hour | Alert events divided by hours | Alerts/hour |
| Alert volume | SIEM alerts per period | Alerts |

## 4. Baseline record

| Metric | Value | Period | Source | Notes |
|---|---|---|---|---|
| Events per hour | `<record>` | `<record>` | Splunk | `<record>` |
| Failed logons per hour | `<record>` | `<record>` | Security 4625 | `<record>` |
| Successful logons per hour | `<record>` | `<record>` | Security 4624 | `<record>` |
| PowerShell executions per hour | `<record>` | `<record>` | Sysmon 1 | `<record>` |
| Suricata alerts per hour | `<record>` | `<record>` | EVE JSON | `<record>` |
| Alert volume | `<record>` | `<record>` | Splunk | `<record>` |

## 5. Known benign activity

| Activity | Expected frequency | Source | Notes |
|---|---|---|---|
| Windows updates | `<record>` | `<record>` | `<record>` |
| Scheduled tasks | `<record>` | `<record>` | `<record>` |
| Backup jobs | `<record>` | `<record>` | `<record>` |
| Administrative scripts | `<record>` | `<record>` | `<record>` |
| Monitoring agents | `<record>` | `<record>` | `<record>` |

## 6. Baseline quality

- [ ] Period is long enough to represent normal activity.
- [ ] Time zone is UTC.
- [ ] All sources were healthy.
- [ ] Known changes are documented.
- [ ] Outliers are explained.
- [ ] Baseline is stored with the environment version.

## 7. Limitations

- A short baseline may not capture weekly or monthly patterns.
- Lab activity is not production activity.
- Changes to tools or configuration invalidate the baseline.
- Baseline values must not be reused across environments.

## 8. Template

Use [`baseline-template.md`](baseline-template.md).

## 9. Current state

No baseline value has been recorded.
