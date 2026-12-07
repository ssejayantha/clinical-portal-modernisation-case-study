

# Option 3 — Selective Modular Re-Architecture

## Overview

This option proposes gradually modernising selected
components of the Clinical Portal through a modular
architecture rather than undertaking a complete
system replacement.

The approach aims to reduce architectural dependencies,
improve maintainability and support future scalability
while maintaining clinical service continuity.

## Business Objectives

- Reduce technical debt.
- Improve software maintainability.
- Reduce dependencies between system components.
- Support independent component upgrades.
- Improve system scalability.
- Minimise disruption during modernisation.

## Proposed Architecture

```mermaid
flowchart TD
    A[Healthcare Professionals] --> B[Clinical Portal Interface]
    B --> C[API and Routing Layer]

    C --> D[Existing Legacy Components]
    C --> E[Modernised Components]

    E --> F[Clinical Information Module]
    E --> G[Reporting Module]
    E --> H[Integration Module]

    D <--> I[Integration and Data Access Layer]
    F <--> I
    G <--> I
    H <--> I

    I <--> J[Existing Clinical Data Sources]

    K[Security and Access Management] -.-> C
    L[Monitoring and Observability] -.-> E

    classDef legacy fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    classDef modern fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef shared fill:#DBEAFE,stroke:#2563EB,color:#172554

    class D legacy
    class E,F,G,H modern
    class A,B,C,I,J,K,L shared
```

## Key Architecture Components

| Component | Purpose |
|---|---|
| Clinical Portal Interface | Maintain consistent user access |
| API and Routing Layer | Route requests between existing and modernised components |
| Legacy Components | Retain existing functionality during migration |
| Modernised Modules | Support independently maintainable functionality |
| Integration Layer | Coordinate data exchange |
| Security Management | Protect clinical information |
| Observability | Monitor system health and performance |

## Illustrative Architectural Approaches

- Modular software architecture
- API-based communication
- Strangler Fig migration pattern
- Separation of concerns
- Incremental software modernisation
- Automated regression testing
- CI/CD deployment practices

These approaches require technical feasibility assessment
before implementation.

## Proposed Migration Strategy

1. Assess existing architectural dependencies.
2. Identify suitable components for modernisation.
3. Prioritise components according to business value and risk.
4. Develop and validate selected modernised modules.
5. Integrate new modules with existing systems.
6. Conduct regression and clinical acceptance testing.
7. Gradually retire replaced legacy components.

## Expected Business Benefits

- Improved software maintainability.
- Reduced technical debt.
- Reduced component dependencies.
- Greater flexibility for future upgrades.
- Improved scalability potential.
- Reduced risk of complete system replacement.

## Limitations

- Higher initial engineering effort.
- Complex migration and integration requirements.
- Potential coexistence challenges between old and new components.
- Increased short-term operational complexity.
- Requires specialist architectural expertise.
- Benefits may take longer to realise.

## Proposed Success Indicators

| KPI | Desired Direction |
|---|---|
| Component deployment time | Decrease |
| Software maintenance effort | Decrease |
| Regression defects | Decrease |
| Component dependencies | Decrease |
| System scalability | Improve |
| Clinical service availability | Maintain or improve |

## Strategic Assessment

Selective modular re-architecture provides a potential
long-term solution for architectural complexity and
technical debt.

However, implementation complexity, engineering costs
and migration risks may make it less suitable as an
immediate response to interoperability challenges.

It may be considered as a complementary long-term
strategy following a successful interoperability pilot.

## Disclaimer

This is a conceptual architecture developed for an
independent academic case study.

The proposed modules and architectural approaches
do not represent verified Orion Health internal systems.

The proposed solution has not been implemented or
validated in a production environment.
