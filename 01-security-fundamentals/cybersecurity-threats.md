# Cybersecurity Threats

> **Document status:** Prepared reference material — to be adapted for the Task 01 assessment.
> **Owner:** r06u3-004
> **Related task:** Task 01 — Security Fundamentals Assessment
> **Last updated:** 2026-12-02

## 1. Threat, vulnerability, risk and exposure

| Term | Definition |
|---|---|
| Threat | A potential cause of an unwanted security event; may be intentional, accidental or environmental |
| Threat actor | An individual or group with the capability and intent to exploit a target |
| Vulnerability | A weakness in a system, process or control that can be exploited |
| Exploit | A technique, code or action that takes advantage of a vulnerability |
| Exposure | The condition of being reachable or susceptible to a threat |
| Risk | The combination of likelihood and impact of a threat exploiting a vulnerability |
| Control | A safeguard that prevents, detects, corrects or compensates for risk |

Risk is not equivalent to a vulnerability score. A critical vulnerability on an isolated,
decommissioned system may represent lower operational risk than a medium vulnerability
on an internet-facing identity provider.

## 2. Threat actor categories

| Category | Motivation | Typical capability | Common activity |
|---|---|---|---|
| Opportunistic criminal | Financial | Variable, commoditized tooling | Phishing, ransomware, credential theft, fraud |
| Organized crime | Financial | High, specialized | Ransomware operations, data theft, extortion, money laundering |
| Nation-state | Espionage, disruption, influence | Very high, long-term | Supply chain compromise, zero-days, persistent access |
| Hacktivist | Ideological | Variable | Defacement, denial of service, data leaks |
| Insider | Financial, grievance, negligence | Authorized access | Data theft, sabotage, policy violation, accidental exposure |
| Script kiddie / low-skill | Notoriety | Low | Scanning, use of public exploits and tools |
| Competitor | Commercial advantage | Variable | Espionage, data theft |
| Unintentional actor | None | Not applicable | Misconfiguration, lost device, wrong recipient, shadow IT |

Threat actor attribution is difficult and should be treated as an intelligence judgement,
not a technical certainty. Analysts should describe behaviour and impact before naming
a group.

## 3. Common threat categories

### 3.1 Phishing and social engineering

Phishing uses deceptive messages to induce credential disclosure, malware execution or
unauthorized actions. Variants include spear phishing, whaling, business email compromise
(BEC), smishing, vishing and adversary-in-the-middle phishing that bypasses MFA.

Observable signs include lookalike domains, mismatched display names, urgent language,
unusual attachment types, credential-harvesting links, and mailbox rules created after
compromise.

### 3.2 Malware

| Type | Behaviour |
|---|---|
| Trojan | Masquerades as legitimate software to gain execution |
| Ransomware | Encrypts or steals data and demands payment |
| Infostealer | Collects credentials, cookies, cryptocurrency wallets and system data |
| Loader / dropper | Delivers additional payloads |
| Backdoor / remote access trojan | Provides persistent remote control |
| Rootkit / bootkit | Hides presence and persists at low system layers |
| Worm | Self-propagates across systems |
| Spyware | Covertly collects user or system information |
| Cryptominer | Consumes resources for cryptocurrency mining |
| Wiper | Destroys data or systems, often for disruption |

### 3.3 Ransomware and extortion

Modern ransomware operations frequently combine encryption with data theft and
double extortion. Initial access is often gained through exposed remote access,
phishing, stolen credentials or vulnerable edge devices. Operations may include
disabling backups, deleting shadow copies, lateral movement and data exfiltration
before encryption.

### 3.4 Business email compromise

BEC targets people and processes rather than infrastructure. Techniques include
mailbox takeover, invoice fraud, payment redirection, thread hijacking and impersonation
of executives or suppliers. Detection relies on identity, mail flow and financial process
controls, not only malware signatures.

### 3.5 Credential theft and account takeover

Credential theft may occur through phishing, infostealers, password spraying, brute
force, credential dumping, session token theft or reuse of leaked passwords. Account
takeover is often stealthier than malware and can be detected through anomalous
authentication, impossible travel, new MFA devices, mailbox rule changes and unusual
resource access.

