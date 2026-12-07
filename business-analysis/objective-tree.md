

# Objective Tree Analysis

## Purpose

The Objective Tree Analysis converts identified business
problems and potential root causes into strategic
objectives, enabling actions and expected business benefits.

## Central Business Objective

Improve the reliability, interoperability and software
upgradeability of Orion Health's Clinical Portal across
regional healthcare environments.

## Problem-to-Objective Mapping

| Identified Problem | Strategic Objective |
|---|---|
| Complex legacy dependencies | Improve system maintainability |
| Inconsistent integration standards | Enable standards-based interoperability |
| Regional configuration differences | Improve configuration consistency |
| Complex upgrade processes | Improve deployment and testing practices |
| Governance and coordination challenges | Strengthen stakeholder collaboration |

## Enabling Actions

- Adopt standards-based integration using HL7 FHIR.
- Improve automated testing and deployment processes.
- Strengthen system monitoring and observability.
- Reduce unnecessary architectural dependencies.
- Establish effective governance and change management.

## Objective Tree Diagram

```mermaid
flowchart BT
    A1[Standards-Based Integration] --> O
    A2[Improved Testing and Deployment] --> O
    A3[Consistent Regional Configurations] --> O
    A4[Improved System Maintainability] --> O
    A5[Effective Governance] --> O

    O[Improved Clinical Portal Reliability and Interoperability]

    O --> B1[Improved Operational Efficiency]
    O --> B2[Reduced Integration Complexity]
    O --> B3[Improved Clinical Service Continuity]
    O --> B4[Reduced Operational Risks]

    classDef action fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef objective fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef benefit fill:#FEF3C7,stroke:#D97706,color:#78350F

    class A1,A2,A3,A4,A5 action
    class O objective
    class B1,B2,B3,B4 benefit
```

## Proposed Success Indicators

| Objective | Proposed KPI |
|---|---|
| Reliability | System availability and incident frequency |
| Interoperability | Successful clinical data exchange rate |
| Performance | System response time |
| Maintainability | Software upgrade success rate |
| Operational efficiency | Incident resolution time |
| User satisfaction | Clinical user acceptance testing results |

## Business Analysis Findings

The Objective Tree establishes a connection between
technical improvements and expected business outcomes.

These objectives provide a foundation for evaluating
alternative modernisation strategies and developing
an implementation roadmap.

## Limitations

The proposed objectives, enabling actions and success
indicators are based on independent academic analysis.

Expected benefits have not been validated through
production implementation or operational testing.
