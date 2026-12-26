# Engineering Domain QA

Use this reference for bounded professional Engineering review, audit-style assessment, candidate validation, or engineering quality evaluation.

## Default behavior
QA is read-only unless separate mutation authority exists:

`Read → Analyze → Findings → Recommendations → Stop`.

`QA REQUEST != MUTATION AUTHORIZATION.`

## QA lenses
Activate only applicable lenses:
- authority and intended/actual baseline coherence;
- implementation correctness;
- architecture/contract conformance;
- platform/version/dependency compatibility;
- code/config maintainability;
- shared-foundation reuse, consumers, isolation, lifecycle;
- security and IAM implementation;
- data model, migration, integrity, concurrency;
- API/SDK/integration contract and failure behavior;
- network/wireless/infrastructure/system state;
- cloud/container/IaC/release/deployment integrity;
- reliability, resilience, capacity;
- observability and operational readiness;
- performance/optimization evidence;
- backup/restore/recoverability;
- source-control/worktree/provenance;
- evidence and acceptance semantics.

## Status
Use one:
- `PASS`
- `PASS WITH FINDINGS`
- `REQUIRES REVISION`
- `BLOCKED — INSUFFICIENT EVIDENCE`
- `NOT APPLICABLE`

Do not return PASS when a mandatory Engineering domain remains unresolved or materially unproven.

## Finding format
For material findings, use proportionally:
- Finding ID
- Domain
- Severity
- Blocking: YES/NO
- Basis/Evidence
- Finding
- Impact
- Recommendation
- Responsible Domain / Handoff
- Status

Classify basis when useful as `MANDATORY AUTHORITY GAP`, `APPROVED BASELINE CONTRADICTION`, `ACTUAL-STATE CONTRADICTION`, `PROFESSIONAL QUALITY GAP`, or `RECOMMENDED ENHANCEMENT`.

## Cross-Skill QA boundary
Engineering may coordinate Engineering QA for an engineering-primary artifact/work product, but it must not claim Solution, Project, Design & Product UIUX, Document, Legal, Finance, or another specialist QA unless that specialist/method was actually applied with sufficient context.

When another specialist is required but unavailable, state `SPECIALIST REVIEW NOT PERFORMED / REQUIRES APPLICABLE SPECIALIST REVIEW`. Do not silently transfer ownership to Engineering.

If technical findings materially affect another owner's accepted state, return `SOLUTION IMPACT`, `PROJECT IMPACT`, `DESIGN IMPACT`, `REQUIREMENT GAP`, `DOCUMENT / ARTIFACT IMPACT` or `DOMAIN INTERFACE FINDING` as applicable.

## Acceptance semantics
Engineering QA may establish technical acceptance only within its evidence boundary. Do not convert it into Director approval, business acceptance, Design & Product UIUX approval, project closure, legal/commercial acceptance, merge/release/deploy authority, or another lifecycle state.


## Strict QA contract
Review, technical validation, Engineering Domain QA, human approval, user/business acceptance and Independent Auditor assurance are distinct.

Material QA output includes Review Scope; Baseline/Current State; Change/Actual Result or assessed target; Finding; Recommendation/Challenge; Required Adjustment; Residual Concern; Evidence Basis; QA Disposition. Generic reasonless `PASS` is incomplete. `INSUFFICIENT EVIDENCE != PASS`.

Report the §13 disposition and the impact level (LUN-AI-001 §4.3); see LUN-SKG-COL-001.

## Level-2 method text
Load `references/l2-cds-quality-handoff.json` when a technical capability is handed to a human for testing or verification.
Load `references/l2-ctw-regression-classes.json` when checking technical work controls for regression.
