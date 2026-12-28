# Stage 6 — Microsoft Entra ID and Sign-in Investigation

## Environment

I created a Microsoft Entra ID practice environment and used a dedicated test account for identity-security exercises.

The lab included:

- Test tenant
- Test user
- Security group
- Sign-in activity
- Conditional Access exercises

## 1. Establishing the identity environment

![Microsoft Entra ID lab overview](../09-entra-id-lab-overview.png)

*Evidence: SC200 lab tenant overview.*

![Microsoft Entra tenant overview](../13-entra-tenant-overview.png)

*Evidence: Tenant-level administration and identity environment details.*

## 2. Creating and reviewing test identities

![Microsoft Entra ID users overview](../11-entra-users-overview.png)

*Evidence: User-management interface listing the lab identities.*

![Microsoft Entra test user overview](../14-entra-test-user-overview.png)

*Evidence: Dedicated test account overview.*

![Microsoft Entra test user properties](../15-entra-test-user-properties.png)

*Evidence: Administrative properties of the lab test user.*

## 3. Sign-in Log Exercises

I generated and reviewed both successful and failed authentication events.

One failed sign-in produced error code:

`50126`

This provided an opportunity to practise reading Entra ID sign-in logs and understanding the authentication result in context.

![Microsoft Entra sign-in logs](../10-entra-signin-logs.png)

*Evidence: Sign-in log interface showing the authentication event and associated investigation context.*

## Investigation Process

1. Open Entra ID sign-in logs.
2. Locate the relevant user/event.
3. Review date/time and status.
4. Review the authentication result/error.
5. Examine available sign-in context.
6. Compare successful and failed events.
7. Document the outcome.

## Skills Practised

- Entra ID administration fundamentals
- Identity monitoring
- Authentication-log investigation
- Successful vs failed sign-in analysis
- Security groups
- Conditional Access fundamentals

## Stage outcome

I established a test identity environment and reviewed authentication outcomes. This extended the project beyond host-based detection to identity security and provided context for Conditional Access exercises.

**What I learned:** The identity sign-in record provides information needed to investigate an authentication failure, but the error code should be considered alongside its event details and surrounding activity.

## Official references

- [Microsoft Entra sign-in log details](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-in-log-activity-details)

[Back to project report](../README.md)
