# Security Monitoring and Log Analysis

> **Document status:** Prepared reference material — to be adapted for the Task 01 assessment.
> **Owner:** r06u3-004
> **Related task:** Task 01 — Security Fundamentals Assessment
> **Last updated:** 2026-12-02

## 1. Purpose of security monitoring

Security monitoring is the continuous collection, processing and analysis of telemetry
to detect, investigate and respond to security events. Effective monitoring answers
three questions:

1. What is happening in the environment?
2. Is it expected, benign or malicious?
3. What should be done about it?

Monitoring is not the same as logging. Logging records events; monitoring turns those
records into decisions.

## 2. Telemetry sources

| Source | Examples | Security value |
|---|---|---|
| Endpoint | Sysmon, EDR, Windows Security log, Linux auditd | Process, file, registry, network, authentication |
| Network | Firewall, proxy, DNS, NetFlow, IDS/IPS | Connections, protocols, domains, signatures |
| Identity | Active Directory, Entra ID, LDAP, SSO | Logons, MFA, privilege changes, token activity |
| Email | Mail gateway, Microsoft 365, phishing reports | Delivery, attachments, URLs, mailbox rules |
| Cloud | AWS CloudTrail, Azure Activity Log, GCP audit logs | Control-plane changes, access, data operations |
| Application | Web servers, databases, SaaS audit logs | Access, errors, administrative actions |
| Vulnerability management | Scanner results, asset inventory | Exposure and patch context |
| Threat intelligence | Feeds, advisories, sandbox reports | Context and indicators |
| Physical | Badge access, CCTV | Insider and facility incidents |

A SOC should maintain a data source inventory that records owner, format, retention,
ingestion method, time synchronization and known gaps.

## 3. Log quality principles

### 3.1 Time synchronization

All sources should use NTP. Timestamp discrepancies break correlation and timelines.
Record time zones and normalize to UTC where possible.

### 3.2 Completeness

Missing logs create blind spots. Monitor ingestion health, license limits, forwarder
status and source silence. A drop in volume can indicate a failure or an attacker
disabling logging.

### 3.3 Integrity

Protect logs from modification and deletion. Use centralized collection, access
controls, append-only storage where possible, and separation of duties. Logs may be
evidence and must be handled accordingly.

### 3.4 Context

A log entry without asset criticality, user role and network zone is difficult to
prioritize. Enrichment tables should map hosts to owners, business services and
criticality.

### 3.5 Retention

Retention must satisfy investigation, legal and regulatory requirements. Short
retention limits historical analysis and incident reconstruction.

### 3.6 Privacy and lawful processing

Collect only what is necessary and authorized. Restrict access to sensitive fields.
Document legal basis and retention. Avoid exposing personal data in public repositories.

## 4. Log analysis workflow

```text
Collect -> Parse/Normalize -> Enrich -> Correlate -> Detect -> Triage -> Investigate
   ^                                                                        |
   +---------------------------- feedback and tuning ----------------------+
```

### 4.1 Collect

Configure sources and forwarders. Confirm events arrive in the SIEM. Verify field
extraction with representative events.

### 4.2 Parse and normalize

Map vendor fields to a common schema. Consistent field names (user, host, source IP,
destination IP, process, command line) enable cross-source searches.

### 4.3 Enrich

Add asset criticality, identity attributes, geo-location, threat intelligence and
known-good context. Enrichment should be automated and maintained.

### 4.4 Correlate

Combine events across sources and time. Example: a failed-login burst followed by a
successful login, a new service creation and an outbound connection to a rare domain.

### 4.5 Detect

Apply rules, analytics, machine learning or hunting hypotheses. Every detection should
have an owner, purpose, data dependency, test record and tuning history.

### 4.6 Triage

Evaluate severity, confidence and business context. Decide whether to close, monitor,
escalate or contain. Document the rationale.

### 4.7 Investigate

Pivot across data sources, build a timeline, identify scope, preserve evidence and
determine root cause.

## 5. Analysis techniques

### 5.1 Baselining

Establish normal patterns for users, hosts, services and network traffic. Compare
current activity against the baseline. Baselines must account for change: new
applications, seasonal activity and staff turnover.

### 5.2 Frequency analysis

Rare events are not automatically malicious, and common events are not automatically
benign. Frequency analysis helps identify anomalies but requires context.

### 5.3 Stacking

Group events by a field and count them to find outliers:

```text
Process name -> count
Parent process -> count
Source IP -> count
Destination domain -> count
```

Stacking is a core hunting and triage technique.

### 5.4 Clustering

Group similar events to identify patterns across hosts or users. Useful for finding
campaigns, common tooling and widespread anomalies.

### 5.5 Timeline analysis

Order events chronologically across sources. Resolve time zone differences and clock
skew. Mark confirmed, inferred and unknown events distinctly.

### 5.6 Pivoting

Move from an initial indicator to related entities: process to parent, user to logons,
host to network connections, domain to DNS queries. Pivoting expands scope without
losing analytical discipline.

### 5.7 Hypothesis-driven hunting

Start with a testable hypothesis, for example: "An attacker using PowerShell for
reconnaissance would generate script block events containing account discovery
commands." Define data requirements, run the query, validate results and convert
successful hypotheses into detections.

## 6. Alert triage framework

| Question | Evidence to check |
|---|---|
| What triggered the alert? | Rule logic, raw event, threshold |
| Is the activity expected? | Change record, software inventory, user role |
| Who and what is affected? | User, host, asset criticality, data classification |
| Is there related activity? | Authentication, process, network, email |
| What is the potential impact? | Data, availability, regulatory, financial |
| What is the confidence? | Corroborating sources, indicator quality |
| What action is required? | Monitor, escalate, contain, block, notify |

## 7. Common monitoring failures

- Collecting logs without using them.
- Alerting on every event instead of meaningful behaviour.
- No asset context, leading to incorrect prioritization.
- Unmonitored log sources and ingestion gaps.
- Rules that were never tested.
- No tuning process, causing alert fatigue.
- No documentation of triage decisions.
- Ignoring identity and cloud telemetry.
- Treating SIEM alerts as the only detection source.
- Failing to preserve evidence during response.

## 8. Monitoring in the lab context

Task 02 defines the lab telemetry pipeline and test scenarios. Task 04 documents the
tool-specific configuration. The lab is intentionally small, but the principles are the
same as in production: time synchronization, known data sources, tested detection logic,
documented triage and measurable response.

Planned lab sources:

- Windows Security, System and PowerShell logs.
- Sysmon operational log.
- Suricata EVE JSON.
- Splunk internal logs and ingestion health.

No claim is made that these sources are already configured or that monitoring has been
validated.

## 9. References

- NIST SP 800-92, Guide to Computer Security Log Management.
- NIST SP 800-61 Rev. 2.
- Splunk Documentation — <https://docs.splunk.com/Documentation>
- Microsoft Learn — Windows security auditing.
- Suricata Documentation — <https://docs.suricata.io/>
- See [`references.md`](references.md).
