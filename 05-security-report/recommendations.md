# Recommendations Framework

> **Document status:** Framework prepared — recommendations to be written per investigation.
> **Owner:** r06u3-004
> **Related task:** Task 05 — Security Report and Documentation
> **Last updated:** 2026-12-02

## 1. Purpose

Ensure recommendations are specific, justified, prioritized, assigned and measurable.
Generic advice such as "improve security awareness" is not a useful recommendation on
its own.

## 2. Recommendation categories

| Category | Examples |
|---|---|
| Prevent | Patching, MFA, least privilege, segmentation, application control |
| Detect | New telemetry, detection logic, correlation, alert tuning |
| Respond | Playbooks, authority, communication, forensic readiness |
| Govern | Policy, ownership, risk acceptance, metrics, training |
| Recover | Backups, restoration testing, resilience, monitoring |

## 3. Structure

Each recommendation should include:

| Field | Description |
|---|---|
| ID | `REC-001` |
| Title | Short action statement |
| Finding | The finding it addresses |
| Recommendation | Specific action |
| Rationale | Why it reduces risk |
| Category | Prevent, detect, respond, govern, recover |
| Owner | Role responsible |
| Priority | High, medium, low |
| Effort | Low, medium, high |
| Success measure | How completion and effectiveness are measured |
| Target date | Date or milestone |
| Status | Open, in progress, done, accepted risk |

## 4. Prioritization

Consider:

- Risk reduction.
- Likelihood and impact of recurrence.
- Implementation effort.
- Operational disruption.
- Dependencies.
- Regulatory obligations.
- Residual risk if not implemented.

A simple priority matrix:

| Impact / effort | Low effort | High effort |
|---|---|---|
| High impact | Do first | Plan and resource |
| Low impact | Do if cheap | Defer or reject |

## 5. SMART criteria

Recommendations should be:

- **Specific** — states the system, control or process.
- **Measurable** — has a success measure.
- **Achievable** — feasible with available resources.
- **Relevant** — addresses the finding.
- **Time-bound** — has a target date.

## 6. Recommendation register

| ID | Recommendation | Finding | Category | Owner | Priority | Effort | Success measure | Target | Status |
|---|---|---|---|---|---|---|---|---|---|
| REC-001 | `<record>` | `<record>` | `<record>` | `<record>` | `<high/medium/low>` | `<low/medium/high>` | `<record>` | `<date>` | Open |

## 7. Examples of weak and strong recommendations

| Weak | Strong |
|---|---|
| "Improve monitoring." | "Enable PowerShell script block logging on all Windows servers and forward Event ID 4104 to the SIEM; validate with TS-003 by 2027-01-15." |
| "Patch systems." | "Patch the exposed VPN appliance to the vendor-fixed version by 2026-12-20 and verify with an authenticated scan." |
| "Train users." | "Deliver targeted phishing training to the finance team and measure click rate in the next simulation." |
| "Review access." | "Remove inactive local administrator accounts, enforce MFA for remote access, and review privileged group membership monthly." |

## 8. Recommendations versus findings

- A **finding** states what was observed.
- A **recommendation** states what should be done.

Do not present a recommendation as a finding. Do not claim a recommendation is
implemented unless evidence exists.

## 9. Validation

For each recommendation:

- Define how completion will be verified.
- Define how effectiveness will be measured.
- Assign a reviewer.
- Record the validation date and evidence.
- If the recommendation is not implemented, record the accepted risk and approver.

## 10. Tracking

| Status | Definition |
|---|---|
| Open | Not started. |
| In progress | Work has started. |
| Implemented | Change is deployed but not yet validated. |
| Validated | Effectiveness has been confirmed with evidence. |
| Accepted risk | Not implemented; risk formally accepted. |
| Rejected | Not implemented; decision recorded. |

## 11. References

- NIST SP 800-61 Rev. 2.
- NIST CSF 2.0.
- CIS Controls: <https://www.cisecurity.org/controls>.
- MITRE D3FEND: <https://d3fend.mitre.org/>.
