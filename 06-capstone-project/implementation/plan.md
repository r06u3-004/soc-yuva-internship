# Capstone Implementation Plan

> **Document status:** Detailed plan — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## 1. Phase plan

### Phase 1 — Preparation

| Task | Output | Dependency |
|---|---|---|
| Confirm scenario | Scenario document | Objectives approved |
| Verify isolation | Network evidence | Lab available |
| Verify telemetry | Source checklist | Splunk, Sysmon, Suricata |
| Deploy detections | Saved searches | Task 04 rules reviewed |
| Baseline | Baseline record | Normal activity collected |

### Phase 2 — Simulation

| Task | Output | Safety |
|---|---|---|
| Create lab accounts and canary files | Asset list | Dedicated lab only |
| Start lab listener | Listener record | Lab network only |
| Execute phase 1 | Event log | Benign actions only |
| Execute phase 2 | Event log | Snapshot available |
| Capture evidence | Screenshots and exports | Before cleanup |

### Phase 3 — Detection and investigation

| Task | Output | Dependency |
|---|---|---|
| Confirm alerts | Alert register | Detections deployed |
| Triage | Triage notes | Alert context |
| Correlate | Timeline | Multi-source telemetry |
| Identify IOCs | IOC register | Investigation |
| Assess severity | Severity record | Framework |
| Document | Investigation report | Task 05 template |

### Phase 4 — Response and reporting

| Task | Output | Dependency |
|---|---|---|
| Simulate containment | Response record | Investigation |
| Document recovery | Recovery record | Containment |
| Measure KPI | KPI results | Timestamps |
| Write findings | `findings.md` | Analysis |
| Write final report | Capstone report | All records |
| Clean up | Cleanup record | Evidence captured |

## 2. Timeline

The Capstone is scheduled within the internship period. Actual dates are recorded only
when planned with the program supervisor.

| Milestone | Target date | Actual date |
|---|---|---|
| Scenario approved | `<record>` | — |
| Environment verified | `<record>` | — |
| Baseline complete | `<record>` | — |
| Scenario executed | `<record>` | — |
| Investigation complete | `<record>` | — |
| KPI calculated | `<record>` | — |
| Final report submitted | `<record>` | — |

## 3. Roles

| Role | Responsibility |
|---|---|
| Student analyst | Build, execute, investigate, document |
| Reviewer | Review scenario safety and report quality |
| Lab owner | Authorize lab activity |

## 4. Dependencies

- Task 02 lab completion.
- Task 04 detection review.
- Task 05 templates.
- KPI methodology.
- Available time and lab resources.

## 5. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Scenario too complex | Limit to two phases and three sources |
| Detection does not fire | Validate telemetry before simulation |
| Evidence missing | Use the checklist before cleanup |
| KPI timestamps incomplete | Record at each milestone |
| Report late | Draft sections as work progresses |

## 6. Quality gates

| Gate | Criteria |
|---|---|
| G1 — Scenario approval | Scope, safety and evidence plan approved |
| G2 — Environment ready | All sources verified |
| G3 — Execution complete | All phases and evidence captured |
| G4 — Investigation complete | Report passes quality checklist |
| G5 — Final report | Reviewed and submitted |

## 7. Current state

No phase has been executed. Target and actual dates are placeholders.
