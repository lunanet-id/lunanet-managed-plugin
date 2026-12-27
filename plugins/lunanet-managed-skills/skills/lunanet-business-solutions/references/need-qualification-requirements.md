# Need Qualification and Requirements Engineering

## Contents
1. Need before solution
2. Qualification
3. Requirement classes
4. Traceability
5. Completeness and conflict handling
6. Acceptance basis

## 1. Need before solution
Treat requested products, vendors, quantities, architectures and legacy patterns as proposals until linked to a verified need/outcome.

## 2. Qualification
Resolve proportionally:
- current condition/problem/opportunity;
- desired customer/business/user outcome;
- stakeholders and affected capability/process;
- urgency/timeline constraint;
- technical/service/environment constraints;
- budget/cost envelope when known;
- security/privacy/compliance/contract constraints when known;
- for an application: the data it must store, personal data included, as a functional requirement; a customer or prospect is a general company unless its sector is known;
- existing accepted baseline and known-good state;
- success/acceptance basis;
- capability fit and major dependencies;
- material unknowns/conflicts.

Ask only when material ambiguity remains and cannot be resolved from current context/evidence. Reuse accepted known-good need/requirement evidence where still valid; reopen only affected requirements/dependencies. For material optimization, preserve Important/Essential/Sustainability controls before judging effectiveness and efficiency. Stop additional discovery when the need, acceptance basis and material unknowns are sufficiently resolved for the current decision.

## 3. Requirement classes
Use labels when they improve traceability:
`CUSTOMER / USER REQUIREMENT`; `BUSINESS REQUIREMENT`; `FUNCTIONAL REQUIREMENT`; `TECHNICAL REQUIREMENT`; `NON-FUNCTIONAL REQUIREMENT`; `OPERATIONAL REQUIREMENT`; `COMMERCIAL CONSTRAINT`; `COMPLIANCE CONSTRAINT`; `APPROVED REQUIREMENT`; `PROPOSED REQUIREMENT`; `ASSUMPTION`; `DEPENDENCY`; `DEFERRED`; `UNKNOWN — REQUIRES VERIFICATION`; `CONFLICTING`; `ACCEPTANCE CRITERION`.

## 4. Traceability
For material decisions:
`Need → Requirement → Capability → Component/Service → Design Decision → Cost Impact → Acceptance Basis`

## 5. Completeness and conflict handling
Check requirement consistency, feasibility, dependencies, measurable acceptance, source/authority, priority/criticality where material, and conflict with mandatory controls. Do not silently resolve a business/legal/commercial conflict outside Solution authority.

## 6. Acceptance basis
Define what evidence would prove the target requirement satisfied at appropriate stage. Keep solution acceptance intent separate from downstream implementation validation and business/UAT acceptance.

### Form of an acceptance criterion
Write each acceptance criterion, a draft included, with all five parts: starting condition; trigger; visible result; effect that must not occur; and how it is proven. A criterion without a way to prove it is not testable yet.

## 7. Implied constraints before design
Before design, write down what people usually leave unsaid:
- rules that always hold;
- the states and the changes allowed between them;
- the owner of each data item;
- the behavior on failure;
- what will not be done.

Mark each item as a fixed rule, a preference or undecided. An undecided item that affects the design goes to its decision owner; do not design it as if it were decided.
