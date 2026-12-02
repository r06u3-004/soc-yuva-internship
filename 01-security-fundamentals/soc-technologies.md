# SOC Technologies: SIEM, IDS, IPS, EDR and Related Systems

> **Document status:** Prepared reference material — to be adapted for the Task 01 assessment.
> **Owner:** r06u3-004
> **Related task:** Task 01 — Security Fundamentals Assessment
> **Last updated:** 2026-12-02

## 1. Technology landscape

A SOC combines complementary technologies. No single tool provides complete visibility,
and overlapping data sources are valuable when they corroborate each other.

| Technology | Primary function | Typical data | Strength | Main limitation |
|---|---|---|---|---|
| SIEM | Centralize, correlate, alert, report | Logs and events from many sources | Cross-source correlation and retention | Cost, tuning effort, parsing complexity |
| IDS | Detect network intrusions | Network packets, flows | Protocol and signature visibility | Encryption limits payload inspection |
| IPS | Detect and block network intrusions | Inline network traffic | Active prevention | False positives can disrupt business traffic |
| EDR | Endpoint detection and response | Process, file, registry, network, memory | Deep endpoint telemetry and response | Agent coverage, cost, possible attacker tampering |
| XDR | Correlate multiple security domains | Endpoint, identity, email, cloud, network | Integrated detection and response | Vendor lock-in, data normalization differences |
| SOAR | Automate and orchestrate workflows | Alerts, enrichment, ticketing, actions | Speed and consistency | Automation errors, maintenance, brittle integrations |
| UEBA | Model user and entity behaviour | Identity and activity data | Detects anomalous behaviour | Baselines can be noisy, privacy concerns |
| NDR | Analyse network traffic and flows | Packets, metadata, DNS, TLS | East-west visibility | Encryption, deployment placement, volume |
| Threat intelligence platform | Aggregate and operationalize intelligence | Feeds, reports, indicators | Context and prioritization | Quality varies, indicator decay |
| Deception / honeypot | Detect unauthorized interaction | Decoy systems and credentials | High-fidelity alerts | Limited coverage, maintenance |
| Vulnerability management | Identify and prioritize exposure | Scan and asset data | Preventive prioritization | Point-in-time view, false positives |
| Case management | Track investigations and response | Alerts, tasks, evidence | Accountability and reporting | Process discipline required |

## 2. Security Information and Event Management (SIEM)

### 2.1 Purpose

A SIEM collects logs from multiple sources, normalizes and stores them, correlates events,
generates alerts and provides search, dashboards and reporting.

### 2.2 Core components

- **Collection layer** — agents, forwarders, syslog, APIs, cloud connectors.
- **Parsing and normalization** — field extraction and common information model.
- **Indexing and storage** — searchable retention, often tiered.
- **Correlation engine** — rules, thresholds, state, lookups.
- **Alerting** — queues, notifications, ticket integration.
- **Search and visualization** — analyst interface and dashboards.
- **Administration** — users, roles, data models, retention, health.

### 2.3 Strengths

- Cross-source correlation.
- Centralized retention and search.
- Compliance reporting.
- A common workflow for analysts.
- Extensible detection content.

### 2.4 Limitations

- Ingestion cost and licence limits.
- Poorly parsed logs produce unreliable detections.
- Rules require ongoing tuning.
- SIEM is not a forensic tool and may not retain full packet or memory data.
- Correlation depends on accurate time and consistent field names.
- Attackers may target the SIEM or its ingestion path.

### 2.5 Example use cases

- Correlate failed logons with successful authentication and privilege changes.
- Detect new service installation across endpoints.
- Identify rare parent-child process relationships.
- Alert on security log clearing.
- Track administrative changes in cloud control planes.

## 3. Intrusion Detection System (IDS)

### 3.1 Purpose

An IDS inspects network traffic or system activity and raises alerts on suspicious
patterns. A network IDS is usually deployed on a span port or network tap and does not
block traffic.

### 3.2 Detection methods

| Method | Description | Example |
|---|---|---|
| Signature | Matches known patterns | Suricata rule for a known exploit string |
| Protocol anomaly | Detects malformed or non-compliant protocol behaviour | Invalid DNS or HTTP encoding |
| Behavioural | Detects deviations from expected patterns | Beaconing, unusual data volume |
| Reputation | Matches known-bad infrastructure | Threat intelligence feeds |

### 3.3 Strengths

- Visibility into network activity without inline disruption.
- Protocol-aware detection.
- Useful for identifying scanning, exploitation attempts and command-and-control traffic.
- Complements endpoint telemetry.

### 3.4 Limitations

- Encryption limits payload inspection.
- High-speed networks require tuning and adequate hardware.
- Signatures miss novel or obfuscated attacks.
- Placement affects what is visible.
- Alert volume can be high without tuning.

### 3.5 Suricata example

Suricata can produce alerts and rich EVE JSON records. A simplified rule:

```text
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"EXAMPLE - Suspicious user agent";
  flow:established,to_server; http.user_agent; content:"ExampleAgent"; nocase;
  classtype:attempted-recon; sid:9000001; rev:1;)
```

This is illustrative and must be validated in a controlled lab before operational use.

## 4. Intrusion Prevention System (IPS)

