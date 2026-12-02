# Capstone Incident Response

> **Document status:** Plan and playbook prepared — not executed.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## 1. Purpose

Define how the Capstone simulates and documents incident response for the benign
scenario, following the NIST SP 800-61 lifecycle.

## 2. Scope

Response is simulated within the isolated lab. Actions must be reversible and must not
affect the host or external systems.

## 3. Roles

| Role | Responsibility |
|---|---|
| Analyst | Detect, triage, investigate, document |
| Incident commander | Coordinate the exercise and decisions |
| Reviewer | Confirm safety and quality |
| System owner | Authorize lab changes |

In a solo exercise, one person may hold several roles. Record which role performed each
action.

## 4. Response phases

### 4.1 Preparation

- Lab isolated and snapshotted.
- Telemetry verified.
- Playbook reviewed.
- Evidence folder ready.
- Contact and escalation list defined for the exercise.

### 4.2 Detection and analysis

- Confirm the alert.
- Validate raw events.
- Correlate sources.
- Build the timeline.
- Determine scope and IOCs.
- Assess severity.

### 4.3 Containment

Simulated actions may include:

- Isolating the lab VM from the lab network.
- Disabling the dedicated lab account.
- Blocking the lab listener port.
- Stopping the test process.
- Preserving evidence before isolation.

Record the action, time and result.

### 4.4 Eradication

- Remove test artefacts.
- Delete test accounts.
- Remove scheduled tasks or services created for the test.
- Confirm no persistence remains.

### 4.5 Recovery

- Restore the snapshot or return the VM to the baseline.
- Verify telemetry still works.
- Confirm no residual test traffic.
- Monitor for a short period.

### 4.6 Post-incident activity

- Review the timeline.
- Calculate KPI values.
- Identify detection and process gaps.
- Write lessons learned.
- Update the final report.

## 5. Decision guidance

| Situation | Action |
|---|---|
| Benign test confirmed | Continue the exercise; document as benign true positive |
| Unexpected activity outside the scenario | Stop, isolate, investigate, document |
| Telemetry failure | Stop, restore, document the gap |
| Lab isolation failure | Stop immediately, disconnect, notify |
| Evidence missing | Pause cleanup, recover evidence if possible |

## 6. Communication

| Audience | Content | Frequency |
|---|---|---|
| Reviewer | Progress, risks, decisions | Per phase |
| System owner | Changes and results | Before and after |
| Final report reader | Full narrative and evidence | At completion |

## 7. Evidence handling

- Capture before containment when feasible.
- Record timestamps in UTC.
- Preserve raw logs and screenshots.
- Register evidence IDs.
- Do not alter original evidence.
- Record chain of custody for exported files.

## 8. KPI

Record `t_start`, `t_first_event`, `t_alert`, `t_ack`, `t_contain` and `t_resolve`.
Calculate MTTD, MTTA and MTTR using
[`../../kpi/formulas.md`](../../kpi/formulas.md).

## 9. Playbook

See [`playbook.md`](playbook.md).

## 10. Current state

No response action has been executed. This is a plan for a benign exercise.
