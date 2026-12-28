# Stage 5 — Watchlists and Threat Intelligence Context

## Objective

Practise using Microsoft Sentinel watchlists to provide additional context during investigations.

## Watchlist

A watchlist named:

**Malicious SSH IPs**

was created for the lab.

## Watchlist evidence

![Microsoft Sentinel malicious SSH IP watchlist query](../08-sentinel-malicious-ip-watchlist.png)

*Evidence: Watchlist query and returned entries in Microsoft Sentinel Logs. Entries are part of the lab context, not independently verified malicious indicators.*

## Workflow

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

## Learning Outcome

The exercise demonstrated how external or internally maintained indicator lists can enrich a SIEM investigation and help an analyst correlate an observed entity with known context.

The IP data used in this exercise belonged to the training scenario and is not published here as a claim about any real-world address.

## Stage outcome

I practised enriching an investigation with watchlist context and understanding how an observed source could inform the decision to investigate, contain or escalate.

**What I learned:** A watchlist match is an investigative lead, not proof of an attack or justification for blocking without validation.

## Official references

- [Microsoft Sentinel watchlists](https://learn.microsoft.com/en-us/azure/sentinel/watchlists)
- [Query and correlate watchlist data](https://learn.microsoft.com/en-us/azure/sentinel/watchlists-queries)

[Back to project report](../README.md)