### 4.1 Purpose

An IPS is deployed inline and can block or modify traffic in addition to alerting.
It applies the same detection methods as an IDS but with active response.

### 4.2 Strengths

- Can stop known attacks in real time.
- Useful for protecting exposed services.
- Can enforce protocol and policy constraints.

### 4.3 Limitations and risks

- False positives can block legitimate business traffic.
- Inline failure can affect availability.
- Encrypted traffic limits inspection.
- Bypass techniques and evasion remain possible.
- Requires change control, testing and monitoring.

### 4.4 IDS versus IPS

| Aspect | IDS | IPS |
|---|---|---|
| Deployment | Passive (tap/span) | Inline |
| Action | Alert | Alert and block/modify |
| Availability risk | Low | Higher |
| Evasion resistance | Limited | Better if tuned, but not absolute |
| Typical use | Monitoring and forensics | Enforcement at a trust boundary |

Many organizations run IDS in detection mode first, tune it, and only then enable
blocking for selected signatures.

## 5. Endpoint Detection and Response (EDR)

### 5.1 Purpose

EDR agents collect rich endpoint telemetry and provide detection, investigation and
response capabilities such as process isolation, file quarantine and remote shell.

### 5.2 Telemetry

- Process creation and termination, including command lines and parent processes.
- File creation, modification and deletion.
- Registry changes.
- Network connections.
- Module loads and script execution.
- User logons and privilege changes.
- Memory and behavioural analytics.

### 5.3 Strengths

- Deep visibility into attacker behaviour on hosts.
- Behavioural detection beyond signatures.
- Fast containment.
- Historical telemetry for investigation.

### 5.4 Limitations

- Agent must be installed and healthy.
- Attackers may attempt to disable or bypass the agent.
- Cloud-hosted or unmanaged devices may be out of scope.
- High data volume and cost.
- Alert tuning is still required.
- EDR is not a full disk or memory forensic tool by itself.

### 5.5 EDR versus antivirus

Traditional antivirus focuses on known malware signatures. EDR focuses on behaviour,
telemetry and response. Many products combine both. EDR should not be treated as
infallible; defence in depth remains necessary.

## 6. Extended Detection and Response (XDR)

XDR integrates telemetry from endpoints, identity, email, cloud and network into a
single detection and response platform. Benefits include cross-domain correlation and
simplified workflows. Risks include vendor lock-in, uneven coverage across domains and
opaque analytics. XDR complements a SIEM; it does not automatically replace it.

## 7. Security Orchestration, Automation and Response (SOAR)

SOAR platforms execute playbooks that enrich alerts, create tickets, notify analysts
and perform response actions. Automation is valuable for repetitive, well-understood
tasks. It is dangerous when applied to ambiguous decisions without human oversight.
Playbooks require version control, testing, rollback and audit logging.

## 8. User and Entity Behaviour Analytics (UEBA)

UEBA models normal behaviour for users, hosts and services, then flags deviations.
Examples include unusual login times, abnormal data access, rare peer connections and
unusual administrative actions. UEBA can detect insider threats and account takeover,
but baselines can be noisy and privacy-sensitive.

## 9. Network Detection and Response (NDR)

NDR analyses network metadata and traffic to detect threats, often focusing on
east-west movement, DNS, TLS and encrypted traffic patterns. It complements IDS by
emphasizing behaviour and anomaly detection rather than signatures alone.

## 10. Deception

Honeypots, honey tokens and decoy credentials provide high-fidelity signals because
legitimate users should not interact with them. They are not a substitute for broad
monitoring and require careful placement and maintenance.

## 11. Integration principles

1. **Prefer multiple corroborating sources** — endpoint, identity and network together.
2. **Normalize time** — use NTP and a common time zone for analysis.
3. **Preserve raw events** — normalization can hide context.
4. **Document data ownership and retention** — especially for cloud and SaaS.
5. **Monitor the monitors** — alert on agent silence, ingestion gaps and configuration
   changes.
6. **Test detection content** — a rule that has never fired may be broken.
7. **Minimize unnecessary collection** — privacy and cost matter.
8. **Design for containment** — detection without response capability is incomplete.

## 12. Mapping technologies to the lab

| Lab component | Role | Task reference |
|---|---|---|
| Splunk Enterprise | SIEM: collection, search, correlation, dashboards | Task 02, Task 04 |
| Sysmon | Endpoint telemetry | Task 02, Task 04 |
| Windows Event Logs | Native authentication, process and policy events | Task 02, Task 04 |
| Suricata | Network IDS and alerting | Task 02, Task 04 |
| Isolated hypervisor network | Safe test boundary | Task 02 |

The lab does not include a production EDR, IPS or SOAR platform. Those technologies are
documented conceptually in this assessment and may be discussed as alternatives, but
must not be presented as deployed.

## 13. References

- Splunk Documentation — <https://docs.splunk.com/Documentation>
- Suricata Documentation — <https://docs.suricata.io/>
- Microsoft Learn — Defender for Endpoint and Windows auditing.
- NIST SP 800-92 — Guide to Computer Security Log Management.
- NIST SP 800-61 Rev. 2.
- MITRE ATT&CK — <https://attack.mitre.org/>
- See [`references.md`](references.md).
