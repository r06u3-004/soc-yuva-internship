# Business and Technical Impact

> **Document status:** Template — no impact assessment until an incident is selected and sourced.
> **Owner:** r06u3-004
> **Related task:** Task 03 — Real-World Case Study Analysis
> **Last updated:** 2026-12-02

## 1. Purpose

Assess the technical and business impact of the incident using reported facts. Separate
confirmed impact, reported estimates and analyst inference.

## 2. Impact summary

| Dimension | Reported impact | Confidence | Source |
|---|---|---|---|
| Operational | `<record>` | `<confirmed/reported/estimated/unknown>` | `<source>` |
| Financial | `<record>` | `<...>` | `<source>` |
| Data | `<record>` | `<...>` | `<source>` |
| Regulatory | `<record>` | `<...>` | `<source>` |
| Reputational | `<record>` | `<...>` | `<source>` |
| Human | `<record>` | `<...>` | `<source>` |

Do not invent a financial figure. If a source publishes an estimate, cite it and state
the methodology or uncertainty.

## 3. Operational impact

| Service or process | Disruption | Duration | Source |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<source>` |

Questions:

- Which business services were unavailable?
- Was the impact temporary or permanent?
- Were backups usable?
- How long did recovery take?
- Were third parties affected?

## 4. Data impact

| Data category | Volume | Sensitivity | Confirmed exfiltration? | Source |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<yes/no/unknown>` | `<source>` |

Distinguish:

- Data encrypted.
- Data deleted.
- Data stolen.
- Data exposed accidentally.
- Data access attempted but not confirmed.

## 5. Financial impact

| Cost category | Reported value | Basis | Confidence |
|---|---|---|---|
| Response and recovery | `<record>` | `<record>` | `<record>` |
| Business interruption | `<record>` | `<record>` | `<record>` |
| Legal and regulatory | `<record>` | `<record>` | `<record>` |
| Customer remediation | `<record>` | `<record>` | `<record>` |
| Ransom payment | `<record>` | `<record>` | `<record>` |
| Reputation and churn | `<record>` | `<record>` | `<record>` |

If no reliable figure exists, state "not publicly quantified". Do not estimate without a
documented method.

## 6. Regulatory and legal impact

| Obligation | Applicable? | Reported outcome | Source |
|---|---|---|---|
| Breach notification | `<yes/no/unknown>` | `<record>` | `<source>` |
| Sector-specific regulation | `<record>` | `<record>` | `<source>` |
| Litigation | `<record>` | `<record>` | `<source>` |
| Law enforcement involvement | `<record>` | `<record>` | `<source>` |

## 7. Reputational impact

`<Describe reported customer, media or market reaction. Avoid speculation.>`

## 8. Technical impact

| System | Impact | Recovery action | Residual risk |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` |

## 9. Business continuity

| Question | Assessment | Source |
|---|---|---|
| Were backups available and tested? | `<record>` | `<source>` |
| Was a disaster recovery plan invoked? | `<record>` | `<source>` |
| Were manual workarounds used? | `<record>` | `<source>` |
| Were suppliers or customers affected? | `<record>` | `<source>` |

## 10. Impact severity

| Factor | Assessment |
|---|---|
| Scope | `<record>` |
| Data sensitivity | `<record>` |
| Service criticality | `<record>` |
| Duration | `<record>` |
| Regulatory exposure | `<record>` |
| Overall business severity | `<record>` |
| Rationale | `<record>` |

## 11. Limitations

- Public reports may omit financial and operational details.
- Victims may understate or overstate impact.
- Estimates may use different methodologies.
- Data exfiltration may be discovered later.
- Reputational impact is difficult to measure.

## 12. Quality checklist

- [ ] Every figure has a source.
- [ ] Estimates are labelled.
- [ ] Confirmed and suspected data loss are separated.
- [ ] No financial value is invented.
- [ ] Technical and business impact are distinguished.
- [ ] Limitations are stated.

## 13. References

- Source list: [`references.md`](references.md).
- CISA #StopRansomware: <https://www.cisa.gov/stopransomware>.
