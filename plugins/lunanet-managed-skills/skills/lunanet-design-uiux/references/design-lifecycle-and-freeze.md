# Design Lifecycle, Approval, Freeze and Change

## Material lifecycle
`Resolve Design Authority -> Resolve Canonical Routing -> Understand Product -> Structural Layout Proposal -> User Visual Pre-Approval -> Persist Approved Structure -> Native Editable Design -> Focused Design QA -> User Design Artifact Approval -> Design Freeze ACTIVE -> Engineering Implementation -> Design <-> Actual QA -> Technical Acceptance -> Final User/Business QA -> Closure`.

The lifecycle may be proportionally simplified only when current authority and materiality allow it. Do not collapse distinct approvals.

## Predecessor chain
For material work, design routing keeps this predecessor chain: resolve current authority and applicability -> resolve the Product UI Profile -> resolve the Foundation, including the design-laws floor and supported-theme scope -> resolve or materialize the canonical design-system baseline where applicable, including design-laws realization and dual-theme mapping -> the functional mapping architecture where applicable -> the remaining experience, journey, task, interaction and state elaboration -> structural layout and visual pre-approval -> native editable design -> focused design QA -> design artifact approval -> Design Freeze ACTIVE -> dependent visible, human-experience implementation -> design-vs-actual QA -> the applicable technical, user, business or customer acceptance.

How to read it:
- Design-laws resolution and supported-theme completeness live inside the existing Profile, Foundation, design-system and experience-architecture objects; they add no standalone artifact, QA object or parallel lifecycle.
- The chain governs experience-dependent realization only. It is not a chronology for unrelated platform, backend or infrastructure engineering, which progresses on its own requirements, architecture, dependencies, readiness and authorization.
- It is not a mandatory waterfall: affected Profile, Foundation and experience architecture may iterate while evidence and authority stay controlled. What it forbids is structural or visual design built on an unresolved product-level baseline that would make someone guess the intended experience.

## Distinct states
- Foundation approval
- Structural Visual Pre-Approval
- Editable Design Artifact Approval
- Design Freeze
- Design & Product UIUX QA PASS
- Technical Acceptance
- Final User/Business Acceptance

Technical acceptance is never presented as final user or business acceptance.

## Preparing visual pre-approval
Material structural or compositional design never goes to implementation by guesswork: resolve the structural layout intent through visual pre-approval unless a current approved design record still covers the scope. The approval itself is given by the authorized approver; this method prepares what is approved.
- The design record locks enough structural intent to reconstruct major regions, grouping, ordering, hierarchy, action placement, critical status and consequence placement, editable fields, responsive intent, the applicable design-laws realization and supported-theme intent without later guessing.
- Placeholder labels, records or destinations never satisfy pre-approval when they prevent deterministic assessment of information hierarchy, task and action meaning, state and consequence placement, navigation and context meaning or product truth. Placeholders stay fine for exploratory or low-fidelity work that is truthfully kept below approval grade.
- With Light and Dark both supported, pre-approval and later artifact approval include enough representative dual-theme evidence to prove structural, semantic, hierarchy, interaction-state and accessibility parity; theme modes may replace duplicated frames when they give equivalent deterministic evidence.

## Design Records
A material Design Record should preserve enough product/experience scope, decision/rationale, structure, exact editable artifact pointers, approval state, acceptance constraints and change lineage to prevent rediscovery by guesswork.

## Freeze
Design Freeze means the approved design is the current implementation reference for the frozen scope. The approver is the user who asks for the work; the request to make, continue or build the design is that approval, recorded without asking again (LUN-APV-001 §9.1). It is not Project closure, technical completion or business acceptance. Visible, human-experience implementation in the affected scope waits for explicit artifact approval, recorded by the authorized approver under current Level-1 approval authority with every stated condition met, and an active Freeze (or a recorded valid exception); this never withholds unrelated non-visible engineering whose own prerequisites are met. If an earlier approval cannot be proven or recovered, treat the design as a candidate that needs reconfirmation, never as approved.

