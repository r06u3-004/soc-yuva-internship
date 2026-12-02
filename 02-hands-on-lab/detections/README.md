# Detection Deployment and Validation

> **Document status:** Deployment plan prepared — no rule deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Purpose

Define how the detection rules documented in Task 04 are deployed, tested and tracked in
the lab. This directory records deployment status; the detection logic itself lives in
[`../../04-tool-mastery/detection-rules/`](../../04-tool-mastery/detection-rules/README.md).

## 2. Detection catalogue

| ID | Detection | Scenario | Data source | Status |
|---|---|---|---|---|
| DET-001 | Multiple failed logons | TS-001 | Windows Security 4625 | Documented, not deployed |
| DET-002 | Password spraying | TS-002 | Windows Security 4625 | Documented, not deployed |
| DET-003 | Suspicious PowerShell | TS-003 | Sysmon 1, PowerShell 4104 | Documented, not deployed |
| DET-004 | Suspicious process creation | TS-004 | Sysmon 1 | Documented, not deployed |
| DET-005 | Privilege escalation indicators | TS-005 | Security 4720, 4732, 4672 | Documented, not deployed |
| DET-006 | Suspicious outbound connection | TS-006 | Sysmon 3, Suricata | Documented, not deployed |
| DET-007 | Ransomware-like file activity | TS-007 | Sysmon 11 | Documented, not deployed |

Status values:

| Status | Meaning |
|---|---|
| Documented | Logic exists in the repository. |
| Deployed | Saved search or alert exists in the lab SIEM. |
| Validated | A test produced the expected result and evidence. |
| Tuned | Logic was changed after validation and re-tested. |
| Retired | Rule removed with a documented reason. |

## 3. Deployment standard

Each detection should be deployed as:

- A saved search with a clear name, for example `SOC-LAB - DET-001 Multiple Failed Logons`.
- A description referencing the detection ID and ATT&CK technique.
- A defined schedule and time window.
- A documented threshold.
- A severity and alert action.
- A throttle or suppression policy.
- An owner and review date.
- A link to the test scenario and evidence.

Naming convention:

```text
SOC-LAB - DET-00X - <short description>
```

## 4. Deployment procedure

1. Confirm the data source is present and parsed.
2. Run the SPL manually over a known period.
3. Verify field names against actual events.
4. Save the search with the documented schedule.
5. Configure alert conditions, severity and throttling.
6. Trigger the associated benign scenario.
7. Record the result and evidence.
8. Tune only with a documented rationale.
9. Re-test after tuning.
10. Update the status table.

## 5. Validation criteria

A detection is validated only when:

- The benign scenario generates the expected raw events.
- The saved search returns the expected event or threshold.
- The alert fires within the expected schedule.
- The alert contains enough context to triage.
- A representative benign activity does not trigger it, or the false positive is
  documented and accepted.
- The result and evidence are recorded.
- The test register and KPI sheet are updated.

## 6. False-positive testing

For each detection, define at least one benign activity that resembles the scenario but
should not alert. Examples:

| Detection | Benign control activity |
|---|---|
| DET-001 | One mistyped password, then a successful logon |
| DET-002 | Normal helpdesk password reset for one account |
| DET-003 | Signed administrative script with a documented purpose |
| DET-004 | Approved software deployment using WMI |
| DET-005 | Approved account creation with a change ticket |
| DET-006 | Approved backup or monitoring connection on a non-standard port |
| DET-007 | Software installer creating many files |

The control activity must also be benign and authorized. Record whether the rule fired
and whether the result was acceptable.

## 7. Alert content requirements

An alert should include, where available:

- Detection ID and name.
- Host and user.
- Source and destination IP and port.
- Process image, parent image and command line.
- File path and extension.
- Count and time window.
- ATT&CK technique.
- Severity.
- Link to the investigation template.

## 8. Tuning log

| Date | Detection | Change | Reason | Re-tested | Result |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

No tuning entries exist yet.

## 9. Deployment status summary

| Metric | Value |
|---|---|
| Detections documented | 7 |
| Detections deployed | 0 |
| Detections validated | 0 |
| Detections tuned | 0 |
| Detections retired | 0 |

These are counts of repository artefacts, not measured detection performance.

## 10. References

- Splunk Documentation, alerting:
  <https://docs.splunk.com/Documentation/Splunk/latest/Alert>
- Splunk Documentation, saved searches:
  <https://docs.splunk.com/Documentation/Splunk/latest/Alert/SavedSearches>
- MITRE ATT&CK:
  <https://attack.mitre.org/>
