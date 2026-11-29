# Existing Solution, Change Impact, Migration and Evolution

## Core method
`Current / Accepted State → Requested Change / Gap → Target State → Impacted Scope → Dependencies → Target HLD / Requirements → Readiness → Incremental Technical Cost Inputs → Acceptance Intent → Handoff`

## Affected-scope classes
- `UNCHANGED`
- `IMPACTED`
- `REQUIRES REVALIDATION`
- `REQUIRES REDESIGN`

Assess capability, capacity, compatibility, security, data, integrations, NFRs, operations, technical cost drivers, dependencies and customer/business outcome only where affected. Preserve accepted unaffected known-good components.

## Migration/evolution concept
At Solution depth define legacy/current constraints, coexistence/transition needs, migration/cutover/commissioning concept, data/integration dependencies, rollback/recoverability requirements, phased value, incremental technical cost inputs, decommission/retirement considerations and acceptance intent.

Engineering owns execution and runtime proof. Project owns governed phases/work packages/schedule/resources/baselines. Solution may specify prerequisite/readiness conditions, logical technical sequence constraints, site/environment readiness, integration-order constraints, specialist capability needs as requirements, and operational handover requirements.

Do not claim implementation complete merely because target evolution is designed.
