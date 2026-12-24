# Corporate / Internal Operations Solution

Lens for LUNANET internal operations (corporate scope): internal processes, the authorization model and internal systems. Customer-facing service, offer and customer-project work stay with the other lenses. The lens adds no Professional, hierarchy or approval authority.

Reuse, do not restate: need and requirement classes → `need-qualification-requirements.md`; process mapping and non-financial case → `business-case-service-spec.md`; options → `solution-options-productization.md`; data/application/API HLD → `architecture-data-integration.md`; identity HLD → `architecture-edge-security.md`; change and migration → `existing-solution-and-evolution.md`; interfaces and typed returns → `ownership-boundary.md`.

## Invariants
- APPROVAL MATRIX STRUCTURE != APPROVED LIMITS.
- ROLE MODEL DESIGNED != ACCESS GRANTED != ACCESS REVIEWED.
- URGENT PATH != SKIPPED CONTROL.
- INTERNAL SYSTEM TARGET STATE != IMPLEMENTED SYSTEM.
- Structure only: limit values, SoD rulings, names, persons and company data come from the owning function; a missing value is `VALUE REQUIRED` with its owner.

## 1. Authorization model: roles, permissions, approval limits, SoD
1. Duty catalog: per internal process step, the duties initiate, verify, approve, execute, record, reconcile; actors as functions, not positions.
2. Roles: bundles of duties; one role per function need; no role holds a duty only for convenience.
3. Permissions: role → system object → action (view, create, change, approve, export, administer); data scope (entity, unit, own records).
4. Approval matrix structure: dimensions transaction type, value band (slot), scope, approver function, escalation, delegation with substitute and time bound, matters reserved to Director. Bands and limits are `VALUE REQUIRED — FIN / Director`.
5. SoD matrix: incompatible duty pairs per process; FIN rules which pairs are mandatory, LEG adds legal constraints. Where headcount prevents separation, state the compensating control requirement (independent review, log review, dual record); acceptance of the gap is a Director decision.
6. Access lifecycle requirements: joiner, mover, leaver triggers from the HR record; periodic access review; privileged and emergency access with logging and after-the-fact review.
Output: role/permission model, approval matrix and SoD matrix with empty value slots, compensating-control requirements, typed impacts. ENG implements; FIN and Director supply values; LEG checks conformance.

## 2. Non-employee access requirements (support)
LEG owns the basis and obligations; BS states requirements; ENG implements.
- Populations: contractors, outsourced staff, partners/resellers, vendors, auditors, service and automated identities. Each is a separate identity class, never merged with employee identities.
- Each account: accountable internal sponsor, basis reference supplied by LEG (agreement or engagement), end date, least privilege, no approval duty unless the authority grants it.
- Offboarding tied to engagement end or sponsor change; periodic review; activity logging.
- Acceptance of terms before access, where LEG requires it, is a requirement on the access flow; its content is not designed here.

## 3. Order lifecycle, urgent order, emergency restoration
Model the internal order process as states, gates and records:
`request → qualification → registration → solution/feasibility → authorization → fulfilment → activation and acceptance → ready for billing → change / renewal / termination → closure`.
- Per state: entry criteria, owning function, record produced, exit evidence. DOC registers and classifies the order and runs the Ready for Billing gate; COM owns the customer commitment; FIN the billing and financial treatment; PRJ or ENG fulfilment.
- Urgent order: who may declare it and on what evidence; which steps run in parallel; which gates never compress (authorization, security, legal basis, record of the decision); deferred records completed within a period set by the authority (`VALUE REQUIRED`).
- Emergency restoration: restores an existing accepted service to known-good; not a new order, scope or price change. Requirements: trigger, authorized declarer, bounded action set, record, ENG root cause, conversion to a normal change if the fix stays.
- Time targets come from Service Management authority or COM as inputs, not set here.
Output: lifecycle model, gate list, urgent and restoration rules as requirements, system requirements for the internal platform, typed impacts to PRJ, COM, FIN, DOC, ENG.

## 4. Internal systems: HR/ESS and finance/ERP
Method: internal process → capability map → requirements → options (`BUILD / BUY / INTEGRATE / HYBRID`) → target HLD → integration and data ownership → migration concept → acceptance intent.
- HR/ESS capability areas: employee and organization data, attendance (biometric data needs LEG data-protection input and a DPIA), leave and requests, recruitment to onboarding, talent, employee analytics. HR data content and records: DOC; personal-data rules: LEG.
- Finance/ERP capability areas: ledger, payables, receivables and billing interface, procurement, assets, budget, payroll interface. Treatment, controls and charts: FIN.
- Integration: HR record as identity and access trigger; HR to payroll to ledger; order to billing; one named source of truth per data domain, agreed by its owner.
- Option criteria in addition to the general method: configuration over customization, local tax and payroll fit (FIN and LEG input), data residency and protection (LEG), fit with the internal portal and identity, exit and data export.
- An internal system that may need electronic-system registration: return `LEGAL / COMPLIANCE REVIEW REQUIRED`; registration and the reporting portal remain with the Director.

## 5. Support to peer-owned capabilities
| Area | BS contribution | Pointer |
|---|---|---|
| Internal portal, login, My Work | capability decomposition, identity and integration requirements | §1, `architecture-data-integration.md` |
| HR employee and organization data | data domains, ownership, source-of-truth requirements | §4 |
| Recruitment to onboarding | process requirements, access-provisioning trigger | §1, §4 |
| Talent, employee services, analytics | requirements, reporting data architecture | §4 |
| Finance/ERP | requirements, target HLD, options | §4 |
| Service catalog, profile, sector attributes, tender channels | catalog and specification structure; content stays COM/DOC | `business-case-service-spec.md` |
| Requirement and document baseline | requirement baseline and trace; document control stays DOC | `need-qualification-requirements.md` |

## Boundaries
- AI ceiling: READ, ANALYZE, DRAFT, PROPOSE.
- HR authority not yet assigned: return `BUSINESS / PRODUCT AUTHORITY DECISION REQUIRED`; do not assign it.
- No limit values, SoD rulings, policy, contract terms, legal conclusions or implementation.
