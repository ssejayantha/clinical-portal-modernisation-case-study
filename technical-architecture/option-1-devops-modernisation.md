
# Option 1 — Reliability and DevOps Modernisation

## Overview

This option proposes improving the operational reliability,
maintainability and software deployment processes of the
Clinical Portal without undertaking a major architectural
replacement.

## Business Objectives

- Reduce operational disruptions.
- Improve software upgrade reliability.
- Reduce manual deployment activities.
- Improve system monitoring and incident detection.
- Strengthen software quality assurance.

## Proposed Architecture

```mermaid
flowchart TD
    A[Development Team] --> B[Source Code Repository]
    B --> C[CI/CD Pipeline]
    C --> D[Automated Testing]
    D --> E[Security and Quality Checks]
    E --> F[Staging Environment]
    F --> G{Deployment Approval}
    G -->|Approved| H[Clinical Portal Production]
    G -->|Rejected| A
    H --> I[Monitoring and Observability]
    I --> J[Incident Management]
    J --> A

    classDef process fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef production fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef monitoring fill:#FEF3C7,stroke:#D97706,color:#78350F

    class A,B,C,D,E,F,G process
    class H production
    class I,J monitoring
```

## Key Architecture Components

| Component | Purpose |
|---|---|
| Version Control | Manage software changes |
| CI/CD Pipeline | Automate build and deployment processes |
| Automated Testing | Identify software defects before deployment |
| Security Checks | Identify security vulnerabilities |
| Staging Environment | Validate software changes |
| Deployment Approval | Control production release risks |
| Observability | Monitor system health and performance |
| Incident Management | Detect, investigate and resolve incidents |

## Illustrative Technologies

- Git and GitHub
- GitHub Actions or Jenkins
- Docker
- Prometheus
- Grafana
- Automated testing frameworks
- Centralised logging tools

These technologies are illustrative candidates, not
confirmed Orion Health production technologies.

## Expected Business Benefits

- Improved software deployment consistency.
- Faster incident detection and resolution.
- Reduced software release risks.
- Improved operational reliability.
- Reduced manual maintenance effort.

## Limitations

- Does not directly resolve all interoperability challenges.
- Requires DevOps capability and staff training.
- Existing architectural dependencies may remain.
- Integration with legacy environments may be complex.

## Proposed Success Indicators

| KPI | Desired Direction |
|---|---|
| Deployment failure rate | Decrease |
| Mean time to recovery | Decrease |
| System availability | Increase |
| Automated test coverage | Increase |
| Incident frequency | Decrease |

## Strategic Assessment

DevOps modernisation provides an opportunity to improve
operational reliability with potentially lower disruption
than major architectural replacement.

However, additional architectural improvements may be
required to address wider interoperability challenges.

## Disclaimer

This is a conceptual architecture developed for an
independent academic case study. It does not represent
Orion Health's verified internal architecture or an
implemented production solution.

