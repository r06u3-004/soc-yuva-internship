# SOC Best Practices and Recommendations

> **Document status:** Prepared reference material — to be adapted for the Task 01 assessment.
> **Owner:** r06u3-004
> **Related task:** Task 01 — Security Fundamentals Assessment
> **Last updated:** 2026-12-02

## 1. Principles

1. **Detect what matters.** Prioritize business-critical assets, realistic threats and
   techniques that are observable with available telemetry.
2. **Evidence over assumption.** Distinguish confirmed facts, hypotheses and unknowns.
3. **Defence in depth.** Combine preventive, detective and corrective controls.
4. **Design for response.** A detection without an owner and an action is incomplete.
5. **Measure honestly.** Report limitations and avoid presenting estimates as measurements.
6. **Improve continuously.** Tune, test, review and retire detection content.

## 2. Detection engineering

### 2.1 Detection lifecycle

```text
Requirement -> Hypothesis -> Data validation -> Logic development
  -> Test -> Deploy -> Monitor -> Tune -> Review / Retire
```

### 2.2 Requirements

- Link each detection to a threat, asset and ATT&CK technique.
- Define the observable behaviour and required data source.
- Document expected true positives and known false positives.
- Define severity and escalation.
- Define an owner and review date.

### 2.3 Testing

- Test with benign simulations in an isolated environment.
- Verify that the rule fires when it should.
- Verify that it does not fire on representative benign activity.
- Record the test ID, timestamp, result and evidence.
- Re-test after changes to data sources or configuration.

### 2.4 Tuning

- Use allow-lists sparingly and document them.
- Prefer context-based suppression over broad exclusions.
- Review threshold changes with the detection owner.
- Track false positives by rule.
- Avoid disabling a noisy rule without understanding why it fires.

### 2.5 Content quality

- Use clear rule names and descriptions.
- Include ATT&CK mapping and severity.
- Avoid hard-coded environment assumptions where possible.
- Keep logic readable and version-controlled.
- Remove duplicate or obsolete rules.

## 3. Log management

- Maintain a data source inventory with owners and retention.
- Synchronize time using NTP and normalize time zones.
- Monitor ingestion health and source silence.
- Protect log integrity and restrict access.
- Retain logs long enough for investigations and legal requirements.
- Parse and normalize fields consistently.
- Preserve raw events alongside normalized fields.
- Document known gaps and their impact on detection.

## 4. Triage

- Use a consistent triage checklist.
- Verify the alert against raw events.
- Check asset criticality and user context.
- Look for related activity before closing.
- Classify outcomes consistently: false positive, benign true positive, suspicious,
  confirmed incident.
- Document the decision and the evidence.
- Escalate according to defined criteria, not intuition alone.
- Preserve evidence before containment when feasible.

## 5. Investigation

- Build a timeline with UTC timestamps and note source time zones.
- Separate observation, inference and conclusion.
- Correlate at least two independent sources where possible.
- Identify scope: hosts, accounts, data, persistence, external communication.
- Check for credential and token theft, not only malware.
- Review initial access and root cause.
- Preserve evidence with hashes and chain of custody.
- Document negative findings (what was checked and not found).

## 6. Incident response

- Declare incidents early when criteria are met.
- Establish an incident commander and a communication cadence.
- Contain proportionately; consider business impact and evidence.
- Eradicate root cause, not only visible artefacts.
- Revoke credentials, sessions and tokens after identity compromise.
- Validate recovery with the system owner.
- Conduct a lessons-learned review and assign owners and deadlines.
- Track corrective actions to completion.

## 7. Threat hunting

- Start from a hypothesis tied to prioritized threats.
- Define required data and expected observables.
- Use structured techniques: stacking, clustering, baselining, outlier analysis.
- Validate findings with multiple sources.
- Convert successful hunts into detections.
- Document hunts even when no threat is found.

## 8. Threat intelligence

- Prioritize intelligence relevant to the organization's sector and technology.
- Record source, confidence and expiry for indicators.
- Combine atomic indicators with behavioural detection.
- Avoid blocking shared infrastructure without validation.
- Do not publish sensitive or victim-identifying intelligence.
- Review intelligence consumption and its operational value.

## 9. Automation

- Automate repetitive, well-defined and reversible tasks first.
- Include human approval for disruptive actions.
- Log every automated action.
- Test playbooks in a lab and version-control them.
- Define failure handling and rollback.
- Monitor automation outcomes and false actions.

## 10. Metrics and reporting

- Define metrics with formula, unit, data source and owner.
- Record timestamps at the moment of action.
- Distinguish detection, acknowledgement, containment and resolution.
- Report sample size and limitations.
- Avoid comparing metrics across incomparable scopes.
- Use metrics to improve, not to blame individuals.
- Publish only validated values with traceable evidence.

## 11. Documentation

- Use a consistent template for investigations.
- Record who, what, when, where, how and why.
- Include raw evidence references and hashes.
- Keep a decision log.
- Write for a reader who was not present.
- Protect sensitive information.
- Review documentation before submission or publication.

## 12. Training and exercises

- Run tabletop exercises for common scenarios.
- Conduct benign adversary emulation in authorized environments.
- Rotate analysts across triage, investigation and detection work.
- Review real incidents and near misses.
- Maintain a skills matrix and training plan.
- Test on-call and escalation procedures.

## 13. Governance

- Define SOC scope, services and service levels.
- Assign ownership for data sources, detections and playbooks.
- Maintain risk acceptance for known gaps.
- Review performance and coverage quarterly.
- Align with NIST CSF 2.0 functions: Govern, Identify, Protect, Detect, Respond, Recover.
- Ensure legal, privacy and compliance review of monitoring activities.

## 14. Lab-specific recommendations

For the Yuva lab and Capstone:

- Keep the lab isolated from production and the internet where possible.
- Use snapshots before destructive tests.
- Document the exact configuration and versions.
- Record timestamps before and after each test.
- Capture evidence with a consistent naming convention.
- Use benign simulations only.
- Clean up test artefacts and restore snapshots.
- Report only what was actually observed.
- Link each result to a test ID and evidence ID.

## 15. Recommended improvement cycle

```text
Measure -> Identify gap -> Prioritize -> Implement -> Validate -> Document -> Repeat
```

A SOC that does not measure its detection quality cannot demonstrate improvement.
A SOC that measures only speed cannot demonstrate effectiveness.

## 16. References

- NIST SP 800-61 Rev. 2.
- NIST Cybersecurity Framework 2.0.
- NIST SP 800-92.
- MITRE ATT&CK and D3FEND.
- CISA guidance and playbooks.
- Splunk, Microsoft and Suricata documentation.
- See [`references.md`](references.md).
