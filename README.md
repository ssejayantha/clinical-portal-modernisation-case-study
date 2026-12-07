
# Clinical Portal Modernisation — Healthcare IT Case Study

![Domain](https://img.shields.io/badge/Domain-Healthcare%20IT-blue)
![Focus](https://img.shields.io/badge/Focus-Business%20Analysis-green)
![Architecture](https://img.shields.io/badge/Architecture-HL7%20FHIR-purple)
![Project](https://img.shields.io/badge/Project-Applied%20Capstone-orange)
![Country](https://img.shields.io/badge/Country-New%20Zealand-black)
![Status](https://img.shields.io/badge/Status-Academic%20Case%20Study-blue)

## Project Overview

This independent academic case study was developed as part of my Master of Information Technology at the Eastern Institute of Technology (EIT), Auckland, New Zealand.

The project investigates modernisation challenges associated with Orion Health's Clinical Portal, focusing on system reliability, interoperability, scalability, performance and software upgradeability.

The study evaluates three strategic modernisation options and recommends a conditional, evidence-based implementation strategy.

## Project Information

| Item | Description |
|---|---|
| Author | Jayantha Kumara |
| Programme | Master of Information Technology |
| Institution | Eastern Institute of Technology (EIT) |
| Course | PGAC9.300 Applied Capstone |
| Industry | Healthcare Information Technology |
| Location | New Zealand |
| Year | 2026 |
| Project Type | Independent Academic Case Study |
| Primary Focus | Business Analysis and IT Modernisation |

## Business Problem

Healthcare organisations require reliable, secure and interoperable information systems to support clinical operations.

The case study investigates challenges involving:

- Healthcare system interoperability.
- Software upgrades and maintenance.
- System reliability and stability.
- Performance and scalability.
- Potential technical debt.
- Regional integration complexity.
- Clinical service continuity.

The exact internal technical causes have not been independently verified.

## Project Objectives

- Identify technical and organisational challenges.
- Analyse potential root causes.
- Identify stakeholder needs and business requirements.
- Evaluate alternative modernisation strategies.
- Recommend an evidence-based solution.
- Develop a realistic implementation roadmap.
- Identify and mitigate implementation risks.
- Define measurable pilot success criteria.

## Research Questions

1. What technical and organisational factors may contribute to Clinical Portal's reliability, performance and interoperability challenges, including the possible role of technical debt?

2. Which technology-based modernisation strategy would be most suitable for improving Clinical Portal's reliability, maintainability and interoperability?

## Business Analysis Methodology

| Technique | Purpose |
|---|---|
| Literature Review | Establish an evidence-based understanding |
| Stakeholder Analysis | Identify stakeholder needs and interests |
| Problem Tree Analysis | Identify potential causes and consequences |
| Objective Tree Analysis | Define strategic objectives |
| Root Cause Analysis | Investigate potential underlying problems |
| SWOT Analysis | Evaluate strategic alternatives |
| Cost-Benefit Analysis | Assess qualitative business value |
| Decision Matrix | Support structured decision-making |
| Requirements Traceability | Connect requirements to success criteria |
| RACI Matrix | Define proposed project responsibilities |
| Risk Matrix | Assess and prioritise implementation risks |

## Business Analysis Workflow

```mermaid
flowchart TD
    A[Business Problem Identification] --> B[Stakeholder Analysis]
    B --> C[Critical Analysis]
    C --> D[Potential Root Causes]
    D --> E[Strategic Objectives]
    E --> F[Identify Alternative Solutions]
    F --> G[Options Evaluation]
    G --> H[Recommended Solution]
    H --> I[Implementation Planning]
    I --> J[Risk Assessment]
    J --> K[Pilot Evaluation]
    K --> L{Governance Approval}
    L -->|Approved| M[Conditional Wider Implementation]
    L -->|Not Approved| N[Review and Refine]
    N --> H
```

## Strategic Options Evaluated

| Option | Strategic Approach | Primary Focus |
|---|---|---|
| Option 1 | Reliability and DevOps Modernisation | Operational reliability |
| Option 2 | Standards-Based Interoperability Architecture | Clinical data exchange |
| Option 3 | Selective Modular Re-Architecture | Maintainability and scalability |

## Comparative Strategic Evaluation

| Criterion | DevOps | Interoperability | Modular Re-Architecture |
|---|---|---|---|
| Operational reliability | Strong focus | Indirect improvement | Potential improvement |
| Interoperability | Limited direct impact | Strong focus | Potential improvement |
| Initial investment | Relatively lower | Moderate | Relatively higher |
| Implementation complexity | Lower | Moderate | Higher |
| Maintainability | Moderate potential | Integration-focused | Strong potential |
| Strategic decision | Complementary | Recommended pilot | Long-term alternative |

These comparisons represent qualitative academic assessments.

## Recommended Solution

### Option 2 — Standards-Based Interoperability Architecture

The recommended strategy proposes the use of HL7 FHIR, API-based integration, legacy system adapters and clinical terminology mapping to improve clinical information exchange.

The recommendation is conditional on validating the integration inconsistency hypothesis (H1).

A controlled pilot is proposed to evaluate technical feasibility, clinical data accuracy, operational reliability, security and business value before wider implementation.

## Conceptual Solution Architecture

```mermaid
flowchart TD
    A[Hospital Information Systems] <--> D
    B[Laboratory Information Systems] <--> D
    C[Regional Clinical Systems] <--> D

    D[Integration and Transformation Layer]
    D <--> E[HL7 FHIR Service Layer]
    E <--> F[Secure API Gateway]
    F <--> G[Clinical Portal]
    G <--> H[Healthcare Professionals]

    I[Identity and Access Management] -.-> F
    J[Monitoring and Audit Logging] -.-> D
    J -.-> E
    K[Data Governance and Privacy] -.-> E
    K -.-> G

    classDef source fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef integration fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef security fill:#FEF3C7,stroke:#D97706,color:#78350F

    class A,B,C source
    class D,E,F,G,H integration
    class I,J,K security
```

This diagram represents a proposed conceptual architecture, not Orion Health's verified production infrastructure.

## Proposed Implementation Roadmap

The academic report proposes a conditional 24-week pilot.

| Phase | Activity | Timeline |
|---|---|---|
| Phase 1 | Technical Assessment | Weeks 1–4 |
| Phase 2 | Architecture Design | Weeks 5–8 |
| Phase 3 | Pilot Development | Weeks 9–14 |
| Phase 4 | Testing and Validation | Weeks 15–18 |
| Phase 5 | Controlled Deployment | Weeks 19–22 |
| Phase 6 | Pilot Evaluation | Weeks 23–24 |

Progression beyond the initial technical assessment is conditional on evidence supporting H1.

Wider implementation requires successful pilot validation, clinical acceptance, acceptable residual risks and appropriate governance approval.

## Proposed Success Measures

- Successful clinical data exchange rate.
- Integration and interface error rates.
- Clinical data mapping accuracy.
- API response times.
- System availability.
- Integration maintenance effort.
- Clinical user acceptance.
- Security and privacy compliance.

Actual acceptance targets should be agreed with stakeholders following baseline assessment.

## Expected Business Benefits

- Improved healthcare interoperability.
- Reduced integration complexity.
- Improved integration maintainability.
- Improved clinical information accessibility.
- Support for clinical service continuity.
- Reduced potential operational risks.
- Improved readiness for healthcare digital transformation.

These are anticipated benefits rather than measured production outcomes.

## Technical Concepts and Proposed Technologies

| Area | Technologies and Concepts |
|---|---|
| Interoperability | HL7 FHIR, REST APIs |
| Data Exchange | JSON, clinical terminology mapping |
| Architecture | API Gateway, integration layer, modular architecture |
| Security | OAuth 2.0, role-based access control, encryption |
| DevOps | Git, CI/CD, automated testing |
| Monitoring | Prometheus, Grafana, audit logging |
| Project Management | Jira, Microsoft Project |
| Documentation | Markdown, Mermaid, GitHub |

The technologies listed are illustrative candidates requiring technical validation.

## Project Documentation

### Academic Research

- [Full Case Study Report (PDF)](case-study-report/Case%20study%20report%20Jayantha.pdf)
- [Executive Summary](case-study-report/executive-summary.md)
- [Academic References](references.md)

### 01 — Business Analysis

- [Stakeholder Analysis](01-business-analysis/stakeholder-analysis.md)
- [Problem Tree Analysis](01-business-analysis/problem-tree.md)
- [Objective Tree Analysis](01-business-analysis/objective-tree.md)

### 02 — Technical Architecture

- [Option 1 — DevOps Modernisation](02-technical-architecture/option-1-devops-modernisation.md)
- [Option 2 — Interoperability Architecture](02-technical-architecture/option-2-interoperability-architecture.md)
- [Option 3 — Modular Re-Architecture](02-technical-architecture/option-3-modular-rearchitecture.md)

### 03 — Options Evaluation

- [SWOT Analysis](03-options-evaluation/swot-analysis.md)
- [Cost-Benefit Analysis](03-options-evaluation/cost-benefit-analysis.md)
- [Strategic Decision Matrix](03-options-evaluation/decision-matrix.md)
- [Recommended Strategy](03-options-evaluation/recommendation.md)

### 04 — Implementation Planning

- [Implementation Roadmap](04-implementation-plan/implementation-roadmap.md)
- [Success Criteria and KPIs](04-implementation-plan/success-criteria.md)
- [Roles and Responsibilities — RACI Matrix](04-implementation-plan/roles-and-responsibilities.md)

### 05 — Risk Management

- [Risk Register](05-risk-management/risk-register.md)
- [Risk Assessment Matrix](05-risk-management/risk-matrix.md)
- [Risk Mitigation Strategy](05-risk-management/risk-mitigation-strategy.md)

## Professional Skills Demonstrated

### Business Analysis

- Business problem identification
- Stakeholder analysis
- Requirements analysis
- Root cause analysis
- Strategic options evaluation
- Business case analysis
- Requirements traceability
- Acceptance criteria
- Benefits realisation planning

### Technical Analysis

- Systems analysis
- Enterprise architecture concepts
- API integration
- Healthcare interoperability
- Software modernisation
- Technical feasibility assessment
- Software development lifecycle
- DevOps concepts

### Project Management and Governance

- Implementation planning
- Risk assessment
- Risk mitigation
- Project governance
- Responsibility allocation
- Stakeholder communication
- Evidence-informed decision-making

## Research Limitations

- Internal production architecture was not independently verified.
- Actual organisational financial data was unavailable.
- Technical root causes remain hypotheses requiring validation.
- Proposed solutions have not been implemented in production.
- Expected business benefits require controlled pilot evaluation.

## Academic Research and Portfolio Extensions

The original academic report provides the foundation for this case study.

Additional architecture diagrams, weighted decision matrices, numerical KPI targets, requirements traceability, RACI matrices and risk assessments are illustrative portfolio extensions.

These artefacts demonstrate business and technical analysis techniques rather than verified organisational assessments or implemented solutions.

## Author

### Jayantha Kumara

Master of Information Technology — EIT, Auckland, New Zealand

Software Engineering | Web Development | Business Analysis | AI Automation | Digital Transformation

Based in Auckland, New Zealand.

[![Portfolio](https://img.shields.io/badge/Portfolio-ssejayantha.com-blue)](https://ssejayantha.com/)

## Disclaimer

This is an independent academic case study and professional portfolio project.

It is not an official Orion Health or Health New Zealand project and does not imply affiliation with or endorsement by either organisation.

The proposed architectures, strategies and implementation plans are conceptual academic recommendations.

All recommendations require further technical, financial, clinical and organisational validation.

---

**Academic Research | Business Analysis | Healthcare IT | Digital Transformation**

© 2026 Jayantha Kumara.
