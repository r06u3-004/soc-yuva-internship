# Lab Environment Specification

> **Document status:** Planned baseline — values marked `<...>` must be recorded after the lab is built.
> **Owner:** r06u3-004
> **Related task:** Task 02 — Hands-On Lab Implementation
> **Last updated:** 2026-12-02

## 1. Host platform

| Item | Planned value | Actual value |
|---|---|---|
| Host operating system | Windows 10/11 or Linux | `<record>` |
| CPU | 4 physical cores or more recommended | `<record>` |
| RAM | 16 GB or more recommended | `<record>` |
| Free disk | 100 GB or more recommended | `<record>` |
| Hypervisor | VirtualBox or VMware Workstation | `<record>` |
| Hypervisor version | Current stable release | `<record>` |
| Host firewall | Enabled; lab network restricted | `<record>` |

## 2. Virtual machines

| VM | Role | Planned OS | vCPU | RAM | Disk | IP | Actual |
|---|---|---|---|---|---|---|---|
| `soc-win01` | Windows endpoint | Windows 10/11 | 2 | 4 GB | 60 GB | 192.168.56.20 | `<record>` |
| `soc-lin01` | SIEM / sensor | Ubuntu Server LTS | 2 | 4 GB | 80 GB | 192.168.56.30 | `<record>` |
| `soc-kali01` | Test traffic source | Kali Linux | 2 | 2 GB | 40 GB | 192.168.56.10 | `<record>` |

Resource values are starting points. Adjust to host capacity and record the actual
allocation. Do not overcommit memory; a slow SIEM produces misleading timings.

## 3. Network configuration

| Item | Planned value | Actual value |
|---|---|---|
| Lab network type | Host-only or internal | `<record>` |
| Subnet | 192.168.56.0/24 | `<record>` |
| Gateway | None during tests | `<record>` |
| DNS | Local / none during tests | `<record>` |
| Internet access | Disabled during scenarios | `<record>` |
| NTP source | Host or internal server | `<record>` |
| Time zone | UTC for analysis | `<record>` |

## 4. Software inventory

| Software | Version | Installation host | Purpose |
|---|---|---|---|
| Splunk Enterprise | `<record>` | `soc-lin01` | SIEM |
| Splunk Universal Forwarder | `<record>` | `soc-win01` (optional) | Windows event forwarding |
| Sysmon | `<record>` | `soc-win01` | Endpoint telemetry |
| Sysmon configuration | `<record source and date>` | `soc-win01` | Event selection |
| Suricata | `<record>` | `soc-lin01` | Network IDS |
| Suricata rule set | `<record>` | `soc-lin01` | Detection signatures |
| PowerShell | `<record>` | `soc-win01` | Script block and module logging |
| Web browser / test tools | `<record>` | Various | Benign test actions |

Record the exact version and download source. Avoid "latest" in the final report.

## 5. Windows audit policy

| Policy | Setting | Purpose |
|---|---|---|
| Audit Logon | Success and Failure | 4624, 4625, 4634, 4647 |
| Audit Account Management | Success and Failure | 4720, 4726, 4728, 4732, 4756 |
| Audit Process Creation | Success | 4688, command line inclusion |
| Audit Policy Change | Success and Failure | 4719, 4739 |
| Audit System Integrity | Success and Failure | 4616, 1102 |
| PowerShell Script Block Logging | Enabled | 4104 |
| PowerShell Module Logging | Enabled if required | 4103 |
| Sysmon operational channel | Enabled | Sysmon events |

Verify with:

```powershell
auditpol /get /category:*
```

Record the output as evidence if the report requires it.

## 6. Splunk configuration

| Item | Value |
|---|---|
| Web port | 8000 (default) |
| Management port | 8089 (default) |
| Receiving port | 9997 |
| Index for Windows | `wineventlog` or `<record>` |
| Index for Sysmon | `sysmon` or `<record>` |
| Index for Suricata | `suricata` or `<record>` |
| Licence | Free licence, `<record daily limit>` |
| Retention | `<record>` |
| Time zone display | UTC for analysis |

Index names are a design choice. Record the actual names and use them consistently in
queries and documentation.

## 7. Suricata configuration

| Item | Value |
|---|---|
| Capture interface | `<record>` |
| Mode | IDS (passive) |
| Output | `eve.json` |
| Rule path | `<record>` |
| HOME_NET | `192.168.56.0/24` |
| EXTERNAL_NET | `!$HOME_NET` or as configured |
| Update method | `suricata-update` (when internet is enabled) |

## 8. Test accounts

| Account | Type | Purpose | Password storage |
|---|---|---|---|
| `soclab-user` | Local standard user | Benign user activity | Not committed; stored in a password manager |
| `soclab-target` | Local standard user | Failed logon and spraying target | Not committed |
| `soclab-admin-test` | Local administrator test account | Privilege change scenario | Not committed |

Never commit passwords, NTLM hashes or API tokens. Use a password manager or an
offline lab notes file excluded by `.gitignore`.

## 9. Baseline snapshot plan

| Snapshot | When | Purpose |
|---|---|---|
| `clean-os` | After OS installation and updates | Roll back to a clean system |
| `tools-installed` | After Splunk, Sysmon and Suricata are installed | Preserve a working tool baseline |
| `pre-ts-00X` | Before each test scenario | Restore after the scenario |
| `post-lab` | After all tests and cleanup | Preserve the final lab state |

Record snapshot names and dates in the report.

## 10. Verification checklist

- [ ] All VMs start and communicate on the lab network.
- [ ] Internet access is disabled during tests.
- [ ] Time is synchronized across VMs.
- [ ] Windows audit policy is applied and verified.
- [ ] Sysmon service is running and events are visible.
- [ ] Splunk receives Windows Security, System, PowerShell and Sysmon events.
- [ ] Suricata produces `eve.json` and Splunk ingests it.
- [ ] Test accounts exist and are documented.
- [ ] Snapshots are available.
- [ ] Evidence folder and naming convention are ready.

## 11. Actual environment record

Complete this section only after the lab is built.

| Field | Value |
|---|---|
| Build date | `<record>` |
| Built by | `<record>` |
| Host platform | `<record>` |
| Hypervisor version | `<record>` |
| Splunk version | `<record>` |
| Sysmon version and config | `<record>` |
| Suricata version and ruleset | `<record>` |
| Known deviations from plan | `<record>` |
| Related evidence IDs | `<record>` |
