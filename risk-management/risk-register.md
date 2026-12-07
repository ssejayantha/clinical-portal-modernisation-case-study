
# Risk Register — Clinical Portal Modernisation

## Purpose

This risk register identifies potential technical,
operational, financial, organisational and clinical
risks associated with the proposed standards-based
interoperability implementation.

The assessment uses a qualitative risk management
approach supported by a 5x5 risk matrix.

## Risk Assessment Methodology

Risk Score = Likelihood x Impact

### Likelihood Scale

| Score | Likelihood |
|---|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost Certain |

### Impact Scale

| Score | Impact |
|---|---|
| 1 | Insignificant |
| 2 | Minor |
| 3 | Moderate |
| 4 | Major |
| 5 | Severe |

### Risk Classification

| Score | Risk Level |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Extreme |

## Risk Register

| ID | Risk | Category | Likelihood | Impact | Score | Level |
|---|---|---|---:|---:|---:|---|
| R01 | Legacy system incompatibility | Technical | 4 | 4 | 16 | High |
| R02 | Clinical data mapping errors | Data Quality | 4 | 5 | 20 | Extreme |
| R03 | Clinical service disruption | Operational | 3 | 5 | 15 | High |
| R04 | Security or privacy breach | Security | 3 | 5 | 15 | High |
| R05 | Stakeholder resistance | Organisational | 3 | 3 | 9 | Medium |
| R06 | Budget overruns | Financial | 3 | 4 | 12 | High |
| R07 | Specialist resource shortages | Resource | 3 | 3 | 9 | Medium |
| R08 | Implementation delays | Project | 4 | 3 | 12 | High |
| R09 | Inconsistent FHIR implementation | Interoperability | 4 | 4 | 16 | High |
| R10 | Inadequate performance or scalability | Technical | 3 | 4 | 12 | High |

## Risk Mitigation and Ownership

| ID | Proposed Mitigation | Proposed Risk Owner |
|---|---|---|
| R01 | Compatibility assessment and legacy adapters | Solution Architect |
| R02 | Data validation, terminology mapping and clinical testing | Clinical Governance |
| R03 | Controlled deployment, rollback and recovery procedures | Operations Team |
| R04 | Access controls, encryption, audit logging and security assessments | Security Team |
| R05 | Stakeholder engagement, consultation and training | Business Analyst |
| R06 | Phased investment and financial monitoring | Project Manager |
| R07 | Resource planning and specialist training | Project Manager |
| R08 | Milestone monitoring and dependency management | Project Manager |
| R09 | Agreed FHIR profiles and conformance testing | Integration Team |
| R10 | Performance testing and capacity assessment | Solution Architect |

## Residual Risk Assessment

The following scores represent illustrative target
risk levels after mitigation.

| ID | Initial Score | Target Likelihood | Target Impact | Target Residual Score |
|---|---:|---:|---:|---:|
| R01 | 16 | 2 | 4 | 8 |
| R02 | 20 | 2 | 5 | 10 |
| R03 | 15 | 1 | 5 | 5 |
| R04 | 15 | 1 | 5 | 5 |
| R05 | 9 | 2 | 3 | 6 |
| R06 | 12 | 2 | 4 | 8 |
| R07 | 9 | 2 | 3 | 6 |
| R08 | 12 | 2 | 3 | 6 |
| R09 | 16 | 2 | 4 | 8 |
| R10 | 12 | 2 | 4 | 8 |

Target residual risks must be validated through
testing and specialist assessment before acceptance.

## Risk Monitoring

- Review the risk register weekly.
- Assign ownership for every identified risk.
- Monitor mitigation activities.
- Reassess likelihood and impact.
- Record emerging risks.
- Escalate significant unresolved risks.
- Obtain appropriate risk acceptance approvals.

## Risk Acceptance Principles

Clinical safety and security risks require specialist
assessment and appropriate governance approval.

A numerical risk score alone must not determine
whether a clinical risk is acceptable.

Wider implementation should not proceed when
unacceptable risks or unresolved critical clinical
and security defects remain.

## Limitations

This risk register is an independent academic
assessment.

The risks, scores, ownership assignments and target
residual risk levels are illustrative assumptions.

They do not represent verified Orion Health risks,
actual incidents or approved risk assessments.