## Change after Freeze
For a material requested/required change:
1. stop affected implementation if continuing would create avoidable drift;
2. classify DESIGN IMPACT;
3. resolve new/changed authority and evidence;
4. revise affected design only if justified;
5. run affected design QA/usability validation as applicable;
6. record the user's request for the change as the reapproval (LUN-APV-001 §9.1); when Design started the change itself, show the revised design to the user first;
7. issue the revised Freeze only when that recorded decision is an explicit approval of the revised design with every stated condition met. A rejection, a deferral, an approval whose condition is still open, or no decision issues no Freeze: the affected scope stays on hold, a rejection returns the design to step 4, and the earlier Freeze remains the reference for unaffected scope;
8. return exact implementation constraints to Engineering.

Preserve unaffected approved scope.

## Minor/content changes
Do not over-govern trivial changes, but verify they do not alter interaction consequence, accessibility, state, legal/commercial meaning or Foundation behavior.

## Design decision classification
Classify every material design need:
- an approved existing pattern satisfies it -> REUSE;
- approved configuration satisfies it -> ADAPT / CONFIGURE;
- an extension stays inside the explicit cross-product behavior contract -> EXTEND WITHIN STANDARD;
- it implies a new cross-product rule or pattern outside current rules -> IMPROVEMENT CANDIDATE; do not implement it as local authority;
- a deviation is formally authorized -> APPROVED EXCEPTION within the approved scope;
- a mandatory rule is broken without a valid exception -> NON-CONFORMING.
An AI-generated or other improvement outside current rules is classified as an improvement candidate, a product-level proposal, an exception candidate or another controlled change state before implementation.

## Improvement flow
Material production improvements outside current rules should follow IDENTIFY -> ANALYZE -> CLASSIFY -> REVIEW -> APPROVE/REJECT -> NORMALIZE -> IMPLEMENT; this is a strong default, and a deviation needs an accountable rationale. Bounded non-production experiments may gather evidence only when they are explicitly scoped, isolated, reversible, non-authoritative and cannot silently become production behavior or a local rule.

## Preparing an exception request
An exception is approved by the authorized approver under current Level-1 approval authority, not by this Skill. An exception covers only a design rule held in this Skill. It never waives an obligation from law, regulation, licence, contract, certification or another higher mandatory requirement; such an obligation changes only through its own owner and authority. When one is needed, prepare it with: the rule; the product, screen or component scope; rationale; risk; accountable owner; the approval authority and date to be recorded; compensating control; review or expiry; remediation or migration expectation; evidence. Never use an exception as a permanent accessibility, safety, security or design-system migration bypass without appropriate review.

## Rule changes go to their owner
Versioning, change classification and archiving of the experience rules held in this Skill follow managed-Skill change control under current Level-1 authority, including Director approval of any change in normative effect; this Skill does not version or approve its own rules. When a design decision would change, relax or reinterpret a mandatory experience rule, do not apply it locally: raise it through the improvement flow above to the owner, hold the dependent work that relies on the changed rule, and keep working from the current rule meanwhile.

## Existing product impact review
A new cross-product baseline never automatically authorizes destructive redesign or full technical migration of existing products. Existing products run an impact review when they enter a material UI/UX change, major feature, redesign, migration, major release or another relevant checkpoint. Impact disposition should use, or map clearly to: Already Conforming, Minor Reconciliation, Planned Migration, Approved Exception or Not Applicable. Prioritize migration by risk: accessibility, destructive or high-impact actions, unsaved work and data loss, responsive failure, permission and session behavior, critical task completion, misleading state and recovery gaps normally come before cosmetic drift.

## Preserve, adopt, reconcile
When rules or project status change, still-valid Profiles, Foundations, design routing, container and master identity, design records, approvals, Freezes and actual-state evidence are preserved, adopted or reconciled, not recreated without cause. Promote, don't recreate.
