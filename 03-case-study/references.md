# References — Task 03

> **Document status:** Source guidance prepared — no incident sources selected yet.
> **Owner:** r06u3-004
> **Related task:** Task 03 — Real-World Case Study Analysis
> **Last updated:** 2026-12-02

## 1. Source requirements

A case study source must be:

- Publicly accessible.
- Attributable to a credible publisher.
- Specific enough to support technical analysis.
- Dated.
- Consistent with at least one other source where possible.

## 2. Source hierarchy

| Tier | Source type | Use |
|---|---|---|
| 1 | Primary incident reports, government advisories, court documents | Facts and official statements |
| 2 | Vendor threat intelligence with technical detail | Techniques, indicators, timeline |
| 3 | Reputable journalism and analysis | Context and corroboration |
| 4 | Blogs and summaries | Leads only; trace to a higher tier |

## 3. Recommended source portals

| Publisher | Content | URL |
|---|---|---|
| CISA | Advisories, #StopRansomware, KEV | <https://www.cisa.gov/news-events/cybersecurity-advisories> |
| MITRE ATT&CK | Technique and group context | <https://attack.mitre.org/> |
| Microsoft Threat Intelligence | Campaign and actor reports | <https://www.microsoft.com/en-us/security/blog/topic/threat-intelligence/> |
| Google Threat Analysis Group | Campaign reporting | <https://blog.google/threat-analysis-group/> |
| Cisco Talos | Threat research | <https://blog.talosintelligence.com/> |
| Unit 42 | Incident and actor research | <https://unit42.paloaltonetworks.com/> |
| The DFIR Report | Technical intrusion analyses | <https://thedfirreport.com/> |
| Verizon DBIR | Aggregate incident data | <https://www.verizon.com/business/resources/reports/dbir/> |
| ENISA | EU threat landscape | <https://www.enisa.europa.eu/> |
| ANSSI | French advisories and incident reports | <https://www.cert.ssi.gouv.fr/> |

This list is a starting point, not an endorsement. Verify each source before use.

## 4. Citation format

Use a consistent format:

```text
[SRC-01] Publisher. "Title." Publication date. URL. Accessed YYYY-MM-DD.
```

Example:

```text
[SRC-01] CISA. "Example Advisory Title." 2026-01-15.
https://www.cisa.gov/example. Accessed 2026-12-02.
```

Do not invent titles, dates or URLs. If a page has changed, record the access date and
preserve a screenshot or PDF where permitted.

## 5. Source register

| ID | Title | Publisher | Date | URL | Accessed | Tier | Used for |
|---|---|---|---|---|---|---|---|
| `SRC-01` | `<record>` | `<record>` | `<record>` | `<record>` | `<record>` | `<1-4>` | `<record>` |

## 6. Fact traceability

For each major claim, record:

| Claim | Source | Classification | Notes |
|---|---|---|---|
| `<record>` | `<SRC-01>` | `<confirmed/reported/inferred>` | `<record>` |

## 7. Conflicting sources

| Topic | Source A says | Source B says | Analyst assessment |
|---|---|---|---|
| `<record>` | `<record>` | `<record>` | `<record>` |

Do not resolve a conflict by choosing the more dramatic version. Explain the evidence.

## 8. Copyright and quotation

- Quote only short excerpts.
- Paraphrase technical details in your own words.
- Cite the source for every paraphrase.
- Do not reproduce paywalled content.
- Do not publish victim personal data.
- Respect the source's licence.

## 9. Access log

| Date | Source | Status | Notes |
|---|---|---|---|
| 2026-12-02 | Source portals listed above | Links checked at repository preparation | Re-verify before citing |

## 10. Sources not acceptable

- AI-generated incident summaries without primary sources.
- Anonymous paste sites.
- Social media claims without corroboration.
- Marketing pages that do not document methodology.
- Reports with fabricated or unverifiable statistics.

If a lead comes from a weak source, trace it to a stronger one before using it.
