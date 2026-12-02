# Case Study Selection Framework

> **Document status:** Framework prepared — no incident selected.
> **Owner:** r06u3-004
> **Related task:** Task 03 — Real-World Case Study Analysis
> **Last updated:** 2026-12-02

## 1. Purpose

Select a real-world incident that supports a rigorous SOC analysis and can be documented
from credible public sources. The selection must be justified, not arbitrary.

## 2. Selection criteria

| Criterion | Weight | Description |
|---|---|---|
| Public documentation | Required | At least two independent, reputable sources with technical detail |
| SOC relevance | Required | Shows detection, escalation, investigation or response lessons |
| Technical detail | High | Includes timeline, techniques, IOCs or telemetry |
| Recency | Medium | Recent enough to reflect current threats, but not necessarily current |
| Diversity | Medium | Covers techniques not already dominant in the lab |
| Business impact | Medium | Provides documented operational or financial impact |
| Ethical sensitivity | Constraint | Avoid victim exploitation, unverified attribution or sensationalism |
| Language | Medium | Sources available in English or French for accurate citation |

## 3. Candidate source categories

Use primary or high-quality secondary sources:

- CISA advisories and #StopRansomware updates.
- Government incident reports and post-incident reviews.
- Vendor threat intelligence reports with technical indicators.
- MITRE ATT&CK case studies or technique references.
- Academic or institutional incident analyses.
- Reputable incident response firms' public reports.
- Regulatory or court documents, where appropriate.

Avoid:

- Anonymous social media threads.
- Unverified blog summaries.
- AI-generated incident narratives.
- Sources that republish without citation.
- Reports that expose victim data irresponsibly.

## 4. Candidate evaluation template

| Candidate | Source 1 | Source 2 | Technical detail | SOC relevance | Attribution confidence | Suitability |
|---|---|---|---|---|---|---|
| `<incident>` | `<source>` | `<source>` | `<high/medium/low>` | `<high/medium/low>` | `<high/medium/low>` | `<accept/reject>` |

Do not fill this table until sources have been read. A candidate name alone is not a
selection.

## 5. Justification template

```text
Selected incident: <name>
Period: <date range>
Sector and geography: <as reported>
Sources: <source 1>, <source 2>, <source 3>

Why selected:
- <SOC relevance>
- <technical detail available>
- <detection or response lessons>
- <source quality>

Known limitations:
- <unverified details>
- <conflicting reports>
- <missing telemetry>
- <attribution uncertainty>

Scope of this analysis:
- <what will be analysed>
- <what will not be claimed>
```

## 6. Fact classification

| Class | Definition | Presentation |
|---|---|---|
| Confirmed | Stated by a primary source or corroborated by multiple reputable sources | Cite source |
| Reported | Stated by one reputable source but not independently verified | Attribute to the source |
| Inferred | Analyst conclusion from available facts | Label as inference |
| Unknown | Not publicly documented | State explicitly |
| Disputed | Sources disagree | Present both positions |

Never present an inference as a confirmed fact.

## 7. Ethical and legal considerations

- Use public sources only.
- Do not publish personal data of victims or employees.
- Do not reproduce malware or exploit code.
- Do not defame or attribute without evidence.
- Respect copyright when quoting; paraphrase where possible.
- Record access dates for web sources.
- Do not claim access to non-public incident data.

## 8. Selection status

| Field | Value |
|---|---|
| Incident selected | No |
| Selection date | — |
| Analyst | — |
| Sources verified | — |
| Justification | Pending |

## 9. Next step

Identify at least three candidates, read the sources, complete the evaluation table and
write the justification. Only then complete the case study documents.
