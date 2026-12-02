# Indicators of Compromise and Indicators of Attack

> **Document status:** Prepared reference material — to be adapted for the Task 01 assessment.
> **Owner:** r06u3-004
> **Related task:** Task 01 — Security Fundamentals Assessment
> **Last updated:** 2026-12-02

## 1. Definitions

An **indicator of compromise (IOC)** is an artefact observed in a system or network that
suggests a security incident may have occurred. Examples include file hashes, domains,
IP addresses, registry keys, mutexes and email addresses.

An **indicator of attack (IOA)** describes behaviour or intent rather than a static
artefact. Examples include a process spawning an encoded PowerShell command, a server
making outbound connections to an unusual destination, or a user account authenticating
from two distant locations within minutes.

IOCs are easy to share and automate but are short-lived and easy for attackers to change.
IOAs require more context and telemetry but are more resilient.

## 2. Indicator categories

### 2.1 File indicators

| Indicator | Notes |
|---|---|
| Cryptographic hash (MD5, SHA-1, SHA-256) | SHA-256 preferred; hashes change with any file modification |
| File name and path | Low fidelity; attackers can use legitimate names |
| File size and type | Useful for triage, not sufficient alone |
| Digital signature | Unsigned or invalidly signed binaries are suspicious; stolen certificates exist |
| Import hash (imphash) | Groups similar PE files; can be evaded |
| Fuzzy hash (ssdeep, TLSH) | Similarity matching; useful for malware families |

### 2.2 Network indicators

| Indicator | Notes |
|---|---|
| IP address | Shared hosting and CDNs reduce reliability; can be reassigned |
| Domain name | DGA and compromised legitimate domains complicate blocking |
| URL | Full URL may reveal campaign-specific paths |
| URI pattern | More stable than a single URL |
| TLS certificate | Self-signed, mismatched or recently issued certificates can be suspicious |
| JA3/JA3S fingerprint | TLS client/server fingerprint; affected by library and configuration changes |
| DNS query pattern | Beaconing, DGA, tunnelling and rare domains |
| User-Agent | Anomalous or hard-coded user agents |
| Port and protocol | Non-standard ports or protocols on standard ports |

### 2.3 Host indicators

| Indicator | Notes |
|---|---|
| Registry key or value | Persistence, configuration or defence evasion |
| Scheduled task | Name, action, trigger and author |
| Service | Binary path, account, start type |
| Mutex | Malware family artefact; may be unique per sample |
| Named pipe | Inter-process communication used by some tooling |
| WMI subscription | Fileless persistence |
| Driver | Vulnerable or malicious driver |
| Account | New, renamed, enabled or privileged account |
| Log entry | Authentication, process, service or policy event |

### 2.4 Email indicators

Sender address, reply-to address, originating IP, subject pattern, attachment hash,
URL, message ID and header anomalies. Display names and addresses are easily spoofed.

### 2.5 Behavioural indicators

- Unusual parent-child process relationships.
- Credential dumping tool access to LSASS.
- Mass file modification or renaming.
- Shadow copy deletion.
- Security tool or log service stopped.
- Persistence created shortly after initial access.
- Large outbound transfer at an unusual time.
- Authentication from an unusual location or device.
- New MFA method or mailbox forwarding rule.

## 3. Indicator quality and the Pyramid of Pain

The Pyramid of Pain, introduced by David Bianco, ranks indicator types by the difficulty
they cause an adversary when blocked:

```text
                 TTPs        (highest value, hardest to change)
              Tools
           Network/Host artefacts
        Domain names
     IP addresses
File hashes                    (lowest value, easiest to change)
```

The model is conceptual, not a precise measurement. Its practical lesson is that
detection should prioritize behaviour and technique over atomic indicators.

## 4. Indicator lifecycle

1. **Collection** — from incidents, threat intelligence, malware analysis, hunting.
2. **Validation** — confirm the indicator is related to malicious activity and not a
   benign shared component.
3. **Enrichment** — add context: first seen, last seen, confidence, campaign, source.
4. **Deployment** — SIEM lookup, EDR, firewall, proxy, DNS sinkhole.
5. **Monitoring** — measure hits, false positives and operational impact.
6. **Review and expiry** — remove stale or low-value indicators.

Indicators without confidence, source and expiry date become technical debt.

## 5. Using indicators in a SOC

### 5.1 Search, do not only block

A hit on an IOC is a lead, not a conclusion. A domain may be shared, an IP may be a
CDN, and a hash may match a legitimate installer. Analysts must validate context.

### 5.2 Correlate multiple indicators

A single rare domain is weak evidence. A rare domain contacted by a newly created
process, followed by credential access and lateral movement, is a strong pattern.

### 5.3 Avoid indicator-only detection

IOC-only detection fails against new infrastructure and modified malware. Combine
atomic indicators with behavioural analytics and baseline deviation.

### 5.4 Protect intelligence sources

Some indicators are confidential. Do not publish sensitive campaign data, victim
information or proprietary intelligence in a public repository.

## 6. IOC record template

| Field | Description |
|---|---|
| Indicator ID | Unique identifier, for example `IOC-2026-0001` |
| Type | Hash, domain, IP, URL, registry, file path, behaviour |
| Value | The indicator itself, defanged where appropriate |
| First seen | Date and time with time zone |
| Last seen | Date and time with time zone |
| Source | Report, sensor, intelligence feed, analyst |
| Confidence | Low, medium, high, with rationale |
| Related incident | Incident or case identifier |
| Related ATT&CK technique | Technique ID if known |
| Action taken | Monitor, block, hunt, no action |
| Expiry or review date | Date |
| Notes | Context and limitations |

## 7. Defanging indicators

When publishing indicators in documentation or email, defang them to prevent accidental
clicks:

```text
example[.]com
hxxps://example[.]com/path
192[.]0[.]2[.]1
```

Hashes do not require defanging. Defanging is a safety measure, not a security control.

## 8. Common mistakes

- Treating an IOC hit as proof of compromise.
- Blocking shared infrastructure and causing business disruption.
- Sharing indicators without confidence or source.
- Keeping expired indicators active indefinitely.
- Ignoring internal indicators such as unusual account or host behaviour.
- Publishing victim data or sensitive intelligence.
- Failing to document the action taken on an indicator.

## 9. References

- MITRE ATT&CK — <https://attack.mitre.org/>
- CISA, Known Exploited Vulnerabilities and advisories.
- NIST SP 800-61 Rev. 2.
- David J. Bianco, "The Pyramid of Pain" (conceptual model).
- See [`references.md`](references.md).
