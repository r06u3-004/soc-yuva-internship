# SOC Analyst Role and Responsibilities

> **Document status:** Prepared reference material — to be adapted for the Task 01 assessment.
> **Owner:** r06u3-004
> **Related task:** Task 01 — Security Fundamentals Assessment
> **Last updated:** 2026-12-02

## 1. Purpose of a Security Operations Center

A Security Operations Center (SOC) is the organizational function responsible for
continuous monitoring, detection, triage, investigation and coordinated response to
security events. The SOC combines people, processes and technology to reduce the time
between the occurrence of a malicious event and an effective response.

The SOC is not limited to operating a SIEM. Its scope typically includes:

- Monitoring security telemetry from endpoints, networks, identities and cloud services.
- Detecting known and unknown threats using rules, analytics, intelligence and hunting.
- Triaging alerts and deciding whether they represent incidents.
- Investigating scope, impact and root cause.
- Coordinating containment, eradication and recovery with IT and business owners.
- Producing records, metrics and reports that support continuous improvement.

## 2. Position within the organization

| Function | Relationship with the SOC |
|---|---|
| IT operations | Provides system context, applies changes, supports containment and recovery |
| Network and infrastructure teams | Owns firewalls, proxies, DNS and network segmentation |
| Identity and access management | Owns accounts, authentication policy and privileged access |
| Application and cloud teams | Owns application logs, cloud controls and service configuration |
| Legal and compliance | Advises on privacy, retention, notification and evidence handling |
| Human resources | Supports insider-threat and policy cases |
| Executive management | Sets risk appetite, approves escalation and funds capability |
| External providers | MSSP, incident response retainer, threat intelligence, law enforcement |

The SOC needs documented escalation paths and decision authority. Without them,
analysts detect events but cannot act on them.

## 3. Tiered analyst model

Many SOCs use a tiered model. Titles and boundaries vary by organization; the model
below describes typical responsibilities rather than a mandatory structure.

### Tier 1 — Alert triage analyst

- Monitors the alert queue and dashboards.
- Validates alert context: asset criticality, user, source, timing, known activity.
- Performs initial enrichment using SIEM, EDR, identity and threat intelligence.
- Classifies alerts as false positive, benign true positive or suspicious.
- Escalates incidents according to playbooks and service levels.
- Documents triage decisions and opens tickets.
- Recognizes when an alert requires immediate containment.

Tier 1 is a decision and documentation role, not a ticket-forwarding role.

### Tier 2 — Incident responder / investigator

- Investigates escalated alerts across multiple data sources.
- Reconstructs timelines and determines scope: affected hosts, accounts, data.
- Performs deeper log, endpoint and network analysis.
- Executes containment actions within delegated authority.
- Coordinates eradication and recovery with system owners.
- Produces investigation notes and incident reports.
- Identifies detection gaps and proposes improvements.

### Tier 3 — Senior analyst / threat hunter

- Leads complex investigations and advanced intrusions.
- Performs hypothesis-driven threat hunting.
- Develops detections and analytics.
- Conducts malware and forensic analysis when required.
- Mentors Tier 1 and Tier 2 analysts.
- Represents the SOC in major incident bridges and executive briefings.

### Supporting and specialist roles

| Role | Responsibility |
|---|---|
| Detection engineer | Designs, tests, deploys and tunes detection content |
| SOC manager | Owns staffing, processes, service levels, metrics and governance |
| Threat intelligence analyst | Produces prioritized intelligence and IOC context |
| Digital forensics specialist | Preserves and analyses host and memory evidence |
| Malware analyst | Determines capability, persistence and indicators |
| SOAR engineer | Automates enrichment, triage and response workflows |
| Compliance and privacy officer | Ensures lawful collection, retention and disclosure |

## 4. Core responsibilities

### 4.1 Monitoring

Maintain awareness of the telemetry pipeline, alert health and coverage. A silent sensor
is not evidence of a quiet environment; it may indicate a broken ingestion path.

### 4.2 Detection

Operate and improve detection content. Detection is a lifecycle: hypothesis, logic,
testing, deployment, tuning, retirement. Signature detection alone is insufficient
against living-off-the-land behaviour and novel techniques.

### 4.3 Triage

For each alert, answer:

1. Is the alert a true positive?
2. What is the affected asset and its business criticality?
3. Is the activity authorized, expected or explained by a change?
4. What is the potential scope and impact?
5. Does it require escalation or immediate containment?
6. What evidence must be preserved?

### 4.4 Investigation

Investigation establishes facts, not assumptions. Analysts correlate identity,
endpoint, network and application telemetry; build a timeline; identify initial access,
execution, persistence, privilege escalation, lateral movement, collection, command and
control, exfiltration and impact where applicable.

### 4.5 Response coordination

The SOC usually coordinates rather than unilaterally owns response. Actions may include
isolating a host, disabling an account, blocking a domain or hash, resetting credentials,
applying a virtual patch, or invoking the incident response plan.

### 4.6 Documentation

Every alert and incident must leave an auditable record: what was observed, what was
checked, what was concluded, what was done, by whom and when. Documentation supports
handover, legal review, metrics and lessons learned.

### 4.7 Communication

Analysts communicate with technical teams, management and sometimes customers. Good
communication separates confirmed facts, working hypotheses and unknowns, and avoids
alarmist or unsupported conclusions.

### 4.8 Continuous improvement

The SOC improves through detection tuning, post-incident reviews, control validation,
tabletop exercises, automation and training.

## 5. Knowledge and skills

| Domain | Expected knowledge |
|---|---|
| Networking | TCP/IP, DNS, HTTP, TLS, proxies, segmentation, common ports |
| Operating systems | Windows event logging, registry, services, scheduled tasks; Linux processes, authentication, systemd, auditd |
| Identity | Active Directory, Kerberos, LDAP, MFA, privileged access, cloud identity |
| Security tools | SIEM, EDR, IDS/IPS, firewalls, sandboxing, threat intelligence platforms |
| Threats | Malware families, phishing, ransomware, credential theft, living-off-the-land |
| Frameworks | MITRE ATT&CK, NIST CSF, NIST SP 800-61, CIS Controls |
| Analysis | Log correlation, timeline reconstruction, hypothesis testing, evidence handling |
| Communication | Clear writing, escalation briefings, report production |

## 6. Key performance and quality expectations

Typical expectations include:

- Meeting triage and escalation service levels.
- Maintaining a low false-positive rate without suppressing true positives.
- Producing complete and timely documentation.
- Improving detection coverage against prioritized threats.
- Preserving evidence correctly.
- Escalating major incidents promptly.

Metrics are discussed in [`../kpi/metrics-definition.md`](../kpi/metrics-definition.md).
Metrics must be interpreted carefully: fast closure of alerts is not valuable if
incidents are missed.

## 7. Ethical and legal responsibilities

- Access telemetry only for authorized security purposes.
- Respect privacy law, employment agreements and data retention policy.
- Protect evidence and maintain chain of custody.
- Avoid unauthorized testing or access, including during investigations.
- Disclose conflicts of interest and mistakes.
- Do not attribute attacks without sufficient evidence.
- Follow organizational policy for law enforcement and regulatory notification.

## 8. Summary for the assessment

A SOC analyst is a decision-maker working under uncertainty. The role combines technical
analysis with disciplined process: monitor, detect, triage, investigate, escalate,
document and improve. Technical tools amplify the analyst; they do not replace
judgement, context or accountability.

## 9. References

- NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide.
- NIST Cybersecurity Framework 2.0.
- MITRE ATT&CK.
- CISA, incident response and SOC guidance.
- See [`references.md`](references.md) for full citations.
