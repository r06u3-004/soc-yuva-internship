# Capstone Architecture

> **Document status:** Planned architecture — not implemented.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## 1. Design overview

The Capstone reuses the isolated lab from Task 02 and extends it with a multi-stage
benign scenario, correlated detections, a formal investigation and a final report.

```mermaid
flowchart LR
    subgraph LAB["Isolated Capstone lab"]
        ATK["Benign scenario driver<br/>(Kali or PowerShell)"]
        WIN["Windows endpoint<br/>Security + Sysmon + PowerShell"]
        LIN["Linux server<br/>Splunk + Suricata"]
        SPL["Splunk Enterprise<br/>search, correlation, alerts"]
        EVID["Evidence store<br/>screenshots, exports, notes"]
    end

    ATK -->|"Benign actions"| WIN
    ATK -->|"Benign traffic"| LIN
    WIN -->|"Event logs + Sysmon"| SPL
    LIN -->|"Suricata EVE JSON"| SPL
    SPL --> EVID
```

## 2. Components

| Component | Role | Source task |
|---|---|---|
| Isolated network | Containment boundary | Task 02 |
| Windows endpoint | Authentication and endpoint telemetry | Task 02 |
| Linux server | SIEM and network sensor | Task 02 |
| Splunk Enterprise | Correlation, alerting, reporting | Task 02, Task 04 |
| Sysmon | Process, file and network telemetry | Task 04 |
| Windows Event Logs | Identity and policy events | Task 04 |
| Suricata | Network alerts and flow metadata | Task 04 |
| Detection catalogue | Alert logic | Task 04 |
| Reporting standard | Investigation and final report | Task 05 |

## 3. Data flow

```text
Benign scenario
   |
   +--> Windows endpoint --> Security / Sysmon / PowerShell --> Splunk
   |
   +--> Network traffic --> Suricata --> EVE JSON --> Splunk
                                                        |
                                                        v
                                              Correlation and alerts
                                                        |
                                                        v
                                              Investigation and report
```

## 4. Scenario design principles

- Multi-stage: at least two phases, for example initial access attempt and execution.
- Cross-source: authentication, endpoint and network telemetry.
- Observable: each stage produces at least one event.
- Benign: no real malware, encryption or credential theft.
- Reversible: snapshot and cleanup.
- Measurable: start, first event, alert, acknowledgement, containment and resolution.

## 5. Candidate scenario shape

The final scenario is not selected. A candidate shape, subject to approval, is:

```text
1. Benign failed authentication burst from the lab host
2. Successful authentication with a dedicated lab account
3. Suspicious process creation through a script host or WMI
4. Outbound connection to a lab-owned listener on a non-standard port
5. File creation in a canary directory
6. Detection, correlation, investigation and simulated containment
```

This is a design outline, not an executed scenario. Each step must be reviewed for safety
and approved before use.

## 6. Detection and correlation

| Stage | Detection | Data source |
|---|---|---|
| Authentication burst | DET-001 / DET-002 | Windows Security 4625 |
| Execution | DET-003 / DET-004 | Sysmon 1, PowerShell 4104 |
| Privilege change (optional) | DET-005 | Security 4720, 4732 |
| Outbound connection | DET-006 | Sysmon 3, Suricata |
| File activity | DET-007 | Sysmon 11 |

Correlation should link the stages by host, user and time, not by a single indicator.

## 7. Evidence and reporting

- Evidence naming follows the repository convention.
- Each evidence item is registered with an ID and description.
- The investigation follows the Task 05 template.
- KPI values are calculated from recorded timestamps.
- The final report follows the Task 05 structure.

## 8. Security and ethics

- Lab only; no production or third-party systems.
- No real malware or destructive payloads.
- No real credentials or personal data.
- Snapshots before each phase.
- Stop if isolation fails.
- Document all actions.

## 9. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Scope too broad | Medium | Delay | Limit to one end-to-end chain |
| Telemetry gaps | Medium | Weak correlation | Validate sources before simulation |
| Licence limit | Medium | Data loss | Monitor ingestion and reduce inputs |
| Scenario affects host | Low | High | Host-only network and snapshots |
| Evidence incomplete | Medium | Rework | Checklist before cleanup |
| Results overstated | Low | Credibility | Evidence-based reporting |

## 10. Architecture decisions to record

- Final scenario and phases.
- Telemetry sources and fields.
- Detection rules and thresholds.
- Correlation logic.
- Evidence storage.
- KPI definitions and data sources.
- Deviations from the Task 02 lab.

## 11. Current state

The architecture is a plan. No component has been configured specifically for the
Capstone, and no scenario has been executed.
