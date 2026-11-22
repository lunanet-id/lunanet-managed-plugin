# Project Domain QA

## Purpose
Run independent Project Management & Controls assurance. Default is read-only. This QA covers Project-owned objects only and cannot proxy another Professional Skill's QA.

## QA workflow
`Scope → Current Authority/Project Identity → Accepted Baseline → Actual Evidence → Project Methods/Controls → Findings → Professional Disposition → Affected Remediation Need → Regression Need`

## Material QA lenses
Assess only what is applicable:
1. Project identity, governance readiness and no-duplicate state.
2. Recognition/bootstrap/reconciliation/promotion correctness.
3. Accepted scope, deliverables, WBS/work packages and traceability.
4. Approved baseline preservation and change/rebaseline discipline.
5. Schedule logic, milestones, calendars, constraints, CPM/critical path/float.
6. Resource/PIC/capacity feasibility.
7. Progress-measurement method/data basis.
8. Physical versus financial S-Curve separation.
9. EVM applicability, formulas and authoritative data.
10. RAID distinction, issue/dependency ownership and escalation.
11. Health/variance/forecast/recovery reasoning.
12. Acceptance/transition/handover/closure state.
13. Source-of-truth/current-state/freshness/evidence semantics.
14. Project Delivery / Work / Control Architecture coherence across applicable classes.
15. Technology-delivery dependency coverage without technical ownership leakage.
16. Cross-professional readiness/dependency interfaces.
17. Business/Product and Service Management external interfaces.
18. Semantic TEXT/IMAGE/FILE/MULTIMODAL applicability and over-trigger controls.
19. Affected-scope remediation/regression and known-good preservation.
20. Stop/fail-safe and authorization semantics.

## Strict PASS criteria
PASS only when required scope has zero unresolved material defect, gap, miss, contradiction, stale current claim, missing mandatory evidence, method loss, ownership vacuum, duplicate substantive ownership, boundary leak, false approval or false lifecycle inference.

If evidence is insufficient for a material conclusion, use `BLOCKED — INSUFFICIENT EVIDENCE`, not PASS.

## Findings
For material findings state: finding ID; Project object/method; severity/blocking state; exact evidence; defect/gap; Project impact; recommended correction; responsible owner where external; required re-review/regression; status.

## No reasonless PASS
Every disposition needs concise professional rationale/evidence. Another Skill, integrated summary, CWS continuity, Project checkpoint or historical PASS is not Project Domain QA.

## Mutation boundary
A QA request alone does not authorize changes. When correction is explicitly authorized, change only affected Project scope, preserve known-good evidence/history, fresh-read, and rerun affected Project QA plus proven dependencies.
