# Microsoft Sentinel SC-200 SOC Lab

**Final project report**  
**Status: Core documented lab objectives completed**  
**Scope: Seven technical stages**

## Overview

I built and documented a hands-on security operations lab using Microsoft Azure, a Linux virtual machine, Log Analytics, Microsoft Sentinel, Kusto Query Language (KQL) and Microsoft Entra ID. The goal was to develop practical skills aligned with the Microsoft SC-200 Security Operations Analyst role, from telemetry investigation through detection, incident handling and identity security.

The project combines practical exercises with original screenshots, reusable queries, technical explanations and official references. Each stage is documented in the linked guides below.

## Project stages

1. **[Stage 1 — Azure SOC Lab Architecture and Telemetry](docs/architecture.md)**
2. **[Stage 2 — KQL and Linux SSH Investigation](kql/README.md)**
3. **[Stage 3 — SSH Analytics Rules and Detection Engineering](detections/ssh-detection-rules.md)**
4. **[Stage 4 — Incident Triage, Investigation and Response](incidents/incident-workflow.md)**
5. **[Stage 5 — Watchlists and Threat Intelligence Context](watchlists/malicious-ssh-ips.md)**
6. **[Stage 6 — Microsoft Entra ID and Sign-in Investigation](entra-id/sign-in-investigation.md)**
7. **[Stage 7 — Security Groups and Conditional Access Fundamentals](entra-id/conditional-access.md)**

## Work completed

- **Azure infrastructure and telemetry:** Established a Linux VM and a Microsoft Sentinel monitoring environment using Log Analytics and Syslog.
- **KQL investigations:** Reviewed failed and successful SSH authentication, raw event records, source-IP information and event sequences.
- **Detection engineering:** Practised repeated-failure detection using three or more failed attempts within a five-minute interval; also investigated failure followed by successful authentication.
- **Incident handling:** Reviewed a Sentinel SSH brute-force incident and practised triage, ownership, investigation notes, containment or escalation and closure.
- **Watchlists:** Created the Malicious SSH IPs watchlist for enrichment and practised using its entries as investigation context.
- **Identity security:** Created a test Entra ID tenant, user and security group; examined successful and failed sign-in activity, including authentication error 50126.
- **Conditional Access:** Explored group targeting, access decisions and sign-in investigation fundamentals.
- **Evidence and reporting:** Preserved the 15 original screenshots and embedded them with explanations in the seven technical guides.

## Key evidence

![Failed SSH authentication investigation in Microsoft Sentinel](02-failed-ssh-kql-investigation.png)

*Linux authentication investigation using KQL and the Syslog table. See [Stage 2](kql/README.md) for the query files and the remaining investigation screenshots.*

![Microsoft Sentinel SSH brute-force incident](07-sentinel-ssh-bruteforce-incident.png)

*SSH brute-force incident review in the lab. See [Stage 4](incidents/incident-workflow.md) for the investigation and response workflow.*

## Monitoring workflow

```text
Linux VM
   |
   v
Syslog
   |
   v
Log Analytics
   |
   v
Microsoft Sentinel
   |
   +--> KQL investigation
   +--> Analytics rules
   +--> Incidents
   +--> Watchlist correlation
   |
   v
Triage / Investigation / Containment / Closure
```

## Key achievements

The central milestone was connecting the infrastructure and monitoring workflow to practical SOC investigations. I used Linux authentication records to understand detection logic, reviewed incidents and applied watchlist context. Extending the exercises into Microsoft Entra ID added a separate identity-security dimension to the lab.

The project demonstrates the difference between collecting telemetry, investigating suspicious activity, creating a detection and responding to an incident. It also highlights the importance of distinguishing observed evidence from assumptions when documenting a security investigation.

## Skills demonstrated

Microsoft Azure · Microsoft Sentinel · SIEM monitoring · Linux/Syslog · Log Analytics · KQL · Detection engineering · Incident triage and investigation · SOC documentation · Watchlists · Threat intelligence enrichment · Containment fundamentals · Microsoft Entra ID · Sign-in log analysis · Conditional Access fundamentals

## Documentation and evidence

Each linked stage contains technical notes, practical outcomes, relevant screenshots and official references. The original KQL files are preserved in the [KQL guide](kql/README.md), and all existing evidence remains at its original repository path.

These are controlled lab exercises, not a claim of production deployment. The guides distinguish the screenshots from documented exercises for which there is no direct screenshot of the final action.

## Official references

- [Azure virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/overview)
- [Linux Syslog collection](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-syslog)
- [Kusto Query Language overview](https://learn.microsoft.com/en-us/kusto/query/?view=microsoft-fabric)
- [Microsoft Sentinel scheduled analytics rules](https://learn.microsoft.com/azure/sentinel/create-analytics-rules)
- [Microsoft Sentinel incident investigation](https://learn.microsoft.com/en-us/azure/sentinel/incident-investigation)
- [Microsoft Sentinel watchlists](https://learn.microsoft.com/en-us/azure/sentinel/watchlists)
- [Microsoft Entra sign-in log details](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-in-log-activity-details)
- [Conditional Access and Microsoft Entra activity logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/how-to-view-applied-conditional-access-policies)

## Ethics

All activity documented in this repository was performed in a personal lab environment for defensive cybersecurity education.

## Certification

This lab supported my practical preparation for **Microsoft SC-200: Security Operations Analyst**, which I passed.

## Final reflection and project closure

This project developed my practical understanding of security monitoring, detection logic, incident investigation and identity-security fundamentals. The work strengthened my ability to examine security telemetry, document technical findings and communicate investigation outcomes through an evidence-based GitHub portfolio.

The skills are relevant to junior SOC analyst, cybersecurity analyst and security operations roles.

**Project closure:** The documented core lab exercises are complete and the Microsoft Sentinel SC-200 SOC Lab is presented as a seven-stage portfolio project.
