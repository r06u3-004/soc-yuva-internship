# Suricata

> **Document status:** Prepared reference — not installed or validated in this repository.
> **Owner:** r06u3-004
> **Related task:** Task 04 — Security Tool Mastery Project
> **Last updated:** 2026-12-02

## 1. Purpose

Suricata is an open-source network intrusion detection and prevention system. In the lab
it is used in passive IDS mode to inspect network traffic, generate alerts and produce
protocol metadata in EVE JSON for correlation in Splunk.

## 2. Architecture

```text
Network interface (mirror / span / inline)
        |
        v
Capture engine (AF_PACKET, PCAP, etc.)
        |
        v
Decode -> Stream -> Protocol parsers -> Detection engine
        |
        v
Outputs: eve.json, fast.log, stats
        |
        v
Splunk ingestion and analysis
```

### 2.1 Modes

| Mode | Description | Lab use |
|---|---|---|
| IDS | Passive inspection, alerts only | Primary |
| IPS | Inline inspection and blocking | Not used |
| PCAP | Offline analysis of a capture file | Possible for replay |

### 2.2 Components

| Component | Function |
|---|---|
| Capture engine | Reads packets from an interface or file |
| Decoders | Parse link, network and transport layers |
| Stream engine | Reassembles TCP streams |
| Application parsers | Extract HTTP, DNS, TLS, SMB and other metadata |
| Detection engine | Applies signatures and protocol rules |
| Outputs | Write alerts and metadata |
| Rule management | `suricata-update` and local rules |

## 3. Installation and configuration

The lab procedure is in
[`../../02-hands-on-lab/installation/suricata.md`](../../02-hands-on-lab/installation/suricata.md).

Document:

- Version and build options.
- Capture interface and mode.
- HOME_NET and EXTERNAL_NET.
- Rule sources and versions.
- EVE JSON output types.
- Performance settings and drop counters.
- Any local rules.

## 4. Data sources

| Data | Description |
|---|---|
| Raw packets | Captured from the monitored interface |
| Flow records | Source, destination, bytes, timestamps |
| Protocol metadata | HTTP, DNS, TLS, SMB, FTP and others |
| Alerts | Signature matches and anomalies |
| Stats | Capture and engine performance |

EVE JSON is the primary output for SIEM integration.

## 5. Monitoring capabilities

- Signature-based detection of known threats.
- Protocol parsing and anomaly detection.
- Network flow visibility.
- DNS, HTTP and TLS metadata.
- File extraction, if enabled.
- Alert severity and classification.
- Performance and drop monitoring.

## 6. Analysis examples

### 6.1 Alerts by signature

```spl
index=suricata event_type=alert earliest=-24h
| stats count by alert.signature, alert.severity
| sort - count
```

### 6.2 Flows to a specific host

```spl
index=suricata event_type=flow dest_ip=<ip> earliest=-24h
| stats sum(flow.bytes_toserver) as out_bytes sum(flow.bytes_toclient) as in_bytes by src_ip, dest_port
```

### 6.3 DNS queries observed

```spl
index=suricata event_type=dns earliest=-24h
| stats count by dns.rrname
| sort - count
| head 100
```

### 6.4 HTTP user agents

```spl
index=suricata event_type=http earliest=-24h
| stats count by http.http_user_agent
| sort - count
```

Field names depend on the Suricata version and Splunk parsing. Confirm with a sample
event.

## 7. Detection use cases

| Use case | Approach | Detection |
|---|---|---|
| Suspicious outbound port | Flow or signature | DET-006 |
| Known exploit attempt | Signature | Rule set dependent |
| Suspicious user agent | HTTP signature | Lab rule example |
| DNS test domain | DNS signature | Lab rule example |
| Large outbound transfer | Flow volume baseline | Analytical |
| Protocol anomaly | Parser and rule logic | Rule set dependent |

## 8. Limitations

- Encrypted traffic limits payload inspection.
- Signature rules miss novel or obfuscated activity.
- High traffic volume can cause packet loss.
- Placement determines visibility.
- False positives require tuning.
- Rule sets can be large and may affect performance.
- IDS does not block; IPS adds availability risk.
- EVE metadata is not a substitute for full packet capture.

## 9. Evidence to collect

- Suricata version and build information.
- Interface and HOME_NET configuration.
- Rule set source and update date.
- `suricata -T` validation output.
- Sample alert and flow in `eve.json`.
- Splunk search showing the events.
- Drop and performance statistics.

## 10. References

- Suricata documentation:
  <https://docs.suricata.io/>
- Rule format:
  <https://docs.suricata.io/en/latest/rules/intro.html>
- EVE JSON output:
  <https://docs.suricata.io/en/latest/output/eve/eve-json-output.html>
- Suricata update:
  <https://suricata-update.readthedocs.io/>
- Emerging Threats rules:
  <https://rules.emergingthreats.net/>
