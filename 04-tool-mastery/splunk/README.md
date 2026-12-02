# Splunk Enterprise

> **Document status:** Prepared reference — not installed or validated in this repository.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Purpose

Splunk Enterprise is the SIEM used in the lab to collect, index, search, correlate and
alert on security telemetry from Windows endpoints and the Suricata sensor.

It supports:

- Centralized log collection.
- Ad hoc search with SPL.
- Saved searches and scheduled alerts.
- Dashboards and reports.
- Lookups and field enrichment.
- Role-based access control.

## 2. Architecture

```text
Data sources (Windows, Sysmon, Suricata)
        |
        v
Forwarders / file monitors
        |
        v
Indexer (parsing, indexing, storage)
        |
        v
Search head (SPL, dashboards, alerts)
        |
        v
Analyst workflow and evidence
```

In a small lab, one Splunk instance can perform indexing and search. In production,
these roles are often separated for scale and availability.

### 2.1 Components

| Component | Function |
|---|---|
| Forwarder | Collects and sends data |
| Indexer | Parses, indexes and stores events |
| Search head | Runs searches, dashboards and alerts |
| Deployment server | Manages forwarder configuration at scale |
| Licence manager | Tracks ingestion volume |
| KV store | Stores lookups and app state |

## 3. Installation and configuration

The lab installation procedure is in
[`../../02-hands-on-lab/installation/splunk-enterprise.md`](../../02-hands-on-lab/installation/splunk-enterprise.md).

Configuration topics to document with actual values:

- Version and licence.
- Index names and retention.
- Receiving port.
- Data inputs and sourcetypes.
- Field extraction and add-ons.
- User roles.
- Time zone.
- Alert actions.

## 4. Data sources

| Source | Sourcetype | Index | Purpose |
|---|---|---|---|
| Windows Security | `WinEventLog:Security` | `wineventlog` | Authentication, accounts, policy |
| Windows System | `WinEventLog:System` | `wineventlog` | Services and system events |
| PowerShell Operational | `WinEventLog:PowerShell` | `wineventlog` | Script block and module logging |
| Sysmon Operational | `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational` | `sysmon` | Endpoint telemetry |
| Suricata EVE | `suricata` | `suricata` | Network alerts and flows |

Sourcetype names must be confirmed against the installed add-ons. See
[`data-sources.md`](data-sources.md).

## 5. Monitoring capabilities

- Real-time and historical search.
- Threshold, trend and correlation searches.
- Scheduled alerts with throttling.
- Dashboards for authentication, endpoint and network activity.
- Lookups for asset and identity context.
- Data model acceleration for common security datasets.
- Ingestion health monitoring.

## 6. Analysis examples

### 6.1 Authentication summary

```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4625
| stats count by TargetUserName, IpAddress
| sort - count
```

### 6.2 Process activity for one host

```spl
index=sysmon EventCode=1 host=<hostname>
| table _time User ParentImage Image CommandLine
| sort _time
```

### 6.3 Network destinations

```spl
index=sysmon EventCode=3
| stats count by Image, DestinationIp, DestinationPort
| sort - count
```

### 6.4 Suricata alert summary

```spl
index=suricata event_type=alert
| stats count by alert.signature, src_ip, dest_ip
| sort - count
```

These examples assume the documented field names. Validate them against actual events.

## 7. Detection use cases

| Use case | Detection |
|---|---|
| Failed authentication burst | DET-001 |
| Password spraying | DET-002 |
| Encoded PowerShell | DET-003 |
| WMI or Office process lineage | DET-004 |
| Account creation and privilege change | DET-005 |
| Outbound connection on unusual port | DET-006 |
| Mass file creation with suspicious extension | DET-007 |

See [`../detection-rules/`](../detection-rules/README.md).

## 8. Limitations

- Free licence ingestion limits can force data reduction.
- Poorly parsed events produce unreliable fields and detections.
- Correlation depends on accurate time synchronization.
- SIEM retention may be shorter than the investigation window.
- Search performance depends on data volume and query design.
- SIEM does not replace endpoint or network forensic tools.
- Alerts require tuning and ownership.

## 9. Evidence to collect

- Splunk version and licence status.
- Data input configuration.
- Search showing each source.
- Saved search or alert configuration.
- Alert result and timestamp.
- Dashboard screenshot.
- Ingestion health check.
- Any parsing or field extraction issue.

## 10. References

- Splunk Enterprise documentation:
  <https://docs.splunk.com/Documentation/Splunk>
- Splunk Search Processing Language:
  <https://docs.splunk.com/Documentation/Splunk/latest/SearchReference>
- Splunk alerting:
  <https://docs.splunk.com/Documentation/Splunk/latest/Alert>
- Splunk Add-on for Microsoft Windows:
  <https://splunkbase.splunk.com/app/742>
- Splunk Add-on for Suricata:
  <https://splunkbase.splunk.com/> (search for the current Suricata add-on)
