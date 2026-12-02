# Capstone Monitoring

> **Document status:** Plan prepared — no Capstone monitoring configured.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## 1. Purpose

Define the monitoring scope, data sources, dashboards and health checks for the
Capstone.

## 2. Monitoring scope

| Domain | Source | Purpose |
|---|---|---|
| Authentication | Windows Security 4624, 4625, 4672, 4720, 4732 | Identity activity |
| Endpoint process | Sysmon 1 | Execution and lineage |
| Endpoint file | Sysmon 11 | File creation and ransomware-like activity |
| Endpoint network | Sysmon 3 | Outbound connections |
| PowerShell | PowerShell 4104 | Script content |
| Network | Suricata EVE JSON | Alerts, flows, DNS, HTTP |
| SIEM health | Splunk internal logs | Ingestion and licence |

## 3. Dashboards

| Dashboard | Panels | Status |
|---|---|---|
| Authentication overview | Failed/successful logons, top accounts, source IPs | Not built |
| Endpoint activity | Process counts, rare processes, PowerShell usage | Not built |
| Network activity | Top destinations, Suricata alerts, uncommon ports | Not built |
| Detection health | Alert counts, rules fired, false positives | Not built |
| Ingestion health | Events per host, last event, licence usage | Not built |

## 4. Alerts

| Alert | Detection | Status |
|---|---|---|
| Failed logon burst | DET-001 | Not deployed |
| Password spraying | DET-002 | Not deployed |
| Encoded PowerShell | DET-003 | Not deployed |
| Suspicious process creation | DET-004 | Not deployed |
| Privilege escalation | DET-005 | Not deployed |
| Suspicious outbound | DET-006 | Not deployed |
| Ransomware-like file activity | DET-007 | Not deployed |

## 5. Health checks

| Check | Frequency | Method | Status |
|---|---|---|---|
| Forwarder status | Before each phase | Service status and last event | Not started |
| Sysmon events | Before each phase | Search count | Not started |
| Suricata capture | Before each phase | EVE output and drop stats | Not started |
| Splunk ingestion | Before each phase | Events by host and source | Not started |
| Licence usage | Before each phase | Splunk licence panel | Not started |
| Time synchronization | Before each phase | NTP status | Not started |

## 6. Baseline

Record normal activity before the scenario:

| Metric | Baseline value | Period | Notes |
|---|---|---|---|
| Events per hour | `<record>` | `<record>` | `<record>` |
| Failed logons | `<record>` | `<record>` | `<record>` |
| PowerShell executions | `<record>` | `<record>` | `<record>` |
| Network destinations | `<record>` | `<record>` | `<record>` |
| Suricata alerts | `<record>` | `<record>` | `<record>` |

Do not use a baseline value from another environment.

## 7. Monitoring checklist

- [ ] All sources are searchable.
- [ ] Dashboards are built.
- [ ] Alerts are enabled.
- [ ] Alert actions are configured.
- [ ] Health checks are scheduled.
- [ ] Baseline is recorded.
- [ ] Evidence capture is ready.

## 8. Current state

No Capstone monitoring has been configured. The tables are plans and blanks.
