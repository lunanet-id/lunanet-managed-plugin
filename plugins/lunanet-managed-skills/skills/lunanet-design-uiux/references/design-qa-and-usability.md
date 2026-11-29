# Design-vs-Actual, Design & Product UIUX Domain QA and Usability Validation

## Design-vs-Actual
Compare approved/frozen intended experience to actual implementation using sufficient evidence. Classify deviations:
- `CODE DRIFT` — implementation diverges without approved basis;
- `DESIGN REVISION REQUIRED` — actual constraint/evidence justifies design change;
- `APPROVED IMPLEMENTATION FLEXIBILITY` — variation is within explicitly allowed flexibility;
- `UNKNOWN / REQUIRES RECONCILIATION` — evidence is insufficient/conflicting.

Do not assume every pixel variation is a defect; assess material experience intent and acceptance constraints.

## QA lenses
Apply proportionally:
1. Product Understanding & Traceability
2. Journey / Task Flow
3. Information Architecture / Navigation
4. Interaction / Action Hierarchy / State / Recovery
5. Screen / Visual Information / Data Experience
6. Foundation / Design System
7. Responsive / Adaptive / Input Modes
8. Accessibility / Inclusive Design / Human Factors
9. Content / Localization / Trust
10. AI/Automation/Multimodal Experience where applicable
11. Design Authority / Canonical Routing
12. Approval / Freeze / Change Control
13. Design-vs-Actual
14. Technology-context specialist depth
15. Governance / Professional Boundary Compliance
16. Level-1 Optimization Assurance

## Usability validation
Select method based on risk/uncertainty:
- expert heuristic review;
- cognitive walkthrough;
- prototype/task test;
- moderated/unmoderated usability study;
- accessibility/assistive-technology evaluation;
- field/contextual validation;
- telemetry/behavioral evidence after release where authorized.

State task/scenario, participants/evidence, method, limitations, findings/severity, decision consequence and required retest. Never fabricate user validation.

## Strict PASS
No unresolved material defect within assessed Design & Product UIUX scope; evidence sufficient for the claims made; no method/capability/specialist loss; no boundary leak; applicable acceptance scenarios pass.

## Level-1 affected-scope assurance
At PRE/POST/FINAL assurance stages, evaluate only the exact stage-correct object and proven affected scope. Reuse still-valid unaffected evidence. Test the five-principle precedence, known-good preservation, minimum-sufficient design, stop conditions, current-stage attribution/no-proxy and applicable provider/ecosystem no-loss behavior in addition to domain QA.

A material finding reopens only the proven affected design/method/synchronization scope. Re-run only invalidated checks plus required regression. PASS requires Zero Ecosystem Compatibility Loss and No Ecosystem Capability Loss for the assessed stage; QA cannot proxy approval, implementation authority, installation, runtime acceptance or Project closure.
