# Incident Response Lifecycle

> **Document status:** Prepared reference material — to be adapted for the Task 01 assessment.
> **Owner:** r06u3-004
> **Related task:** Task 01 — Security Fundamentals Assessment
> **Last updated:** 2026-12-02

## 1. Purpose

Incident response (IR) is the structured process for detecting, containing, eradicating
and recovering from security incidents, and for learning from them. The lifecycle used
in this repository follows NIST SP 800-61 Rev. 2:

1. Preparation.
2. Detection and Analysis.
3. Containment, Eradication and Recovery.
4. Post-Incident Activity.

These phases are iterative. New evidence during containment may return the team to
detection and analysis.

## 2. Preparation

Preparation establishes the capability before an incident occurs.

### 2.1 Governance

- Incident response policy, plan and procedures.
- Roles, responsibilities and decision authority.
- Escalation matrix and contact lists.
- Service levels and severity definitions.
- Communication and notification plans.
- Legal, privacy and regulatory requirements.
- Relationships with external providers and law enforcement.

### 2.2 Technical readiness

- Asset inventory and network diagrams.
- Centralized logging and time synchronization.
- EDR, IDS/IPS and SIEM tuned and tested.
- Backups and restoration procedures.
- Isolated analysis environment.
- Forensic tooling and evidence storage.
- Out-of-band communication.
- Playbooks for common incident types.

### 2.3 People readiness

- Training and role-based onboarding.
- Tabletop and simulation exercises.
- Clear documentation standards.
- On-call rotation and handover procedures.

### 2.4 Prevention and hardening

Preparation overlaps with preventive controls: patching, least privilege, MFA, network
segmentation, application allow-listing, email filtering, secure configuration and
backup protection. Prevention reduces incident frequency; response reduces impact.

## 3. Detection and Analysis

### 3.1 Detection sources

- SIEM alerts and correlation.
- EDR behavioural detections.
- IDS/IPS alerts.
- User reports and helpdesk tickets.
- Threat intelligence.
- External notifications.
- Anomalies found during threat hunting.
- Availability or integrity failures.

### 3.2 Validation

Not every alert is an incident. Analysts validate:

- Whether the event occurred as reported.
- Whether the activity is authorized or expected.
- The affected assets, accounts and data.
- The potential scope and spread.
- The reliability of the evidence.

### 3.3 Incident declaration

An incident should be declared when the activity meets defined criteria, for example:

- Confirmed unauthorized access.
- Malware execution with persistence or lateral movement.
- Data exposure or exfiltration.
- Ransomware or destructive activity.
- Compromise of privileged or service accounts.
- Significant availability impact.

Severity classification considers business impact, data sensitivity, scope, privilege
level and attacker activity. See [`../05-security-report/severity-assessment.md`](../05-security-report/severity-assessment.md).

### 3.4 Investigation

Build a timeline, determine initial access, execution, persistence, privilege escalation,
lateral movement, command and control, and impact. Preserve evidence. Document facts,
hypotheses and gaps separately.

### 3.5 Evidence handling

- Identify and label evidence.
- Record who collected it, when, from where and how.
- Use write blockers or forensic copies where appropriate.
- Compute and record hashes.
- Store securely with access control.
- Maintain chain of custody.
- Do not analyse original evidence directly when a copy is possible.

## 4. Containment, Eradication and Recovery

### 4.1 Containment

Short-term containment limits spread: isolate hosts, disable accounts, block indicators,
segment networks, revoke sessions and tokens, or apply temporary access restrictions.

Long-term containment stabilizes the environment while eradication is planned: patched
systems, rebuilt hosts, strengthened monitoring, temporary compensating controls.

Containment decisions balance security, business continuity and evidence preservation.
Isolating a critical server may stop an attack but also stop a business service.

### 4.2 Eradication

Remove the cause: delete malware, remove persistence, close the initial access vector,
patch vulnerabilities, reset compromised credentials, rebuild compromised systems and
invalidate stolen tokens.

Eradication must address root cause, not only visible artefacts. A cleaned host with an
unchanged vulnerable service remains compromised in practice.

### 4.3 Recovery

Restore systems and services from trusted backups or known-good images. Validate
integrity, monitor closely, confirm functionality with business owners and phase the
return to normal operation.

### 4.4 Communication during response

Provide regular updates to stakeholders. Separate confirmed facts from assumptions.
Document decisions and their rationale. Avoid premature attribution or public disclosure.

## 5. Post-Incident Activity

### 5.1 Lessons learned

Conduct a review soon after resolution, while details are fresh. Include technical
teams, business owners and, where appropriate, legal and communications.

Questions:

- What happened and how was it detected?
- What worked well?
- What delayed detection or response?
- Were the playbooks adequate?
- What evidence or telemetry was missing?
- What should be changed, by whom and by when?

### 5.2 Improvements

- New or tuned detections.
- Additional logging and retention.
- Architecture and segmentation changes.
- Patch and configuration management.
- Access control and MFA improvements.
- Playbook updates.
- Training and exercises.
- Metrics and reporting improvements.

### 5.3 Records and metrics

Document the incident record, timeline, decisions, evidence and final report. Calculate
timings and outcomes using the KPI methodology in [`../kpi/`](../kpi/README.md).
Metrics must be based on recorded timestamps, not estimates.

## 6. Roles during an incident

| Role | Responsibility |
|---|---|
| Incident commander | Coordinates response, decisions and communication |
| SOC analyst | Detects, triages, investigates and documents |
| Technical lead | Directs technical containment and eradication |
| System owner | Provides business and system context, approves changes |
| Communications lead | Manages internal and external messaging |
| Legal and privacy | Advises on obligations, evidence and notification |
| Executive sponsor | Approves major actions and resourcing |
| Scribe | Maintains the incident log and timeline |

Small teams combine roles, but responsibilities must still be explicit.

## 7. Severity and escalation

Severity is not the same as technical severity score. A medium-severity vulnerability
may cause a critical incident if it affects a core service or sensitive data. Incident
severity should consider:

- Business impact and service criticality.
- Data sensitivity and volume.
- Number of affected systems or accounts.
- Privilege level of compromised accounts.
- Whether the attacker is active.
- Regulatory or contractual implications.
- Public or media exposure.

Escalation triggers and timelines should be documented in advance.

## 8. Common response mistakes

- Delaying containment to complete analysis.
- Containing without preserving evidence.
- Cleaning a host without finding the root cause.
- Resetting one credential while other compromised credentials remain valid.
- Failing to revoke sessions and tokens.
- Communicating unverified conclusions.
- Not documenting decisions and timestamps.
- Treating recovery as the end of the incident.
- Repeating the same incident because lessons learned were not implemented.

## 9. Lab application

Task 02 applies a simplified lifecycle to benign scenarios:

```text
Prepare lab and telemetry
  -> Execute controlled test
  -> Detect and triage alert
  -> Investigate and document
  -> Contain (simulated) and recover
  -> Record lessons and metrics
```

The lab does not simulate a real production incident. Response actions are limited to
the isolated environment and are documented as exercises.

## 10. References

- NIST SP 800-61 Rev. 2 — <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- NIST Cybersecurity Framework 2.0 — <https://www.nist.gov/cyberframework>
- CISA, Incident and Vulnerability Response Playbooks.
- MITRE ATT&CK — <https://attack.mitre.org/>
- See [`references.md`](references.md).
