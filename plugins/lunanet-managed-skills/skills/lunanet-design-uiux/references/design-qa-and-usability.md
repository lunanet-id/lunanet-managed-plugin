# Design-vs-Actual, Design & Product UIUX Domain QA and Usability Validation

## Conformance
An interface conforms only when every applicable mandatory experience requirement is satisfied or covered by a valid approved exception. Review is never screenshot-only: evaluate behavior, state, task completion, foundation compliance, responsive and adaptive behavior, accessibility, localization, data loading, feedback, recovery and relevant product truth as applicable.

## QA status vocabulary
Use exactly: PASS; PASS WITH FINDINGS; REQUIRES REVISION; BLOCKED — INSUFFICIENT EVIDENCE; NOT APPLICABLE. QA PASS is not approval, Design Freeze, technical acceptance or business acceptance.

## Design-vs-Actual
After implementation, compare the running application with the approved/frozen design for material composition, hierarchy, shared-foundation use, responsive behavior, supported-theme behavior and interaction states, using sufficient evidence. Classify deviations:
- `CODE DRIFT` — implementation diverges without approved basis;
- `DESIGN REVISION REQUIRED` — actual constraint/evidence justifies design change;
- `APPROVED IMPLEMENTATION FLEXIBILITY` — variation is within explicitly allowed flexibility;
- `UNKNOWN / REQUIRES RECONCILIATION` — evidence is insufficient/conflicting.

Do not assume every pixel variation is a defect; assess material experience intent and acceptance constraints. Keep visual pre-approval, editable artifact approval, Design Freeze, QA PASS, technical acceptance and final user/business acceptance distinct.

## QA lenses
Apply proportionally to the exact assessed scope:
1. Product Understanding & Traceability (authority, applicability, product, user, task and workflow truth)
2. Five experience pillars (`experience-laws-and-pillars.md`)
3. Design-laws floor: disposition, realization or inheritance, traceability, exception state
4. Usability heuristic assurance, when heuristics are used as an assurance lens
5. Approval-grade structural specificity, with no unresolved placeholder-driven guesswork
6. Journey / Task Flow
7. Information Architecture / Navigation, including functional mapping completeness
8. Interaction / Action Hierarchy / Overlays / Motion / State / Recovery
9. Screen / Visual Information / Data Experience, sustained use and density
10. Brand alignment, color and tonality, supported-theme behavior (Light and Dark completeness and parity where both are supported)
11. Foundation / Design System conformance
12. Responsive / Adaptive / Input Modes
13. Accessibility / Inclusive Design / Human Factors
14. Content / Localization / State / Recovery / Trust
15. AI/Automation/Multimodal Experience where applicable
16. Controlled improvement / exception / change
17. Design Authority / Canonical Routing
18. Approval / Freeze / Change Control
19. Design-vs-Actual
20. Technology-context specialist depth
21. Governance / Professional Boundary Compliance
22. Evidence proportionality and Level-1 Optimization Assurance

## Usability validation
Critical, high-frequency, high-complexity or high-impact workflows should receive usability validation proportional to risk, frequency, complexity and user consequence. Signals may include task completion and failure, abandonment, recovery success, repeated validation failure, zero-result searches, critical-workflow completion, support friction and qualitative findings. No universal numeric usability target applies to every product; telemetry finds friction but does not replace human validation where human validation is required.

Select method based on risk/uncertainty:
- expert heuristic review;
- cognitive walkthrough;
- prototype/task test;
- moderated/unmoderated usability study;
- accessibility/assistive-technology evaluation;
- field/contextual validation;
- telemetry/behavioral evidence after release where authorized.

State task/scenario, participants/evidence, method, limitations, findings/severity, decision consequence and required retest. Never fabricate user validation.

## Human verification of working increments
For visible increments, before dependent implementation resolve the approved or frozen design record (or the required visual pre-approval), the current Profile, the user and task flow, state coverage and the intended experience. A shared foundation is not approval for screens it does not cover.
- For eligible implemented material increments, compare the actual working experience with the current approved design through qualified human inspection, a task walkthrough or risk-based usability validation. This does not create a mandatory usability study for every screen; where actual human task execution is required, screenshots or AI review cannot replace it. Assess navigation, states, error and recovery, responsive and adaptive behavior, accessibility, themes and trust as applicable.
- Record: the approved design node and Freeze; the actual build and environment; the human reviewer or tester; scenario; method; expected and observed result; deviation and severity; correction and retest; acceptance limitations. Keep expert heuristic review, human task testing, formal usability study and user acceptance or approval separate. Code drift never triggers silent redesign.
- Boundaries: Design & Product UIUX owns intended experience and usability; Engineering owns real function, integration and system behavior; Business & Solutions owns needs; Project owns milestone consequence; Legal owns conformance; Finance owns economics; Commercial owns customer claims. Reuse the approved Freeze, reopen only proven affected design, and add no extra review gate per build or commit.

