# Attack Techniques and MITRE ATT&CK

> **Document status:** Prepared reference material — to be adapted for the Task 01 assessment.
> **Owner:** r06u3-004
> **Related task:** Task 01 — Security Fundamentals Assessment
> **Last updated:** 2026-12-02

## 1. Why techniques matter more than tools

Attack tools change quickly; high-level behaviours are more stable. A SOC that detects
only a known malware hash will miss a recompiled sample. A SOC that detects credential
dumping behaviour can detect multiple tools that perform the same action.

MITRE ATT&CK organizes adversary behaviour into tactics (the goal) and techniques
(how the goal is achieved). It provides a common language for detection engineering,
threat intelligence and coverage assessment.

## 2. Enterprise tactics

| # | Tactic | Goal |
|---|---|---|
| 1 | Reconnaissance | Gather information about the target |
| 2 | Resource Development | Build or acquire infrastructure and capabilities |
| 3 | Initial Access | Enter the target environment |
| 4 | Execution | Run malicious code |
| 5 | Persistence | Maintain access across restarts and credential changes |
| 6 | Privilege Escalation | Obtain higher permissions |
| 7 | Defense Evasion | Avoid detection and analysis |
| 8 | Credential Access | Steal credentials or tokens |
| 9 | Discovery | Learn about the environment |
| 10 | Lateral Movement | Move to other systems |
| 11 | Collection | Gather data of interest |
| 12 | Command and Control | Communicate with compromised systems |
| 13 | Exfiltration | Remove data from the environment |
| 14 | Impact | Disrupt, destroy or manipulate |

Reconnaissance and Resource Development often occur outside the victim's visibility.
SOC detection usually focuses on the remaining tactics, although brand monitoring and
threat intelligence can provide early warning.

## 3. Techniques commonly observed by a SOC

The table below is a starting point, not a complete mapping. Technique identifiers
should be verified against the current ATT&CK version before being used in a report.

| Tactic | Technique | Example observable behaviour |
|---|---|---|
| Initial Access | Phishing (T1566) | Suspicious attachment, credential-harvesting link, new mailbox rule |
| Initial Access | Exploit Public-Facing Application (T1190) | Web exploit traffic, unexpected child process from a service |
| Initial Access | Valid Accounts (T1078) | Successful login from unusual location or device |
| Execution | Command and Scripting Interpreter (T1059) | PowerShell, cmd, bash, Python or WMI execution |
| Execution | User Execution (T1204) | User opens a document or runs a downloaded file |
| Persistence | Scheduled Task/Job (T1053) | New scheduled task or cron entry |
| Persistence | Create or Modify System Process: Windows Service (T1543.003) | New service installation, Event ID 7045 |
| Persistence | Account Creation (T1136) | New local or domain account |
| Privilege Escalation | Exploitation for Privilege Escalation (T1068) | Local exploit, unusual token manipulation |
| Privilege Escalation | Access Token Manipulation (T1134) | Token theft or impersonation |
| Defense Evasion | Obfuscated Files or Information (T1027) | Encoded commands, packed binaries |
| Defense Evasion | Impair Defenses (T1562) | Disabling logging, tampering with security tools |
| Defense Evasion | Indicator Removal (T1070) | Clearing logs, deleting files, timestomping |
| Credential Access | Brute Force (T1110) | Many failed authentications followed by success |
| Credential Access | OS Credential Dumping (T1003) | LSASS access, SAM/NTDS extraction |
| Discovery | System Information Discovery (T1082) | `systeminfo`, `whoami`, host enumeration |
| Discovery | Account Discovery (T1087) | `net user`, `net group`, directory queries |
| Lateral Movement | Remote Services (T1021) | RDP, SMB, WinRM, SSH from unexpected source |
| Lateral Movement | Pass the Hash (T1550.002) | Authentication with NTLM hash rather than password |
| Collection | Data from Local System (T1005) | Bulk file access or staging |
| Collection | Email Collection (T1114) | Mailbox search, export or forwarding rule |
| Command and Control | Application Layer Protocol (T1071) | HTTP/HTTPS/DNS beaconing to uncommon destination |
| Command and Control | Non-Application Layer Protocol (T1095) | Raw TCP/UDP or ICMP tunnelling |
| Exfiltration | Exfiltration Over Web Service (T1567) | Upload to cloud storage or paste site |
| Impact | Data Encrypted for Impact (T1486) | Mass file encryption and ransom note |
| Impact | Inhibit System Recovery (T1490) | Shadow copy deletion, backup destruction |
| Impact | Service Stop (T1489) | Security or business services stopped |

## 4. Attack chain example

A generic intrusion chain, useful for structuring an investigation:

```text
Reconnaissance
  -> Initial Access (phishing, exposed service, valid account)
  -> Execution (script, loader, user-executed file)
  -> Persistence (service, scheduled task, account, startup item)
  -> Privilege Escalation (local exploit, token theft, misconfiguration)
  -> Credential Access (LSASS, browser, configuration files)
  -> Discovery (host, account, network enumeration)
  -> Lateral Movement (RDP, SMB, WinRM)
  -> Collection and Exfiltration
  -> Impact (encryption, destruction, fraud)
```

Real intrusions are not linear. Attackers may repeat, abandon or combine techniques.
The chain is an analytical aid, not a claim that every incident follows every step.

## 5. Living off the land

Living-off-the-land (LOTL) describes abuse of legitimate administrative tools such as
PowerShell, WMI, PsExec, `rundll32`, `regsvr32`, `certutil`, `bitsadmin`, `schtasks`,
`net`, `nltest` and `mshta`.

Detection must consider context: the tool itself is not malicious. Relevant signals
include parent process, command line, user, timing, destination, signed binary proxy
execution and correlation with other suspicious activity.

## 6. Technique mapping for detection

For each detection, document:

- ATT&CK tactic and technique identifier.
- Data source and required telemetry.
- Detection logic and threshold.
- Known false positives.
- Validation method.
- Coverage status: planned, implemented, tested, validated, retired.

The detection catalogue in [`../04-tool-mastery/detection-rules/`](../04-tool-mastery/detection-rules/README.md)
applies this structure to concrete lab scenarios. Task 02 owns the execution
procedures; Task 04 owns the tool-specific logic.

## 7. Coverage assessment

A simple coverage measure:

```text
Detection Coverage = techniques with at least one validated detection
                     / techniques in the defined scope
                     x 100
```

The scope must be defined explicitly. A high percentage against a narrow scope can be
misleading. Coverage should also consider data source availability and detection
fidelity, not only the existence of a rule.

Limitations:

- A rule may exist but never be tested.
- A technique may be detected only under specific conditions.
- ATT&CK mapping is interpretive and may differ between analysts.
- Coverage does not measure business impact or response quality.

See [`../kpi/metrics-definition.md`](../kpi/metrics-definition.md) for the full
definition and measurement methodology.

## 8. References

- MITRE ATT&CK Enterprise Matrix — <https://attack.mitre.org/matrices/enterprise/>
- MITRE ATT&CK data sources — <https://attack.mitre.org/datasources/>
- MITRE D3FEND — <https://d3fend.mitre.org/>
- CISA, MITRE ATT&CK and threat intelligence guidance.
- See [`references.md`](references.md).
