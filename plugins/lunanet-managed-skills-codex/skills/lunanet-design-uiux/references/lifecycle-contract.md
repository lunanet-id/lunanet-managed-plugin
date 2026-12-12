# Lifecycle Contract

Keep lifecycle objects and assurance stages distinct.

## Managed Skill states
`APPROVED/FROZEN BASELINE != SOURCE != CANDIDATE != PACKAGE != INSTALLED RUNTIME != REGISTRY/COL PROFILE != FINAL ACCEPTANCE`.

A source/candidate PASS proves only the assessed source/candidate. A package PASS proves only package integrity. Installation confirmation proves only that an installation action was reported. Runtime PASS requires actual installed-runtime evidence. Registry/COL synchronization is downstream current-state reconciliation and never substitutes final acceptance.

## Design lifecycle
For material Design & Product UIUX, preserve distinct states:
- Product UI Profile/Foundation approval
- Structural Visual Pre-Approval
- Editable Design Artifact Approval
- Design Freeze
- Design & Product UIUX QA PASS
- Technical Acceptance
- Final User/Business Acceptance

## Affected-scope change
A material change after Freeze:
`STOP affected implementation -> DESIGN IMPACT -> affected UI/UX review -> revise if justified -> explicit approval, with every stated condition met, granted and recorded by the authorized approver (a rejection, a deferral or an approval whose condition is still open keeps the hold; a rejection returns to revision) -> revised Freeze issued on that recorded approval -> Engineering resumes`.
Do not reopen unrelated accepted scope without proven dependency.

## Evidence inheritance
Prior evidence may be reused only when still valid for the current object/stage. `PRIOR PASS != CURRENT PASS`.

## Skill QA stage objects
- Candidate PRE: actual candidate/source against frozen baseline, current authority, applicable contract/reference basis and lineage.
- POST: actual installed runtime against baseline, source, package, runtime resources/behavior and current authority.
- FINAL: synchronized actual state against baseline, source/package/runtime, Registry/COL/release, POST evidence and current authority.

No stage may proxy a later stage.
