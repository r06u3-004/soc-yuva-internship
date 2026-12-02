# Lab Investigation Template

> **Document status:** Template — copy for each investigation.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Case identification

| Field | Value |
|---|---|
| Investigation ID | `INV-TS-00X-<short-name>` |
| Related test | `<TS-00X>` |
| Detection | `<DET-00X>` |
| Analyst | `<name>` |
| Reviewer | `<name>` |
| Opened (UTC) | `<YYYY-MM-DDThh:mm:ssZ>` |
| Closed (UTC) | `<YYYY-MM-DDThh:mm:ssZ>` |
| Status | `<open / closed>` |

## 2. Alert summary

| Field | Value |
|---|---|
| Alert name | `<record>` |
| Alert time (UTC) | `<record>` |
| Severity | `<record>` |
| Host | `<record>` |
| User | `<record>` |
| Source IP | `<record>` |
| Destination IP and port | `<record>` |
| Triggering event | `<record>` |

## 3. Initial validation

| Question | Answer | Evidence |
|---|---|---|
| Did the event occur as reported? | `<yes/no>` | `<evidence ID>` |
| Is the activity part of an authorized test? | `<yes/no>` | `<test ID>` |
| Is the raw event consistent with the rule? | `<yes/no>` | `<evidence ID>` |
| Are fields parsed correctly? | `<yes/no>` | `<evidence ID>` |

## 4. Timeline

| Time (UTC) | Source | Event | Significance | Evidence |
|---|---|---|---|---|
| `<record>` | `<source>` | `<event>` | `<initial access / execution / ...>` | `<ID>` |

## 5. Investigation details

### 5.1 Endpoint

`<Process, parent, command line, user, file activity, persistence.>`

### 5.2 Identity

`<Logon type, source, account context, privilege changes.>`

### 5.3 Network

`<Connections, DNS, protocol, destination, volume.>`

### 5.4 Data and impact

`<Files accessed, data exposed, service impact.>`

## 6. Findings

| # | Finding | Confidence | Evidence |
|---|---|---|---|
| 1 | `<record>` | `<low/medium/high>` | `<ID>` |

## 7. IOC assessment

| Type | Value | Confidence | Action | Evidence |
|---|---|---|---|---|
| `<type>` | `<value>` | `<low/medium/high>` | `<monitor/block/none>` | `<ID>` |

## 8. Severity and impact

| Factor | Assessment |
|---|---|
| Affected asset criticality | `<record>` |
| Data sensitivity | `<record>` |
| Scope | `<record>` |
| Privilege level | `<record>` |
| Activity status | `<record>` |
| Overall severity | `<informational/low/medium/high/critical>` |
| Rationale | `<record>` |

## 9. Response

| Action | Time (UTC) | Performed by | Result | Evidence |
|---|---|---|---|---|
| `<action>` | `<record>` | `<record>` | `<record>` | `<ID>` |

## 10. Classification and conclusion

| Field | Value |
|---|---|
| Classification | `<false positive / benign true positive / suspicious / incident>` |
| Conclusion | `<factual summary>` |
| Open questions | `<record>` |
| Limitations | `<record>` |

## 11. KPI timings

| Milestone | UTC timestamp | Source |
|---|---|---|
| `t_start` | `<record>` | Test log |
| `t_first_event` | `<record>` | SIEM |
| `t_alert` | `<record>` | Alert |
| `t_ack` | `<record>` | Analyst |
| `t_resolve` | `<record>` | Analyst |

## 12. Improvements

| Improvement | Type | Owner | Priority | Status |
|---|---|---|---|---|
| `<record>` | `<detection/telemetry/process/tooling>` | `<record>` | `<high/medium/low>` | Open |

## 13. Evidence register

| Evidence ID | File | Description |
|---|---|---|
| `<ID>` | `<file>` | `<record>` |

## 14. Sign-off

| Role | Name | Date |
|---|---|---|
| Analyst | `<name>` | `<date>` |
| Reviewer | `<name>` | `<date>` |
