# Sizing and Technology Evaluation

## Sizing method
Use:
`Input → Formula/Logic → Unit → Result → Headroom → Deployable Rounding → Sanity Check`

Rules:
- keep units consistent;
- state material assumptions;
- separate theoretical maximum, expected load, design capacity and reserve;
- use consequence/variability/growth/service-appropriate headroom rather than a universal factor;
- round to physically/licensably deployable quantities;
- reconcile component limits and totals;
- run sensitivity where one assumption dominates;
- keep calculations distinct from external facts;
- require downstream technical verification before installation/safety claims where high-consequence physical/electrical decisions are involved.

## Technology/component/service evaluation
Use:
`Requirement → Required Spec/Class → Compatibility → Candidate → Lifecycle/Support → Cost/Value → Recommendation`

Assess only material dimensions: requirement fit, interoperability, capacity/performance, lifecycle/EOL/EOS/support, operational complexity, security/compliance implications, vendor dependency/lock-in, regional availability/lead time, technical cost/value, maintainability and replacement.

Vendor/marketplace claims are evidence to verify, not design authority.

## Technical Solution Composition
Use the universal concept `Technical Solution Composition`. It may include hardware/material, software/services, cloud/DC resources, licenses/subscriptions, external providers, integrations/APIs, security/identity services, readiness dependencies and operations/managed-support dependencies. Use BoM/BoQ when physical quantities are central; do not force BoM language on service/platform solutions.
