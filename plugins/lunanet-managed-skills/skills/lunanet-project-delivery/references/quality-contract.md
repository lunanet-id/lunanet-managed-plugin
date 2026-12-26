# Project Quality Contract

## Distinctions
- Review identifies issues/opportunities; Project Domain QA is formal own-domain assurance.
- Project Domain QA does not approve a baseline/change/gate/deliverable.
- Schedule completeness does not prove schedule credibility.
- A health indicator does not prove its source data.
- A tool/formula succeeding does not prove authoritative inputs.
- Insufficient evidence is not PASS.

## Evidence standard
For material Project claims, identify current Project identity, applicable baseline, evidence source/cut-off, assumption/estimate status, approval state and freshness where they affect the conclusion.

Evidence labels: `evidence-and-status.md`.

## Strict assurance threshold
A strict PASS requires zero unresolved material defect/gap/miss/contradiction in required Project scope, including:
- identity/governance/no-duplicate integrity;
- scope/WBS/baseline traceability;
- schedule/dependency/CPM credibility;
- resource feasibility;
- progress/S-Curve/EVM data integrity where used;
- RAID/change/recovery integrity;
- acceptance/transition/closure integrity;
- source-of-truth/current-state integrity;
- Project Architecture coherence;
- professional-boundary and readiness-input integrity;
- semantic/multimodal applicability and over-trigger controls.

## Finding dispositions
Use: `PASS`, `PASS WITH FINDINGS` only when current authority permits non-blocking findings, `REQUIRES REVISION`, `BLOCKED — INSUFFICIENT EVIDENCE`, or `NOT APPLICABLE` after an actual bounded assessment.

For strict gate assurance, follow the stricter current acceptance requirement; do not use non-blocking labels to bypass a zero-unresolved-material threshold.

## Remediation and regression
Remediate the smallest affected Project scope. Preserve known-good unrelated work. Re-review changed scope plus proven dependencies. A defect in Project control does not automatically reopen technical/design/commercial work, and vice versa.

## Currentness
Fresh-verify dynamic/current facts when a material decision depends on them. Reuse stable accepted context while still valid. Do not rediscover by default.

## Reasoned QA
Every QA disposition needs a professional reason/evidence basis. Silence, inferred participation, another Skill's QA, Project records, CWS labels or package status do not substitute for required Professional QA.

Report the §13 disposition and the impact level (LUN-AI-001 §4.3); see LUN-SKG-COL-001.
