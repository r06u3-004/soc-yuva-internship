# Lab Architecture

> **Document status:** Planned architecture — not deployed.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Design goals

- Isolate all test activity from production and public networks.
- Collect endpoint, identity, operating system and network telemetry.
- Demonstrate detection, triage, investigation and evidence handling.
- Keep the design small enough to document and reproduce.
- Make every test reversible through snapshots.

## 2. Logical architecture

```mermaid
flowchart LR
    subgraph LAB["Isolated lab network (host-only / internal)"]
        KALI["Attacker simulator<br/>Kali Linux<br/>192.168.56.10"]
        WIN["Windows endpoint<br/>Windows 10/11<br/>192.168.56.20"]
        LIN["Linux server<br/>Ubuntu Server<br/>192.168.56.30"]
        SPL["Splunk Enterprise<br/>indexer + search head"]
        SUR["Suricata IDS<br/>EVE JSON"]
        FS["Evidence store<br/>screenshots, exports, notes"]
    end

    WIN -->|"Splunk Universal Forwarder<br/>Windows Event Logs + Sysmon"| SPL
    LIN -->|"Splunk forwarder / monitoring input<br/>Suricata EVE JSON + system logs"| SPL
    KALI -->|"Benign test traffic only"| WIN
    KALI -->|"Benign test traffic only"| LIN
    WIN -->|"Mirrored / span traffic"| SUR
    LIN -->|"Mirrored / span traffic"| SUR
    SUR -->|"Alerts and flow records"| SPL
    SPL --> FS
```

Addresses are placeholders. Record the actual addresses and versions in
[`environment.md`](environment.md) after the lab is built.

## 3. Component responsibilities

| Component | Responsibility | Telemetry produced |
|---|---|---|
| Windows endpoint | Target for endpoint and authentication scenarios | Security, System, PowerShell logs; Sysmon |
| Linux server | SIEM host, log receiver, network sensor | Splunk internal logs, Suricata EVE JSON, auth logs |
| Kali Linux | Benign traffic and authentication simulation | Limited; test actions are logged on the target |
| Splunk Enterprise | Central collection, search, correlation, dashboards | Internal ingestion and search telemetry |
| Suricata | Network intrusion detection | `eve.json` alerts, flows, DNS, HTTP, TLS metadata |
| Evidence store | Screenshots, exports and notes | Not a telemetry source |

## 4. Network zones and isolation

| Zone | Purpose | Connectivity |
|---|---|---|
| Host-only / internal lab network | All lab VMs | No route to production; internet disabled during tests |
| Management access | Local console or host-only remote administration | Restricted to the lab host |
| Optional NAT | Package installation and updates only | Enabled temporarily, then disabled |

Rules:

- Never bridge the lab network directly to a production LAN.
- Disable shared folders and clipboard sharing during malicious-adjacent tests.
- Do not attach real credentials, email accounts or cloud tokens to lab VMs.
- Record any temporary internet access and disable it before executing scenarios.

## 5. Data flow

```text
Windows event channels + Sysmon
        |
        v
Splunk Universal Forwarder  --->  Splunk indexer (port 9997)
                                      |
Suricata eve.json  ------------------>|
                                      v
                              Search, correlation, alerts
                                      |
                                      v
                         Investigation and evidence capture
```

### 5.1 Endpoint path

1. Windows writes events to Security, System, PowerShell and Sysmon channels.
2. The Universal Forwarder monitors `WinEventLog://Security`, `WinEventLog://System`,
   `WinEventLog://Microsoft-Windows-Sysmon/Operational` and PowerShell channels.
3. Events are forwarded to Splunk over TCP 9997.
4. Splunk extracts fields and indexes the events.

### 5.2 Network path

1. Suricata captures traffic on the lab interface.
2. Alerts and protocol metadata are written to `eve.json`.
3. A Splunk input monitors the file and indexes JSON events.
4. Analysts correlate Suricata flows with Sysmon network events and authentication logs.

## 6. Trust boundaries

| Boundary | Consideration |
|---|---|
| Lab host to lab VMs | Host must not be reachable from the lab network beyond required services |
| Lab VMs to internet | Disabled during tests; enabled only for controlled updates |
| Splunk users to SIEM | Separate administrative and analyst accounts; least privilege |
| Evidence store to repository | Only approved, sanitized artefacts are committed |
| Test accounts to real identity | Lab accounts must be local and dedicated |

## 7. Capacity considerations

The free Splunk Enterprise licence limits daily ingestion. For the lab:

- Ingest only required channels and event IDs where possible.
- Avoid verbose debug logging.
- Monitor licence usage before and during tests.
- Keep retention short enough for the lab but long enough for investigation.
- Export important evidence before deleting data.

The lab is not a performance benchmark. Do not generalize lab throughput to production.

## 8. Failure and recovery

| Failure | Detection | Recovery |
|---|---|---|
| Forwarder stopped | Missing host data in Splunk | Restart service, verify inputs |
| Sysmon service stopped | Absence of Sysmon events | Restart service, check configuration |
| Suricata interface down | No network events | Restore interface, validate configuration |
| Splunk licence exceeded | Ingestion warnings | Reduce inputs, clean lab data |
| Clock drift | Inconsistent event order | Configure NTP, verify time |
| VM compromised beyond scope | Unexpected outbound traffic | Isolate VM, restore snapshot |

## 9. Architecture decisions to record

When the lab is built, record:

- Hypervisor and version.
- VM operating system versions and patch level.
- CPU, memory and disk allocation.
- Network mode and addresses.
- Splunk version and licence type.
- Sysmon version and configuration source.
- Suricata version, interface and rule set.
- Time synchronization source.
- Snapshot names and dates.

Use the tables in [`environment.md`](environment.md).

## 10. What this architecture does not include

- Production EDR, IPS or SOAR.
- Real malware execution.
- Internet-facing services.
- Multi-site or cloud infrastructure.
- High availability or disaster recovery.
- Regulatory production data.

These exclusions are deliberate and should be stated in the Task 02 report.
