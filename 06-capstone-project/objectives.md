# Capstone Objectives and Success Criteria

> **Document status:** Objectives prepared — Capstone not started.
> **Owner:** r06u3-004
> **Related task:** Task 06 — Final Capstone Project
> **Last updated:** 2026-12-02

## 1. Learning objectives

By completing the Capstone, demonstrate the ability to:

1. Design a controlled monitoring environment.
2. Collect and validate logs from multiple sources.
3. Build and tune detections.
4. Correlate events across endpoint, identity and network telemetry.
5. Identify IOCs and distinguish them from benign artefacts.
6. Investigate an incident and reconstruct a timeline.
7. Assess severity and business impact.
8. Execute and document response actions.
9. Produce a professional security report.
10. Derive lessons learned and recommendations.
11. Measure performance with traceable KPI data.

## 2. Technical objectives

| # | Objective | Evidence |
|---|---|---|
| T1 | Isolated lab with documented architecture | Architecture and environment records |
| T2 | At least three telemetry sources ingested | Splunk searches and screenshots |
| T3 | Detection catalogue deployed and tested | Deployment and validation records |
| T4 | Multi-stage benign scenario executed | Timestamped test log and evidence |
| T5 | Events correlated across sources | Correlation search and timeline |
| T6 | IOCs identified and assessed | IOC register |
| T7 | Investigation documented | Investigation report |
| T8 | Response actions documented | Response record |
| T9 | KPI values calculated | KPI results with timestamps |
| T10 | Final report produced | Word and Markdown report |

## 3. Scenario requirements

The Capstone scenario must:

- Be authorized and confined to the lab.
- Use benign actions only.
- Combine at least three sources, for example:
  - Windows Security authentication events.
  - Sysmon process, file or network events.
  - Suricata network alerts or flows.
- Require correlation to understand the full chain.
- Include a detection opportunity at more than one stage.
- Produce measurable timestamps.
- Be reversible through snapshots.
- Avoid real malware, real credentials and real data.

## 4. Success criteria

| Criterion | Measure | Target |
|---|---|---|
| Environment documented | Required sections complete | 100% |
| Telemetry sources | Sources searchable in Splunk | At least 3 |
| Detection validation | Scenarios with recorded results | At least 1 complete chain |
| Correlation | Cross-source timeline | At least 3 sources |
| Investigation | Report meets quality checklist | Pass |
| Response | Actions and timestamps recorded | Complete |
| KPI | Metrics with recorded timestamps | Defined set |
| Documentation | Final report | Complete and submitted |

Targets are minimums for the Capstone. They are not claims of production readiness.

## 5. KPI objectives

Measure, at minimum:

- MTTD.
- MTTA.
- MTTR.
- Detection Rate for the Capstone scenario set.
- False Positive Rate for the deployed alerts.
- Incident Escalation Rate.
- Detection Coverage for the techniques in scope.

Definitions and formulas: [`../kpi/`](../kpi/README.md).

## 6. Quality objectives

- No fabricated results.
- Clear separation of observation, inference and recommendation.
- Evidence traceability.
- Reproducible queries and procedures.
- Honest limitations.
- Professional writing.

## 7. Constraints

| Constraint | Impact | Mitigation |
|---|---|---|
| Single analyst | Limited parallel work | Phase the work and document decisions |
| Lab resources | Limited scale | Keep the scenario focused |
| Free Splunk licence | Ingestion limit | Reduce inputs and monitor usage |
| Time | 8-week program | Prioritize the end-to-end chain |
| No real malware | Limited realism | Use benign behaviour emulation |
| Legal and ethical limits | No third-party targets | Isolate the lab |

## 8. Out of scope

- Production deployment.
- Real incident response.
- Malware development.
- Credential theft against real accounts.
- Benchmarking enterprise tools.
- Attribution of real threat actors.

## 9. Approval

| Role | Name | Date | Decision |
|---|---|---|---|
| Student | `<name>` | `<date>` | `<record>` |
| Reviewer | `<name>` | `<date>` | `<record>` |

## 10. References

- NIST SP 800-61 Rev. 2.
- NIST CSF 2.0.
- MITRE ATT&CK.
- [`../kpi/metrics-definition.md`](../kpi/metrics-definition.md).
- [`../05-security-report/quality-checklist.md`](../05-security-report/quality-checklist.md).
