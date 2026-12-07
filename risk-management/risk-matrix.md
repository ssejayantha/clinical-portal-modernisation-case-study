

# Risk Assessment Matrix

## Purpose

The 5x5 risk matrix evaluates potential implementation
risks associated with the proposed Clinical Portal
interoperability modernisation initiative.

The matrix supports risk prioritisation, mitigation
planning and risk-based governance decisions.

## Risk Assessment Formula

Risk Score = Likelihood x Impact

## Risk Classification

| Score | Classification | Proposed Response |
|---|---|---|
| 1-4 | Low | Monitor |
| 5-9 | Medium | Manage and review |
| 10-16 | High | Prioritise mitigation |
| 17-25 | Extreme | Immediate assessment and treatment |

## 5x5 Risk Matrix

| Likelihood / Impact | 1 - Insignificant | 2 - Minor | 3 - Moderate | 4 - Major | 5 - Severe |
|---|---|---|---|---|---|
| 5 - Almost Certain | 🟡 5 | 🟠 10 | 🟠 15 | 🔴 20 | 🔴 25 |
| 4 - Likely | 🟢 4 | 🟡 8 | 🟠 12 (R08) | 🟠 16 (R01, R09) | 🔴 20 (R02) |
| 3 - Possible | 🟢 3 | 🟡 6 | 🟡 9 (R05, R07) | 🟠 12 (R06, R10) | 🟠 15 (R03, R04) |
| 2 - Unlikely | 🟢 2 | 🟢 4 | 🟡 6 | 🟡 8 | 🟠 10 |
| 1 - Rare | 🟢 1 | 🟢 2 | 🟢 3 | 🟢 4 | 🟡 5 |

### Legend

- 🟢 Low Risk
- 🟡 Medium Risk
- 🟠 High Risk
- 🔴 Extreme Risk

## Identified Risks

| ID | Risk | Score | Classification |
|---|---|---:|---|
| R01 | Legacy system incompatibility | 16 | High |
| R02 | Clinical data mapping errors | 20 | Extreme |
| R03 | Clinical service disruption | 15 | High |
| R04 | Security or privacy breach | 15 | High |
| R05 | Stakeholder resistance | 9 | Medium |
| R06 | Budget overruns | 12 | High |
| R07 | Specialist resource shortages | 9 | Medium |
| R08 | Implementation delays | 12 | High |
| R09 | Inconsistent FHIR implementation | 16 | High |
| R10 | Inadequate performance or scalability | 12 | High |

## Risk Profile

| Classification | Initial Risks | Target Residual Risks |
|---|---:|---:|
| Extreme | 1 | 0 |
| High | 7 | 1 |
| Medium | 2 | 9 |
| Low | 0 | 0 |
| Total | 10 | 10 |

## Risk Prioritisation

### Extreme Risk

R02 - Clinical data mapping errors

Incorrect mapping of clinical information may affect
data accuracy and clinical decision-making.

Proposed mitigation includes terminology mapping,
automated validation, clinical expert review and
controlled integration testing.

### High Risks

High-priority risks include:

- Legacy system incompatibility.
- Clinical service disruption.
- Security and privacy breaches.
- Budget overruns.
- Implementation delays.
- Inconsistent FHIR implementation.
- Inadequate performance and scalability.

These risks require assigned ownership, mitigation
planning and continuous monitoring.

### Medium Risks

- Stakeholder resistance.
- Specialist resource shortages.

These risks require stakeholder engagement,
resource planning and regular review.

## Risk-Based Decision-Making

The risk matrix supports prioritisation but does
not replace specialist clinical safety, privacy
or security assessments.

Implementation decisions should consider:

- Initial and residual risk levels.
- Effectiveness of mitigation measures.
- Clinical safety requirements.
- Operational readiness.
- Stakeholder acceptance.
- Governance approval.

## Risk Acceptance

Unresolved extreme risks and unacceptable clinical
or security risks should prevent wider deployment.

Residual risks must be assessed and approved by
appropriate authorised stakeholders.

## Related Documentation

- [Risk Register](risk-register.md)
- [Risk Mitigation Strategy](risk-mitigation-strategy.md)
- [Implementation Roadmap](../04-implementation-plan/implementation-roadmap.md)
- [Success Criteria](../04-implementation-plan/success-criteria.md)

## Limitations

Risk scores and classifications represent illustrative
academic assessments rather than verified organisational
risk data.

Target residual risks are proposed outcomes and have
not been validated through actual implementation.
