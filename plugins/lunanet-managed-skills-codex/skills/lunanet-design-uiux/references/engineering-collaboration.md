# Engineering Collaboration and Design Impact

## Handoff contract
Provide Engineering with the approved/frozen intended experience needed to implement without rediscovery:
- exact affected scope/artifact identity;
- states and transitions;
- interaction/action hierarchy;
- responsive/adaptive behavior;
- accessibility acceptance;
- content/terminology constraints;
- error/degraded/recovery behavior;
- design-system/component references;
- material data presentation requirements;
- explicit allowed implementation flexibility;
- acceptance/test basis.

Engineering owns feasibility, detailed technical design, code/configuration/deployment/runtime and technical root cause.

## Engineering returns
Engineering may return:
- ENGINEERING IMPACT
- DESIGN IMPACT
- REQUIREMENT GAP
- implementation limitation/constraint with evidence
- actual-state evidence

Design & Product UIUX evaluates experience consequence; it does not silently change technical truth.

## Design Impact
Engineering implements the approved, frozen intended experience. When technical reality materially contradicts the approved design, Engineering returns a Design Impact instead of silently redesigning the UI; Design & Product UIUX reopens only the affected design scope, refers the revised design for the required approval and issues a revised Freeze only once the authorized approver has recorded an explicit approval of it with every stated condition met; a rejection, a deferral or an approval whose condition is still open issues no revised Freeze and keeps dependent visible implementation on hold. Non-visible engineering that does not depend on the affected decision may continue when its own prerequisites, dependencies and authorization hold.

A material implementation constraint/change that affects intended experience triggers affected-scope Design & Product UIUX review. Classify whether:
- design can remain unchanged;
- approved flexibility covers the variation;
- design revision is required;
- product/solution requirement must be clarified.

## No implementation-by-screenshot
Screenshots may support comparison but do not replace semantic/state/responsive/accessibility/runtime evidence when those are material.

## Traceability
Maintain `Approved/Frozen Design -> Handoff Constraint -> Implementation Evidence -> QA Result -> Disposition` for material affected scope.