### 3.6 Exploitation of public-facing applications

Internet-facing services are continuously scanned. Exploitation of unpatched or
misconfigured applications can provide initial access without user interaction.
Edge devices, VPN appliances, web servers, file transfer services and remote management
interfaces are common targets.

### 3.7 Supply chain compromise

Attackers may compromise software, updates, managed service providers, third-party
integrations or hardware. Supply chain incidents can affect many organizations at once
and may be difficult to distinguish from legitimate vendor activity.

### 3.8 Insider threat

Insider threats include malicious employees, contractors and compromised accounts.
Indicators may include unusual data access, bulk downloads, access outside working
hours, use of unauthorized storage, resignation-related activity and attempts to
bypass controls. Insider cases require careful coordination with HR and legal.

### 3.9 Denial of service

Denial-of-service attacks aim to make services unavailable through traffic volume or
resource exhaustion. Application-layer attacks may mimic legitimate requests.

### 3.10 Physical and environmental threats

Theft, loss of devices, unauthorized physical access, power failure, flooding and
hardware failure can cause security incidents. Physical security is part of the
overall risk picture.

### 3.11 Cloud and identity threats

Cloud threats include exposed storage, overly permissive roles, compromised access
keys, misconfigured federation, OAuth consent abuse, SaaS-to-SaaS token abuse and
control-plane changes. Identity is often the primary security boundary.

### 3.12 Artificial intelligence–enabled threats

AI can improve phishing quality, generate malicious code, accelerate reconnaissance
and support social engineering. Defenders also use AI for triage and detection, but
must manage false positives, data protection and model risk. Claims about AI capability
should be evidence-based.

## 4. Threat modelling

Threat modelling identifies what can go wrong before it does. Common approaches include
STRIDE (spoofing, tampering, repudiation, information disclosure, denial of service,
elevation of privilege), PASTA and attack trees.

A practical SOC-oriented model asks:

1. What assets and business processes matter?
2. Who would target them and why?
3. What entry points and trust relationships exist?
4. What telemetry would reveal each step?
5. Which controls prevent, detect or limit the activity?
6. What is the residual risk?

## 5. Threat intelligence

Threat intelligence provides context on actors, campaigns, infrastructure, tools and
vulnerabilities. Levels include:

- **Strategic** — long-term risk and decision support for leadership.
- **Operational** — campaigns, actor behaviour and targeting.
- **Tactical** — TTPs and detection opportunities.
- **Technical** — IOCs such as hashes, domains and IP addresses.

Technical indicators have a short useful life and can be shared by legitimate services.
They should support, not replace, behaviour-based detection.

## 6. Threat landscape trends relevant to a SOC

The following trends are widely reported and relevant to SOC design. They should be
verified against current sources when used in the assessment.

- Ransomware and extortion remain high-impact, with exploitation of edge devices and
  valid accounts as common access paths.
- Identity-based attacks and MFA bypass reduce the value of password-only controls.
- Living-off-the-land binaries and built-in tools complicate signature detection.
- Cloud control-plane and SaaS telemetry are increasingly important.
- Supply chain and managed service provider compromise creates systemic risk.
- Regulatory reporting timelines increase pressure on detection and documentation.
- Alert volume grows faster than analyst capacity, increasing the need for tuning,
  automation and prioritization.

## 7. From threats to SOC priorities

A SOC cannot detect everything. Prioritization should consider:

- Business criticality of assets and services.
- Likelihood and impact of relevant threat scenarios.
- Available telemetry and control coverage.
- Detection fidelity and analyst capacity.
- Regulatory and contractual obligations.

The result is a documented detection strategy mapped to MITRE ATT&CK and reviewed
regularly. Task 02 and Task 04 apply this prioritization to concrete lab scenarios.

## 8. References

- MITRE ATT&CK — <https://attack.mitre.org/>
- CISA advisories — <https://www.cisa.gov/news-events/cybersecurity-advisories>
- NIST Cybersecurity Framework 2.0 — <https://www.nist.gov/cyberframework>
- NIST SP 800-61 Rev. 2 — <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- See [`references.md`](references.md) for the full list.
