# Stage 1 — Azure SOC Lab Architecture and Telemetry

## Overview

I established an Azure-hosted Linux lab VM and connected its Syslog telemetry to the Log Analytics environment used by Microsoft Sentinel. This provided a controlled source of authentication activity for the subsequent detection and investigation exercises.

## 1. Azure virtual machine

![Azure Linux lab virtual machine overview](../01-azure-linux-vm-overview.png)

*Evidence: Azure virtual machine SC200-VM01 in the portal. This is the infrastructure that generated the Linux authentication telemetry.*

## 2. Monitoring architecture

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

## Project Progression

The lab was deliberately built in stages:

1. Deploy and access an Azure Linux VM.
2. Connect Linux/Syslog telemetry.
3. Investigate authentication activity using KQL.
4. Build detection logic.
5. Generate and handle Sentinel incidents.
6. Add watchlist context and containment exercises.
7. Extend monitoring into Microsoft Entra ID identity events.

This provided an end-to-end introduction to the workflow expected in a security operations environment.

## Stage outcome

The Linux VM and monitoring workflow formed the foundation for the SOC lab. The subsequent KQL evidence in [Stage 2](../kql/README.md) demonstrates that authentication records were available for investigation. The VM screenshot alone does not establish the exact data collector configuration.

**What I learned:** A SIEM investigation depends on reliable log collection, usable fields and a clear understanding of how records travel from the source system to the workspace.

## Official references

- [Azure virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/overview)
- [Syslog collection with Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-syslog)

[Back to project report](../README.md)
