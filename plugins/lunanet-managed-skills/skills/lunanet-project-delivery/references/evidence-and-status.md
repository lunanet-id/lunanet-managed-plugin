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

## Source-of-truth routing
Use current Project authority for Project identity/routing/decisions and dynamic Project tracker/control for current task/gate/finding state. Use repository/runtime/design/financial/legal/commercial sources for facts owned by those systems/functions. A Project record may point to but must not manufacture actual technical/financial/legal state.

The Project hub and the system map in the vault say where things are and which rules apply; status, progress and Project decisions are read from the tracker. A shared component of the Project is registered in the tracker as a work item with the label `shared-component`, so that other members and AI applications find it while it is still being built. The label means that it is meant for reuse. It does not prove that the component works or is accepted.

## Freshness
Fresh-verify dynamic facts only when material to the current decision or when changed, stale, conflicting, uncertain, newly in scope or invalidated. Reuse stable accepted facts and evidence while still valid. A pointer taken from a code index names the repository, the commit (`index_sha`) and the index status when it was read; `STALE` or `MISSING` does not support a current-state claim.

## Conflict handling
When sources conflict:
1. identify each source and its proper authority role;
2. do not choose by recency alone when roles differ;
3. let the authoritative source control its domain;
4. record the mismatch and affected Project consequence;
5. reconcile only with authorization.

## Project status
A useful Project status states data date, accepted baseline reference, actual progress/evidence basis, variance, forecast, critical dependencies/risks/issues, decisions/changes, acceptance state and next action proportional to need.

## Nothing left in a comment
Before a work item is closed, each decision, finding and follow-up in its description and comments is done, has its own work item, or is recorded as rejected with the reason. A follow-up that exists only in a comment, chat or checkpoint is not controlled work.

## No false PASS
Project/CWS/package labels cannot prove another lifecycle layer. Missing direct evidence remains missing.
