# Microsoft Sentinel SC-200 SOC Lab

**Final project report**  
**Status: Core documented lab objectives completed**

## Overview

I built and documented a personal security operations lab using Microsoft Azure, a Linux virtual machine, Log Analytics, Microsoft Sentinel, Kusto Query Language (KQL) and Microsoft Entra ID. The goal was to develop practical skills aligned with the Microsoft SC-200 Security Operations Analyst role, from telemetry investigation through detection, incident handling and identity security.

This report brings the complete technical walkthrough, all 15 original screenshots, practical explanations, learning outcomes and official references into one place. The images are embedded alongside the activity they document.

## Technical walkthrough

- [Azure SOC lab architecture and telemetry](#azure-soc-lab-architecture-and-telemetry)
- [KQL and Linux SSH investigation](#kql-and-linux-ssh-investigation)
- [SSH analytics rules and detection engineering](#ssh-analytics-rules-and-detection-engineering)
- [Incident triage, investigation and response](#incident-triage-investigation-and-response)
- [Watchlists and threat intelligence context](#watchlists-and-threat-intelligence-context)
- [Microsoft Entra ID and sign-in investigation](#microsoft-entra-id-and-sign-in-investigation)
- [Security groups and Conditional Access fundamentals](#security-groups-and-conditional-access-fundamentals)

## Azure SOC lab architecture and telemetry

### Overview

I established an Azure-hosted Linux lab VM and connected its Syslog telemetry to the Log Analytics environment used by Microsoft Sentinel. This provided a controlled source of authentication activity for the subsequent detection and investigation exercises.

### 1. Azure virtual machine

![Azure Linux lab virtual machine overview](screenshots/01-azure-linux-vm-overview.png)

*Evidence: Azure virtual machine SC200-VM01 in the portal. This is the infrastructure that generated the Linux authentication telemetry.*

### 2. Monitoring architecture

```text
                   Microsoft Azure
                         |
                    +----------+
                    | Linux VM |
                    +----------+
                         |
                       Syslog
                         |
                         v
                +-----------------+
                | Log Analytics   |
                | Workspace       |
                +-----------------+
                         |
                         v
                +-----------------+
                | Microsoft       |
                | Sentinel        |
                +-----------------+
                  /      |       \
                 /       |        \
               KQL   Analytics   Watchlist
                      Rules
                         |
                         v
                     Incidents
                         |
                         v
             Triage / Investigation
                         |
                         v
              Containment / Closure


        Microsoft Entra ID Practice Environment
                         |
              +----------+----------+
              |                     |
         Sign-in Logs        Conditional Access
              |
              v
       Identity Investigation
```

### Project Progression

The lab was deliberately built in a sequence:

1. Deploy and access an Azure Linux VM.
2. Connect Linux/Syslog telemetry.
3. Investigate authentication activity using KQL.
4. Build detection logic.
5. Generate and handle Sentinel incidents.
6. Add watchlist context and containment exercises.
7. Extend monitoring into Microsoft Entra ID identity events.

This provided an end-to-end introduction to the workflow expected in a security operations environment.

### Outcome

The Linux VM and monitoring workflow formed the foundation for the SOC lab. The subsequent KQL evidence in the SSH investigation section demonstrates that authentication records were available for investigation. The VM screenshot alone does not establish the exact data collector configuration.

**What I learned:** A SIEM investigation depends on reliable log collection, usable fields and a clear understanding of how records travel from the source system to the workspace.

---

## KQL and Linux SSH investigation

### Overview

I investigated Linux SSH authentication activity in the Microsoft Sentinel Logs experience using Kusto Query Language (KQL). The aim was to identify failed and successful sessions, inspect their underlying records and establish context for detection engineering.

### 1. Investigating failed authentication

![Failed SSH authentication KQL query](screenshots/02-failed-ssh-kql-investigation.png)

*Evidence: KQL search against the Syslog table for failed authentication activity.*


![Failed SSH authentication query results](screenshots/03-failed-ssh-kql-investigation-results.png)

*Evidence: Returned Syslog messages showing failed SSH authentication attempts.*


I reviewed the timestamps, host information and authentication messages. Source IP information in the raw messages could help distinguish repeated activity from unrelated failed logins.

**What I learned:** A failed password by itself is not proof of compromise. The number, sequence, source and context of events matter.

### 2. Reviewing session details

![Expanded Syslog SSH session record](screenshots/04-syslog-ssh-session-details.png)

*Evidence: Expanded Syslog event fields available for investigation.*


I examined the individual event fields to understand the original Linux authentication message rather than relying only on the summary table.

### 3. Investigating successful SSH authentication

![Successful SSH session in Microsoft Sentinel Logs](screenshots/05-successful-ssh-session.png)

*Evidence: SSH session-related Syslog activity reviewed in the Logs interface.*


I compared successful and failed authentication activity. A successful session after repeated failures warrants further examination, but does not automatically establish malicious access.

### 4. Reusable query files

- [SSH investigation queries](kql/ssh-investigation.kql) — event filtering, failed authentication and successful authentication searches.
- [Repeated failed SSH threshold](kql/failed-ssh-threshold.kql) — groups failed events by computer into five-minute bins and returns groups with at least three failures.

The existing threshold file groups by computer rather than source IP. The source-IP investigation is a separate analytical step; the file is preserved as the documented lab query.

### Outcome

- Verified that Linux SSH records were searchable in the Syslog table.
- Investigated authentication outcomes and raw event details.
- Prepared repeatable KQL queries for the detection exercise.

**What I learned:** Querying the raw telemetry is the foundation for building meaningful and testable SIEM detections.

---

## SSH analytics rules and detection engineering

### Objective

Turn KQL investigation logic into repeatable Microsoft Sentinel detections.

### Analytics rule evidence

![Microsoft Sentinel analytics rules overview](screenshots/06-sentinel-analytics-rules-overview.png)

*Evidence: Sentinel Analytics interface displaying the available rule list. The threshold details below come from the documented lab exercise, not from this overview alone.*

### Detection 1 - Repeated Failed SSH Authentication

The lab detection looked for repeated failed SSH activity.

Threshold used during the exercise:

- **3 or more failed attempts**
- **within 5 minutes**

The purpose was to identify authentication behaviour that warranted SOC review rather than treating every individual failed login as an incident.

### Detection 2 - Failure Followed by Success

A second exercise focused on the sequence:

```text
Repeated failed SSH attempts
            |
            v
Successful SSH authentication
```

This pattern was investigated because a successful authentication after repeated failures can warrant additional review.

### SOC Response

When a detection generated an incident, the workflow included:

1. Review alert details.
2. Examine the underlying authentication events.
3. Identify relevant source information/IP data.
4. Establish the timeline.
5. Check available context/watchlist information.
6. Document findings.
7. Decide whether containment or escalation was appropriate.
8. Record a closure reason and investigation notes.

These were controlled training exercises rather than production detections.

### Outcome

I established the relationship between investigative queries, detection thresholds and the resulting SOC review process. The [threshold query](kql/failed-ssh-threshold.kql) remains available separately. The failure-followed-by-success scenario is documented as an investigation exercise.

**What I learned:** A detection rule must turn relevant telemetry into a meaningful alert; thresholds need tuning and legitimate activity must be considered before escalation.

---

## Incident triage, investigation and response

### Tier 1 SOC Exercise

I practised handling Microsoft Sentinel incidents using a structured investigation process.

### Incident evidence

![Microsoft Sentinel SSH brute-force incident](screenshots/07-sentinel-ssh-bruteforce-incident.png)

*Evidence: Sentinel incident titled SSH Brute-force (T1110), providing an example of the incident review workflow.*

#### 1. Triage

- Review incident title and severity.
- Identify the analytics rule that generated the alert.
- Review affected entities and timestamps.
- Determine the scope of the activity.

#### 2. Investigation

- Examine supporting Syslog events.
- Use KQL to investigate SSH authentication history.
- Review failed and successful authentication events.
- Identify relevant source-IP information.
- Compare the timeline with the detection logic.

#### 3. Ownership

Incidents were assigned to myself during the lab to practise ownership of the investigation lifecycle.

#### 4. Containment / Escalation

For the containment exercise, a suspicious external IP was identified and blocking was practised within the lab environment.

#### 5. Documentation

Investigation notes recorded:

- What triggered the detection
- Events reviewed
- Timeline
- Relevant entities
- Findings
- Action taken
- Reason for closure or escalation

#### 6. Closure

Incidents were closed only after documenting the investigation outcome.

### Example Closure Language

> Reviewed the authentication activity and supporting Syslog events. The event sequence, source information and related activity were assessed in the context of the lab scenario. Investigation findings and actions taken were documented before closure.

This wording is intentionally generic because each real incident requires evidence-based conclusions.

### Outcome

I practised ownership, investigation notes, containment and closure in a controlled environment. The incident screenshot documents the investigation interface; it is not evidence of a production incident or a completed containment action by itself.

**What I learned:** Incident handling requires a defensible timeline, documented decisions and appropriate response actions rather than simply closing an alert.

---

## Watchlists and threat intelligence context

### Objective

Practise using Microsoft Sentinel watchlists to provide additional context during investigations.

### Watchlist

A watchlist named:

**Malicious SSH IPs**

was created for the lab.

### Watchlist evidence

![Microsoft Sentinel malicious SSH IP watchlist query](screenshots/08-sentinel-malicious-ip-watchlist.png)

*Evidence: Watchlist query and returned entries in Microsoft Sentinel Logs. Entries are part of the lab context, not independently verified malicious indicators.*

### Workflow

```text
SSH event
   |
   v
Extract / identify source IP
   |
   v
Compare with watchlist
   |
   v
Add context to investigation
   |
   v
Decide on escalation / containment
```

### Learning Outcome

The exercise demonstrated how external or internally maintained indicator lists can enrich a SIEM investigation and help an analyst correlate an observed entity with known context.

The IP data used in this exercise belonged to the training scenario and is not published here as a claim about any real-world address.

### Outcome

I practised enriching an investigation with watchlist context and understanding how an observed source could inform the decision to investigate, contain or escalate.

**What I learned:** A watchlist match is an investigative lead, not proof of an attack or justification for blocking without validation.

---

## Microsoft Entra ID and sign-in investigation

### Environment

I created a Microsoft Entra ID practice environment and used a dedicated test account for identity-security exercises.

The lab included:

- Test tenant
- Test user
- Security group
- Sign-in activity
- Conditional Access exercises

### 1. Establishing the identity environment

![Microsoft Entra ID lab overview](screenshots/09-entra-id-lab-overview.png)

*Evidence: SC200 lab tenant overview.*

![Microsoft Entra tenant overview](screenshots/13-entra-tenant-overview.png)

*Evidence: Tenant-level administration and identity environment details.*

### 2. Creating and reviewing test identities

![Microsoft Entra ID users overview](screenshots/11-entra-users-overview.png)

*Evidence: User-management interface listing the lab identities.*

![Microsoft Entra test user overview](screenshots/14-entra-test-user-overview.png)

*Evidence: Dedicated test account overview.*

![Microsoft Entra test user properties](screenshots/15-entra-test-user-properties.png)

*Evidence: Administrative properties of the lab test user.*

### 3. Sign-in Log Exercises

I generated and reviewed both successful and failed authentication events.

One failed sign-in produced error code:

`50126`

This provided an opportunity to practise reading Entra ID sign-in logs and understanding the authentication result in context.

![Microsoft Entra sign-in logs](screenshots/10-entra-signin-logs.png)

*Evidence: Sign-in log interface showing the authentication event and associated investigation context.*

### Investigation Process

1. Open Entra ID sign-in logs.
2. Locate the relevant user/event.
3. Review date/time and status.
4. Review the authentication result/error.
5. Examine available sign-in context.
6. Compare successful and failed events.
7. Document the outcome.

### Skills Practised

- Entra ID administration fundamentals
- Identity monitoring
- Authentication-log investigation
- Successful vs failed sign-in analysis
- Security groups
- Conditional Access fundamentals

### Outcome

I established a test identity environment and reviewed authentication outcomes. This extended the project beyond host-based detection to identity security and provided context for Conditional Access exercises.

**What I learned:** The identity sign-in record provides information needed to investigate an authentication failure, but the error code should be considered alongside its event details and surrounding activity.

---

## Security groups and Conditional Access fundamentals

### Objective

Develop familiarity with Microsoft Entra Conditional Access as an identity-security control.

### Lab Work

A test security group was used as part of the Entra ID practice environment.

The exercise focused on understanding the relationship between:

- Users and groups
- Sign-in activity
- Access decisions
- Conditional Access policies
- Identity-focused investigation

### Security group evidence

![Microsoft Entra security groups overview](screenshots/12-entra-groups-overview.png)

*Evidence: Entra ID group management in the lab tenant. The image documents group administration, not the creation or enforcement of a specific Conditional Access policy.*

### SOC Relevance

Conditional Access provides important context when investigating identity-related alerts. A SOC analyst may need to understand which access controls applied to a user, whether authentication succeeded and what policy-related information is available in the sign-in record.

This repository documents training exercises only and does not contain production tenant configuration.

### Outcome

I explored how test users, group targeting, sign-in records and access decisions relate to identity investigations. A specific Conditional Access policy result is not independently evidenced by the supplied screenshots.

**What I learned:** Group membership and applied access controls are important context when investigating identity events; policy enforcement must be verified against the relevant sign-in record.

---

## Key achievements

The central milestone was connecting the infrastructure and monitoring workflow to practical SOC investigations. I used Linux authentication records to understand detection logic, reviewed incidents and applied watchlist context. Extending the exercises into Microsoft Entra ID added a separate identity-security dimension to the lab.

The project demonstrates the difference between collecting telemetry, investigating suspicious activity, creating a detection and responding to an incident. It also highlights the importance of distinguishing observed evidence from assumptions when documenting a security investigation.

## Skills demonstrated

Microsoft Azure · Microsoft Sentinel · SIEM monitoring · Linux/Syslog · Log Analytics · KQL · Detection engineering · Incident triage and investigation · SOC documentation · Watchlists · Threat intelligence enrichment · Containment fundamentals · Microsoft Entra ID · Sign-in log analysis · Conditional Access fundamentals

## Supporting files

The complete walkthrough and screenshot explanations are above. The original supporting notes and query files are preserved as technical reference material:

- [SSH investigation queries](kql/ssh-investigation.kql)
- [Repeated failed SSH threshold query](kql/failed-ssh-threshold.kql)
- [Original architecture notes](docs/architecture.md)
- [Detection rule notes](detections/ssh-detection-rules.md)
- [Incident workflow notes](incidents/incident-workflow.md)
- [Watchlist notes](watchlists/malicious-ssh-ips.md)
- [Entra ID sign-in investigation notes](entra-id/sign-in-investigation.md)
- [Conditional Access notes](entra-id/conditional-access.md)
- [Original screenshot files](screenshots/)

## Official references

- [Azure virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/overview)
- [Linux Syslog collection](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-syslog)
- [Kusto Query Language overview](https://learn.microsoft.com/en-us/kusto/query/?view=microsoft-fabric)
- [Microsoft Sentinel scheduled analytics rules](https://learn.microsoft.com/azure/sentinel/create-analytics-rules)
- [Microsoft Sentinel incident investigation](https://learn.microsoft.com/en-us/azure/sentinel/incident-investigation)
- [Microsoft Sentinel watchlists](https://learn.microsoft.com/en-us/azure/sentinel/watchlists)
- [Microsoft Entra sign-in log details](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-in-log-activity-details)
- [Conditional Access and Microsoft Entra activity logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/how-to-view-applied-conditional-access-policies)
- [Navigate, triage and manage incidents](https://learn.microsoft.com/en-us/azure/sentinel/incident-navigate-triage)
- [Query and correlate watchlist data](https://learn.microsoft.com/en-us/azure/sentinel/watchlists-queries)

## Ethics

All activity documented in this repository was performed in a personal lab environment for defensive cybersecurity education. The report documents lab exercises, not a production deployment.

## Certification

This lab supported my practical preparation for **Microsoft SC-200: Security Operations Analyst**, which I passed.

## Final reflection and project closure

This project developed my practical understanding of security monitoring, detection logic, incident investigation and identity-security fundamentals. The work strengthened my ability to examine security telemetry, document technical findings and communicate investigation outcomes through an evidence-based GitHub portfolio.

The skills are relevant to junior SOC analyst, cybersecurity analyst and security operations roles.

**Project closure:** The documented core lab exercises are complete and presented together in this final portfolio report.
