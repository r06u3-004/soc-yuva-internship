# SOC Tools Overview

> **Document status:** Prepared reference — selection rationale for the lab.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Selection principles

Tools were selected for the lab because they:

- Cover the main telemetry domains: endpoint, identity, operating system and network.
- Are widely used in SOC environments and documentable from official sources.
- Can run in an isolated virtual lab.
- Produce data that can be correlated in a SIEM.
- Support reproducible, benign test scenarios.

The selection is not a claim that these tools are sufficient for every SOC. It is a
practical baseline for the internship.

## 2. Tool summary

| Tool | Category | Primary purpose | Main data | Strength | Limitation |
|---|---|---|---|---|---|
| Splunk Enterprise | SIEM | Centralize, search, correlate and alert | Logs and events from many sources | Flexible search and correlation | Licence limits, tuning effort |
| Sysmon | Endpoint telemetry | Detailed Windows process, network, file and registry events | Windows event channel | Deep endpoint visibility with low overhead | Configuration-dependent, Windows-only |
| Windows Event Logs | Native auditing | Authentication, account, process and policy events | Security, System, PowerShell channels | Built-in, authoritative for Windows activity | Audit policy must be enabled, noisy |
| Suricata | Network IDS/IPS | Detect network threats and record protocol metadata | Packets, flows, EVE JSON | Protocol awareness and signatures | Encryption limits payload visibility |

## 3. How the tools complement each other

```text
Windows Event Logs  ->  identity and policy context
Sysmon              ->  process, file and network detail
Suricata            ->  network behaviour and protocol metadata
Splunk              ->  correlation, search, alerting and reporting
```

Example correlation:

- Windows 4625 shows failed authentication.
- Sysmon shows the process that generated the authentication attempt.
- Suricata shows the network connection to the target.
- Splunk correlates the three sources by host, user and time.

No single source proves an incident. Correlation and context do.

## 4. Alternatives considered

| Need | Selected | Alternatives | Reason for selection |
|---|---|---|---|
| SIEM | Splunk Enterprise | Elastic Stack, Wazuh, Microsoft Sentinel | Documented SPL, free lab licence, common SOC skill |
| Endpoint telemetry | Sysmon | EDR trial, Windows audit only | Free, detailed, well-documented event schema |
| Network IDS | Suricata | Zeek, Snort | EVE JSON, rule support, active community |
| Windows logs | Native auditing | Third-party agent | Authoritative source, no extra licence |

Alternatives are not inferior. They were not selected because the lab needs a small,
documentable toolset, not because of a universal ranking.

## 5. Data flow and ownership

| Data | Producer | Collector | Consumer |
|---|---|---|---|
| Security events | Windows | Universal Forwarder | Splunk |
| Sysmon events | Sysmon | Universal Forwarder | Splunk |
| PowerShell events | Windows | Universal Forwarder | Splunk |
| Network alerts and flows | Suricata | File monitor | Splunk |
| Detection results | Splunk | Analyst | Investigation and KPI records |

## 6. Tool documentation standard

Each tool document covers:

1. Purpose.
2. Architecture.
3. Installation or configuration.
4. Data sources.
5. Monitoring capabilities.
6. Analysis examples.
7. Detection use cases.
8. Limitations.
9. Evidence to collect.
10. References.

This structure is applied consistently so the Task 04 report can be assembled from the
repository without inventing content.

## 7. Licensing and legal considerations

- Splunk Enterprise free licence has a daily ingestion limit; verify current terms.
- Sysmon is part of Microsoft Sysinternals; review the current licence terms.
- Suricata is open source; rule sets may have their own licences.
- Windows audit policy must comply with organizational privacy and monitoring rules.
- Do not use unlicensed or pirated tools in the lab.
- Record the source and licence of every tool and rule set.

## 8. References

- Splunk Documentation — <https://docs.splunk.com/Documentation>
- Sysmon — <https://learn.microsoft.com/sysinternals/downloads/sysmon>
- Suricata — <https://docs.suricata.io/>
- Microsoft Windows security auditing —
  <https://learn.microsoft.com/windows/security/threat-protection/auditing/>
