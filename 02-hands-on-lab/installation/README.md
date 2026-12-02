# Lab Installation

> **Document status:** Procedures prepared — not executed in this repository.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Purpose

This directory contains the build procedures for the isolated SOC lab. The procedures
are written to be reproducible and to produce evidence at each verification point.

Tool-specific concepts, data sources and analysis examples are documented in
[`../../04-tool-mastery/`](../../04-tool-mastery/README.md). This directory focuses on
installation and lab integration.

## 2. Prerequisites

- Hypervisor installed and working.
- Enough CPU, RAM and disk for three VMs.
- Operating system installation media for Windows, Ubuntu Server and Kali Linux.
- Administrative access to the lab VMs.
- A password manager or offline notes for lab credentials.
- A snapshot strategy.
- No connection to production systems.

## 3. Installation order

| Step | Procedure | Verification |
|---|---|---|
| 1 | Create host-only network and VMs | VMs obtain lab addresses and cannot reach production |
| 2 | Install and patch operating systems | OS version recorded; snapshots taken |
| 3 | Configure time synchronization | `w32tm /query /status` and `timedatectl` agree |
| 4 | Install Splunk Enterprise | Web interface reachable; licence accepted |
| 5 | Configure Splunk receiving and indexes | Port 9997 listening; test event searchable |
| 6 | Install Sysmon and apply configuration | Sysmon service running; Event ID 1 visible |
| 7 | Enable Windows audit policy and PowerShell logging | 4625 and 4104 events generated |
| 8 | Install Suricata and configure capture | `eve.json` written; test alert visible |
| 9 | Configure Splunk inputs for all sources | Events searchable by index and sourcetype |
| 10 | Baseline and dashboard | Normal activity visible; no unexplained alerts |

## 4. Procedure index

| Procedure | File |
|---|---|
| Splunk Enterprise installation and receiving configuration | [`splunk-enterprise.md`](splunk-enterprise.md) |
| Sysmon installation and configuration | [`sysmon.md`](sysmon.md) |
| Windows audit policy and PowerShell logging | [`windows-audit-policy.md`](windows-audit-policy.md) |
| Suricata installation and EVE JSON output | [`suricata.md`](suricata.md) |

## 5. Evidence to capture

For each installation step:

- Version and installation source.
- Configuration file or command used.
- Verification command and output.
- Screenshot with a descriptive name.
- Any deviation from the procedure.
- Snapshot name after successful installation.

Suggested evidence names:

```text
TASK-02-splunk-install.png
TASK-02-splunk-ingestion.png
TASK-02-sysmon-config.png
TASK-02-audit-policy.png
TASK-02-suricata-interface.png
TASK-02-log-collection.png
```

Register each item in [`../../evidence/task-02/`](../../evidence/task-02/README.md).

## 6. Change control

Record any deviation from these procedures in the environment record or in the
investigation notes. A lab that differs from its documentation produces unreliable
results and cannot be reproduced.

## 7. Safety

- Keep the lab network isolated.
- Do not install tools on production hosts.
- Do not use real credentials.
- Disable shared folders and clipboard sharing during tests.
- Take snapshots before installing or changing security tools.
- Restore snapshots after destructive or high-impact scenarios.

## 8. Completion checklist

- [ ] Splunk web interface accessible and licensed.
- [ ] Splunk receiving port configured.
- [ ] Indexes created and documented.
- [ ] Sysmon installed with a recorded configuration.
- [ ] Windows audit policy and PowerShell logging enabled.
- [ ] Suricata capturing on the lab interface.
- [ ] All sources searchable in Splunk.
- [ ] Time synchronization verified.
- [ ] Installation evidence registered.
- [ ] Snapshots recorded.
