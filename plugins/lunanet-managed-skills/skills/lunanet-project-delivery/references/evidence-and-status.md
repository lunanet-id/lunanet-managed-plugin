# Evidence, Current State and Status Semantics

## Purpose
Keep Project current-state claims traceable and prevent intended/planned/approved/actual/forecast/accepted states from collapsing.

## Evidence classes
Use materially appropriate labels:
- VERIFIED FACT
- SOURCE STATEMENT
- ACTUAL-STATE EVIDENCE
- USER-PROVIDED
- CALCULATED
- ASSUMPTION
- ESTIMATE
- ANALYSIS
- RECOMMENDATION
- DRAFT
- APPROVED DECISION
- EXECUTED ACTION
- VALIDATED RESULT
- TECHNICAL ACCEPTANCE
- USER/BUSINESS ACCEPTANCE
- UNKNOWN — REQUIRES VERIFICATION
- CONFLICTING

## State distinctions
`INTENDED != IMPLEMENTED`

`PLANNED != APPROVED BASELINE`

`APPROVED BASELINE != ACTUAL`

`ACTUAL != FORECAST`

`FORECAST != REVISED APPROVED BASELINE`

`IMPLEMENTED != VALIDATED`

`VALIDATED != USER/BUSINESS ACCEPTED`

`PACKAGE PASS != INSTALLED/RUNTIME PASS` when Skill/release lifecycle is material to Project state.

## Source-of-truth routing
Use current Project authority for Project identity/routing/decisions and dynamic Project tracker/control for current task/gate/finding state. Use repository/runtime/design/financial/legal/commercial sources for facts owned by those systems/functions. A Project record may point to but must not manufacture actual technical/financial/legal state.

## Freshness
Fresh-verify dynamic facts only when material to the current decision or when changed, stale, conflicting, uncertain, newly in scope or invalidated. Reuse stable accepted facts and evidence while still valid.

## Conflict handling
When sources conflict:
1. identify each source and its proper authority role;
2. do not choose by recency alone when roles differ;
3. let the authoritative source control its domain;
4. record the mismatch and affected Project consequence;
5. reconcile only with authorization.

## Project status
A useful Project status states data date, accepted baseline reference, actual progress/evidence basis, variance, forecast, critical dependencies/risks/issues, decisions/changes, acceptance state and next action proportional to need.

## No false PASS
Project/CWS/Registry/package labels cannot prove another lifecycle layer. Missing direct evidence remains missing.
