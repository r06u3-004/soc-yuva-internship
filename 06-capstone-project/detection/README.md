# Capstone Detection

> **Document status:** Plan prepared — no Capstone detection deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## 1. Purpose

Define how detection and correlation support the Capstone scenario. The Capstone should
demonstrate more than isolated alerts: it should show that events from multiple sources
can be correlated into an incident narrative.

## 2. Detection mapping

| Scenario stage | Detection | Data source | Expected evidence |
|---|---|---|---|
| Authentication burst | DET-001 / DET-002 | Security 4625 | Failed logon events and alert |
| Execution | DET-003 / DET-004 | Sysmon 1, PowerShell 4104 | Process and script events |
| Privilege change (optional) | DET-005 | Security 4720, 4732 | Account and group events |
| Outbound connection | DET-006 | Sysmon 3, Suricata | Connection and flow |
| File activity | DET-007 | Sysmon 11 | File creation events |

## 3. Correlation logic

The Capstone should correlate by host, user and time. Example, not validated:

```spl
(index=wineventlog sourcetype="WinEventLog:Security" (EventCode=4625 OR EventCode=4624))
OR (index=sysmon (EventCode=1 OR EventCode=3 OR EventCode=11))
OR (index=suricata event_type=alert) earliest=-2h
| eval stage=case(
    EventCode=4625, "auth_failure",
    EventCode=4624, "auth_success",
    EventCode=1, "process",
    EventCode=3, "network",
    EventCode=11, "file",
    event_type="alert", "network_alert",
    true(), "other")
| eval entity=coalesce(TargetUserName, User, src_ip, host)
| stats values(stage) as stages
        values(Image) as images
        values(DestinationIp) as destinations
        min(_time) as first_seen
        max(_time) as last_seen
        by host
| where mvcount(stages) >= 3
| sort - last_seen
```

This query is illustrative. Field names and grouping must be validated. A high count of
stages on one host is a lead, not proof of an incident.

## 4. Alert correlation

| Correlation | Sources | Purpose |
|---|---|---|
| Authentication then execution | Security 4624, Sysmon 1 | Identify post-authentication activity |
| Execution then network | Sysmon 1, Sysmon 3, Suricata | Identify command and control |
| Account creation then group change | Security 4720, 4732 | Identify privilege escalation |
| File burst then network | Sysmon 11, Sysmon 3 | Identify exfiltration or ransomware |

## 5. Detection quality

| Criterion | Requirement |
|---|---|
| True positive | Associated scenario produces the expected alert |
| Context | Alert contains host, user, process, destination or file |
| Correlation | At least two sources support the narrative |
| False positive | At least one benign control activity is checked |
| Documentation | Query, threshold and evidence are recorded |

## 6. Deployment status

| Detection | Documented | Deployed | Validated |
|---|---|---|---|
| DET-001 | Yes | No | No |
| DET-002 | Yes | No | No |
| DET-003 | Yes | No | No |
| DET-004 | Yes | No | No |
| DET-005 | Yes | No | No |
| DET-006 | Yes | No | No |
| DET-007 | Yes | No | No |

"Documented" means the logic exists in Task 04. It does not mean it works.

## 7. Validation plan

1. Confirm telemetry for each stage.
2. Deploy the relevant saved searches.
3. Execute the scenario phase.
4. Record whether each alert fires.
5. Correlate the events manually.
6. Compare the manual timeline with the correlation search.
7. Tune thresholds only with a documented reason.
8. Re-test after tuning.
9. Record evidence and KPI timings.

## 8. Limitations

- Lab data volume is small; thresholds may not generalize.
- The scenario is benign, so some behaviours are simulated rather than real.
- Correlation by host may miss multi-host activity.
- Field names depend on add-ons and configuration.
- The Capstone does not measure production detection efficacy.

## 9. Current state

No Capstone detection has been deployed or validated. The query is an example.
