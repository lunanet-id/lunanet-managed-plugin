# Business Case, Business Process Requirements & Service Specification

Extends `business-analysis-presales.md` and `solution-options-productization.md` for the business side of Business & Solutions. Commercial keeps market, demand, price and commitment; Finance keeps financial viability; the technical owner keeps actual service parameters.

## Invariants

- BUSINESS CASE (non-financial) != FINANCIAL VIABILITY.
- REQUESTED PRODUCT / QUANTITY != VERIFIED NEED.
- CATALOG ENTRY != APPROVED PRICE OR COMMERCIAL OFFER.

## Customer requirement record

Before solution work, the requirement record is complete enough to decide: customer and legal entity, sites and service recipients, contact roles, business objective, requested service, capacity, target time, budget indication, contract expectation and special terms. A missing material field is returned as REQUIREMENT GAP rather than assumed.

## Business process requirements

- Map the customer or internal process the solution must serve: actors as functions (not organization positions), steps, decisions, handoffs, exceptions and evidence produced.
- Derive functional, operational and acceptance requirements from the process; each requirement keeps its trace to the process step and the business objective.
- Identify where the process crosses peer domains (offer, order, acceptance, billing, support) and return typed impacts instead of designing their part.

## Non-financial business case

- Problem and outcome, value drivers (service quality, risk reduction, time-to-value, operability, scalability, strategic fit), options considered, recommended option and its trade-offs, dependencies, risks and acceptance intent.
- Technical cost/value inputs are labeled as inputs for Finance; no margin, payback or viability conclusion is stated here.

## Need test before building

- Open the requirement of a requested feature or product, a draft included, with: for whom it is, how they do the work today, the smallest evidence that is enough to decide, and the measure of success. Write what is not known as a question.
- "Do not build" is always one of the options the answer names, with its own consequences. Compare it on the same basis as the others.

## Service specification and catalog

- Service specification per service family and delivery model (recurring, subscription/license, project/one-time, hybrid): scope, components, options, technical parameters as target values, prerequisites, exclusions, support scope, SLA basis (target, not commitment), acceptance test intent and dependencies.
- Separate the one-time part (installation, devices, project work) from the recurring or subscription part (service, license, usage, managed support) so each can be accepted and billed independently.
- Catalog entries keep version, effective date and the specification they point to; a change creates a new version and leaves history intact.
- Standard versus custom: a standard catalog item can follow policy; a custom request needs the full requirement, solution and readiness path.

## Survey and assessment scope

- Define what a survey must establish for the decision: site, access, power, space, cabling or path, existing assets, network or service readiness, safety constraints and implementation risk.
- The technical owner performs the survey and returns actual findings; findings that contradict the requirement or target specification reopen only the affected requirement or design.
