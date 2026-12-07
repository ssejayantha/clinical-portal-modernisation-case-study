
# Problem Tree Analysis

## Purpose

The Problem Tree Analysis identifies the central business
problem, potential root causes and associated consequences
of Clinical Portal modernisation challenges.

## Central Business Problem

Difficulty maintaining consistent reliability,
interoperability and software upgradeability across
regional implementations of Orion Health's Clinical Portal.

## Potential Root Causes

| Category | Potential Cause |
|---|---|
| Architecture | Complex legacy system dependencies |
| Interoperability | Inconsistent integration standards |
| Operations | Regional configuration differences |
| Software Maintenance | Complex upgrade and testing processes |
| Governance | Coordination challenges across stakeholders |

## Potential Business Impacts

- Reduced operational efficiency.
- Increased maintenance and integration complexity.
- Potential disruption to clinical workflows.
- Increased operational and clinical risks.
- Challenges supporting future healthcare digital transformation.

## Problem Tree Diagram

```mermaid
flowchart BT
    R1[Legacy System Dependencies] --> P
    R2[Inconsistent Integration Standards] --> P
    R3[Regional Configuration Differences] --> P
    R4[Complex Upgrade Processes] --> P
    R5[Governance and Coordination Challenges] --> P

    P[Clinical Portal Reliability and Interoperability Challenges]

    P --> E1[Reduced Operational Efficiency]
    P --> E2[Increased Maintenance Complexity]
    P --> E3[Potential Clinical Workflow Disruption]
    P --> E4[Increased Operational Risks]

    classDef root fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef problem fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    classDef effect fill:#FEF3C7,stroke:#D97706,color:#78350F

    class R1,R2,R3,R4,R5 root
    class P problem
    class E1,E2,E3,E4 effect
```

## Business Analysis Findings

The analysis suggests that Clinical Portal modernisation
challenges may involve interconnected technical,
operational and organisational factors.

Addressing only one technical issue may not resolve
the wider business problem.

A coordinated modernisation strategy should consider
system interoperability, operational reliability,
stakeholder engagement and implementation risks.

## Limitations

The identified root causes and consequences represent
potential relationships derived from academic analysis.

They are not confirmed internal technical findings
or verified production incidents.