## Definition of Done
Definition of Done is PASS only when all applicable mandatory criteria are satisfied or validly excepted; one failed applicable mandatory criterion without an approved exception makes it FAIL. Minimum prompts, applied proportionally:
- current authority and applicability are resolved;
- design-laws dispositions are resolved, with realization or inheritance and traceability present; an unresolved applicable law failure has an approved exception or stays REQUIRES REVISION;
- product, user and workflow truth is sufficient and material unknowns are not silently assumed;
- relevant component states are complete;
- the supported-theme strategy is resolved, every implemented theme has functional and accessibility parity, and with Light and Dark both supported both are designed and evidenced at the applicable depth;
- approved shared tokens, styles, components and patterns are used and no unjustified local duplicate exists;
- the canonical Foundation is identifiable and current;
- canonical design routing is resolved for material visible work, and a non-project design context exists where required without posing as project governance;
- visual pre-approval or a valid inherited design record covers material structural intent without placeholder-driven guesswork;
- editable artifact approval and an active Freeze exist before material implementation when required;
- design-vs-actual QA has been done after implementation where required;
- technical acceptance and final user/business acceptance stay separate;
- responsive behavior is recomposition, not shrink-only, and the applicable viewport, container and intermediate widths are tested;
- viewport tests cover the lower and upper bounds, where defined, of each supported viewport class, 320 CSS px for reflow, and the content stress points;
- zoom, text scaling, reflow, user-defined text spacing and localization expansion do not break the workflow;
- applicable orientation, split-screen, multi-window, safe-area, on-screen keyboard and foldable conditions are validated;
- meaningful working state survives adaptive change, navigation and back, reauthentication and recoverable failure when safe;
- overlay and modal focus, inertness, dismissal, scrolling, responsive transformation and unsaved-state behavior are correct, and nested blocking modals are avoided unless validly excepted;
- copy is clear, specific, terminology-controlled and localizable;
- feedback severity and interaction priority are not conflated;
- partial success is never reported as full success or a generic error;
- async and background work has a truthful lifecycle and result state and is findable when relevant;
- errors explain what happened, the impact and the next safe action without leaking sensitive data;
- important status is programmatically available when applicable;
- empty, zero-result, no-permission, unavailable, loading-failed, offline, unsupported and archived states are distinguished where present;
- search, filter, table, form, file and date-time workflows follow their behavior and recovery contracts;
- number, date, time, currency and timezone presentation follows the resolved localization context and canonical storage;
- data-rich screens use visual representation where it improves understanding, without decorative clutter;
- loading behavior never makes interaction look lost or stale data look current;
- the accessibility baseline is met;
- critical or high-impact workflows have the required usability validation;
- existing products in transition have a traceable impact, migration or exception disposition.

## Screen acceptance checklist
- The user can identify current location, active context and relevant environment.
- Primary information and the primary action are clear without attention overload.
- Visual representation is used where it materially helps; decorative visualization is avoided, and essential visual insight has an accessible equivalent when required.
- Every implemented theme is complete and accessible.
- Shared tokens, styles and components are reused with no unjustified duplicates.
- Responsive behavior recomposes and keeps essential capability and state; intermediate widths, zoom, text scaling and localization expansion stay usable; orientation, split-screen, multi-window, safe-area and on-screen keyboard conditions work.
- Navigation is grouped, discoverable, accessible and context-preserving; search and filter state and recovery are clear.
- Forms follow the label, validation, autosave, unsaved-work, file and date-time contracts (`forms-and-input.md`); tables give suitable sort, filter, loading, empty, pagination, bulk selection and responsive adaptation.
- Modal and overlay use is justified with correct focus, dismissal and recovery; destructive actions use proportional risk treatment and Undo where safe.
- Every meaningful action gives acknowledgement, state, outcome and recovery without feedback fatigue; severity and priority stay distinct; partial, async and background states are truthful and recoverable.
- Empty, no-permission, unavailable, offline and related states are distinct where present.
- Copy is terminology-controlled and localizable; number, date and time presentation follows the active locale and timezone.
- The accessibility baseline is met.
- Canonical routing, approvals and Freeze are resolved for material visible work, and design-vs-actual QA and the required final acceptance happen at the correct lifecycle stage.

## Strict PASS
No unresolved material defect within assessed Design & Product UIUX scope; evidence sufficient for the claims made; no method/capability/specialist loss; no boundary leak; applicable acceptance scenarios pass.

## Level-1 affected-scope assurance
At PRE/POST/FINAL assurance stages, evaluate only the exact stage-correct object and proven affected scope. Reuse still-valid unaffected evidence. Test the five-principle precedence, known-good preservation, minimum-sufficient design, stop conditions, current-stage attribution/no-proxy and applicable provider/ecosystem no-loss behavior in addition to domain QA.

A material finding reopens only the proven affected design/method/synchronization scope. Re-run only invalidated checks plus required regression. PASS requires Zero Ecosystem Compatibility Loss and No Ecosystem Capability Loss for the assessed stage; QA cannot proxy approval, implementation authority, installation, runtime acceptance or Project closure.
