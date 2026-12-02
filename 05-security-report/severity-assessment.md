# Severity Assessment Framework

> **Document status:** Framework prepared — thresholds to be validated in the lab and Capstone.
> **Owner:** r06u3-004
> **Related task:** Task 05 — Security Report and Documentation
> **Last updated:** 2026-12-02

## 1. Purpose

Provide a consistent method for assigning incident severity. Severity drives escalation,
response urgency, communication and resourcing.

## 2. Severity is contextual

Incident severity is not the same as:

- **CVSS base score** — measures the severity of a vulnerability, not an incident.
- **Alert severity** — a rule-level setting, often static.
- **Technical impact** — one input among several.
- **Business impact** — important but not the only factor.

A medium-severity vulnerability on a critical service can produce a high-severity
incident. A high-severity malware alert on an isolated, unused test host may be low
operational severity.

## 3. Factors

| Factor | Low | Medium | High | Critical |
|---|---|---|---|---|
| Asset criticality | Test or non-essential | Supporting service | Business-critical service | Safety, life, or core mission |
| Data sensitivity | Public | Internal | Confidential or personal | Regulated, secret, or high-volume personal |
| Scope | Single isolated host | Multiple hosts or one user | Multiple systems or privileged account | Enterprise-wide or supply chain |
| Privilege | Standard user | Local administrator | Domain or cloud administrator | Tier-0 or identity provider |
| Attacker activity | Attempt only | Access without spread | Active lateral movement or persistence | Impact, exfiltration, or destruction |
| Detectability | Easily contained | Contained with effort | Evasive or persistent | Control failure or monitoring blind |
| Regulatory | None | Internal notification | Legal or regulatory reporting | Public safety or major regulatory action |

## 4. Severity levels

### 4.1 Informational

- No confirmed security impact.
- Policy violation or anomaly without evidence of compromise.
- Example: a single failed logon from a known user.

Response: document and close, or monitor.

### 4.2 Low

- Limited impact on a non-critical asset.
- No evidence of lateral movement or data access.
- Example: malware blocked on a single endpoint, no execution.

Response: standard ticket, investigate during business hours, contain if needed.

### 4.3 Medium

- Confirmed unauthorized access or malware execution on a non-critical system.
- Limited scope, no privileged account compromise.
- Possible exposure of internal data.
- Example: a phishing payload executed on one workstation with no spread.

Response: investigate promptly, contain the host, notify the system owner.

### 4.4 High

- Compromise of a business-critical system or privileged account.
- Evidence of lateral movement, persistence or data access.
- Potential regulatory notification.
- Example: domain administrator credentials compromised.

Response: immediate escalation, incident commander, containment, executive notification.

### 4.5 Critical

- Active ransomware, destructive activity or large-scale data exfiltration.
- Compromise of safety-critical or Tier-0 infrastructure.
- Enterprise-wide impact or supply chain compromise.
- Example: ransomware spreading across multiple business services.

Response: full incident response, crisis communication, legal and regulatory involvement.

## 5. Assessment worksheet

| Factor | Assessment | Weight | Score |
|---|---|---|---|
| Asset criticality | `<record>` | `<1-4>` | `<record>` |
| Data sensitivity | `<record>` | `<1-4>` | `<record>` |
| Scope | `<record>` | `<1-4>` | `<record>` |
| Privilege | `<record>` | `<1-4>` | `<record>` |
| Attacker activity | `<record>` | `<1-4>` | `<record>` |
| Detectability | `<record>` | `<1-3>` | `<record>` |
| Regulatory | `<record>` | `<1-3>` | `<record>` |

A weighted score can support consistency, but it must not replace judgement. Document
the weights and review them. Do not present a score as objective truth.

## 6. Severity decision

| Field | Value |
|---|---|
| Calculated or assessed level | `<record>` |
| Final severity | `<record>` |
| Override reason, if any | `<record>` |
| Assessor | `<record>` |
| Reviewer | `<record>` |
| Date | `<record>` |

Overrides are allowed. Record the reason.

## 7. Escalation guidance

| Severity | Initial response target | Escalation | Communication |
|---|---|---|---|
| Informational | Next business day | None | Log only |
| Low | Within one business day | SOC lead if unclear | Ticket |
| Medium | Within hours | SOC lead and system owner | Ticket and brief |
| High | Immediate | Incident commander and management | Regular updates |
| Critical | Immediate | Executive, legal, communications | Crisis cadence |

Targets are illustrative. Replace with the organization's service levels. Do not claim
they are official Yuva requirements.

## 8. Severity review

Severity can change as the investigation develops. Record each change:

| Date and time (UTC) | Previous | New | Reason | Assessor |
|---|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` | `<record>` |

## 9. Common mistakes

- Using CVSS alone to set incident severity.
- Inflating severity to obtain resources.
- Downgrading severity to avoid reporting.
- Ignoring a privileged account because the host is non-critical.
- Treating a blocked attack as no incident without checking for success.
- Failing to reassess after new evidence.
- Using inconsistent criteria across analysts.

## 10. References

- NIST SP 800-61 Rev. 2.
- NIST CSF 2.0.
- FIRST CVSS specification (for vulnerability severity, not incident severity):
  <https://www.first.org/cvss/>
- CISA incident response guidance:
  <https://www.cisa.gov/resources-tools/resources/incident-and-vulnerability-response-playbooks>
