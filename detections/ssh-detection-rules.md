# Stage 3 — SSH Analytics Rules and Detection Engineering

## Objective

Turn KQL investigation logic into repeatable Microsoft Sentinel detections.

## Analytics rule evidence

![Microsoft Sentinel analytics rules overview](../06-sentinel-analytics-rules-overview.png)

*Evidence: Sentinel Analytics interface displaying the available rule list. The threshold details below come from the documented lab exercise, not from this overview alone.*

## Detection 1 - Repeated Failed SSH Authentication

The lab detection looked for repeated failed SSH activity.

Threshold used during the exercise:

- **3 or more failed attempts**
- **within 5 minutes**

The purpose was to identify authentication behaviour that warranted SOC review rather than treating every individual failed login as an incident.

## Detection 2 - Failure Followed by Success

A second exercise focused on the sequence:

```text
Repeated failed SSH attempts
            |
            v
Successful SSH authentication
```

This pattern was investigated because a successful authentication after repeated failures can warrant additional review.

## SOC Response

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

## Stage outcome

I established the relationship between investigative queries, detection thresholds and the resulting SOC review process. The [threshold query](../kql/failed-ssh-threshold.kql) remains available separately. The failure-followed-by-success scenario is documented as an investigation exercise.

**What I learned:** A detection rule must turn relevant telemetry into a meaningful alert; thresholds need tuning and legitimate activity must be considered before escalation.

## Official references

- [Scheduled analytics rules](https://learn.microsoft.com/azure/sentinel/create-analytics-rules)
- [KQL overview](https://learn.microsoft.com/en-us/kusto/query/?view=microsoft-fabric)

[Back to project report](../README.md)
