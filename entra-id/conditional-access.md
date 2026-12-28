# Stage 7 — Security Groups and Conditional Access Fundamentals

## Objective

Develop familiarity with Microsoft Entra Conditional Access as an identity-security control.

## Lab Work

A test security group was used as part of the Entra ID practice environment.

The exercise focused on understanding the relationship between:

- Users and groups
- Sign-in activity
- Access decisions
- Conditional Access policies
- Identity-focused investigation

## Security group evidence

![Microsoft Entra security groups overview](../12-entra-groups-overview.png)

*Evidence: Entra ID group management in the lab tenant. The image documents group administration, not the creation or enforcement of a specific Conditional Access policy.*

## SOC Relevance

Conditional Access provides important context when investigating identity-related alerts. A SOC analyst may need to understand which access controls applied to a user, whether authentication succeeded and what policy-related information is available in the sign-in record.

This repository documents training exercises only and does not contain production tenant configuration.

## Stage outcome

I explored how test users, group targeting, sign-in records and access decisions relate to identity investigations. A specific Conditional Access policy result is not independently evidenced by the supplied screenshots.

**What I learned:** Group membership and applied access controls are important context when investigating identity events; policy enforcement must be verified against the relevant sign-in record.

## Official references

- [Review applied Conditional Access policies in sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/how-to-view-applied-conditional-access-policies)
- [Microsoft Entra sign-in log details](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-in-log-activity-details)

[Back to project report](../README.md)
