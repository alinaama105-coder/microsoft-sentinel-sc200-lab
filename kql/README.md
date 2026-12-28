# Stage 2 — KQL and Linux SSH Investigation

## Overview

I investigated Linux SSH authentication activity in the Microsoft Sentinel Logs experience using Kusto Query Language (KQL). The aim was to identify failed and successful sessions, inspect their underlying records and establish context for detection engineering.

## 1. Investigating failed authentication

![Failed SSH authentication KQL query](../02-failed-ssh-kql-investigation.png)

*Evidence: KQL search against the Syslog table for failed authentication activity.*


![Failed SSH authentication query results](../03-failed-ssh-kql-investigation-results.png)

*Evidence: Returned Syslog messages showing failed SSH authentication attempts.*


I reviewed the timestamps, host information and authentication messages. Source IP information in the raw messages could help distinguish repeated activity from unrelated failed logins.

**What I learned:** A failed password by itself is not proof of compromise. The number, sequence, source and context of events matter.

## 2. Reviewing session details

![Expanded Syslog SSH session record](../04-syslog-ssh-session-details.png)

*Evidence: Expanded Syslog event fields available for investigation.*


I examined the individual event fields to understand the original Linux authentication message rather than relying only on the summary table.

## 3. Investigating successful SSH authentication

![Successful SSH session in Microsoft Sentinel Logs](../05-successful-ssh-session.png)

*Evidence: SSH session-related Syslog activity reviewed in the Logs interface.*


I compared successful and failed authentication activity. A successful session after repeated failures warrants further examination, but does not automatically establish malicious access.

## 4. Reusable query files

- [SSH investigation queries](ssh-investigation.kql) — event filtering, failed authentication and successful authentication searches.
- [Repeated failed SSH threshold](failed-ssh-threshold.kql) — groups failed events by computer into five-minute bins and returns groups with at least three failures.

The existing threshold file groups by computer rather than source IP. The source-IP investigation is a separate analytical step; the file is preserved as the documented lab query.

## Stage outcome

- Verified that Linux SSH records were searchable in the Syslog table.
- Investigated authentication outcomes and raw event details.
- Prepared repeatable KQL queries for the detection exercise.

**What I learned:** Querying the raw telemetry is the foundation for building meaningful and testable SIEM detections.

## Official references

- [Kusto Query Language overview](https://learn.microsoft.com/en-us/kusto/query/?view=microsoft-fabric)
- [Collecting Linux Syslog events](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-syslog)

[Back to project report](../README.md)
