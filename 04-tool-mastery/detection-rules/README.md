# Detection Rules

> **Document status:** Detection catalogue prepared — no rule deployed or validated.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Purpose

Document detection logic for the seven required SOC scenarios in a consistent format
that supports deployment, testing, tuning and investigation.

## 2. Catalogue

| ID | Detection | Data source | ATT&CK | Test | Proposed severity | Status |
|---|---|---|---|---|---|---|
| DET-001 | Multiple failed logon attempts | Windows Security 4625 | T1110 | TS-001 | Low | Documented |
| DET-002 | Brute-force / password spraying | Windows Security 4625, 4624 | T1110.003 | TS-002 | Medium | Documented |
| DET-003 | Suspicious PowerShell execution | Sysmon 1, PowerShell 4104 | T1059.001, T1027 | TS-003 | High | Documented |
| DET-004 | Suspicious process creation | Sysmon 1 | T1047, T1059 | TS-004 | Medium | Documented |
| DET-005 | Privilege escalation indicators | Security 4720, 4732, 4672 | T1136.001, T1098 | TS-005 | High | Documented |
| DET-006 | Suspicious outbound connection | Sysmon 3, Suricata | T1071, T1095 | TS-006 | Medium | Documented |
| DET-007 | Ransomware-like file activity | Sysmon 11, Security 4688 | T1486, T1490 | TS-007 | High | Documented |

## 3. Document structure

Each detection document contains:

1. Detection objective.
2. Data source and required telemetry.
3. Query or detection logic.
4. Explanation of the logic.
5. Expected observable behaviour.
6. MITRE ATT&CK mapping.
7. False-positive considerations.
8. Investigation recommendations.
9. Validation status and test reference.
10. Tuning and limitations.
11. Evidence to collect.
12. References.

## 4. Status definitions

| Status | Meaning |
|---|---|
| Documented | Logic is written in the repository. |
| Deployed | The saved search or rule exists in the lab. |
| Validated | A benign test produced the expected result with evidence. |
| Tuned | Logic changed after validation and re-tested. |
| Retired | Removed with a documented reason. |

The catalogue currently shows **Documented** for all rules. This means the logic exists
as an example, not that it works.

## 5. Severity

Proposed severity is a starting point for triage. Actual severity depends on asset
criticality, data sensitivity, scope, privilege level and attacker activity. Use the
framework in
[`../../05-security-report/severity-assessment.md`](../../05-security-report/severity-assessment.md).

## 6. Thresholds

Thresholds in the examples are illustrative. Production thresholds must be based on
baselining, business context and measured false-positive rates. Record every threshold
change and its reason.

## 7. Query validation

Before deployment:

- Confirm the index and sourcetype.
- Confirm field extraction.
- Run the query over a known benign period.
- Run the associated benign scenario.
- Compare the result with raw events.
- Document the result.
- Test at least one benign control activity.

## 8. Safety

The detection examples are for defensive use in an authorized lab. Do not execute the
simulation procedures on production or third-party systems. Do not use real malware.
Do not publish sensitive indicators or victim data.

## 9. Detection coverage

Coverage is tracked against the seven scenarios, not against all of ATT&CK. A broader
coverage assessment can be added in the Capstone, but must state its scope.

```text
Detection Coverage = validated techniques in scope / techniques in scope x 100
```

At present, zero rules are validated, so measured coverage is not reported. The
existence of seven documents is not evidence of coverage.

## 10. References

- MITRE ATT&CK — <https://attack.mitre.org/>
- Splunk Search Reference — <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference>
- Microsoft Windows auditing — <https://learn.microsoft.com/windows/security/threat-protection/auditing/>
- Suricata rules — <https://docs.suricata.io/en/latest/rules/intro.html>
