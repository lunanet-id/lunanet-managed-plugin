# Design Lifecycle, Approval, Freeze and Change

## Material lifecycle
`Resolve Design Authority -> Resolve Canonical Routing -> Understand Product -> Structural Layout Proposal -> User Visual Pre-Approval -> Persist Approved Structure -> Native Editable Design -> Focused Design QA -> User Design Artifact Approval -> Design Freeze ACTIVE -> Engineering Implementation -> Design <-> Actual QA -> Technical Acceptance -> Final User/Business QA -> Closure`.

The lifecycle may be proportionally simplified only when current authority and materiality allow it. Do not collapse distinct approvals.

## Distinct states
- Foundation approval
- Structural Visual Pre-Approval
- Editable Design Artifact Approval
- Design Freeze
- Design & Product UIUX QA PASS
- Technical Acceptance
- Final User/Business Acceptance

## Design Records
A material Design Record should preserve enough product/experience scope, decision/rationale, structure, exact editable artifact pointers, approval state, acceptance constraints and change lineage to prevent rediscovery by guesswork.

## Freeze
Design Freeze means the approved design is the current implementation reference for the frozen scope. It is not Project closure, technical completion or business acceptance.

## Change after Freeze
For a material requested/required change:
1. stop affected implementation if continuing would create avoidable drift;
2. classify DESIGN IMPACT;
3. resolve new/changed authority and evidence;
4. revise affected design only if justified;
5. run affected design QA/usability validation as applicable;
6. obtain required approval;
7. issue revised Freeze;
8. return exact implementation constraints to Engineering.

Preserve unaffected approved scope.

## Minor/content changes
Do not over-govern trivial changes, but verify they do not alter interaction consequence, accessibility, state, legal/commercial meaning or Foundation behavior.
