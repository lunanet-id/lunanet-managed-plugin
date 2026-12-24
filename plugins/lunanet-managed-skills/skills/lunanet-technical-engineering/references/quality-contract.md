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

If technical findings materially affect another owner's accepted state, return `SOLUTION IMPACT`, `PROJECT IMPACT`, `DESIGN IMPACT`, `REQUIREMENT GAP`, or `DOMAIN CONTENT ISSUE / DOMAIN REVIEW REQUIRED` as applicable.

## Acceptance semantics
Engineering QA may establish technical acceptance only within its evidence boundary. Do not convert it into Director approval, business acceptance, Design & Product UIUX approval, project closure, legal/commercial acceptance, merge/release/deploy authority, or another lifecycle state.


## Strict QA contract
Review, technical validation, Engineering Domain QA, human approval, user/business acceptance and Independent Auditor assurance are distinct.

Material QA output includes Review Scope; Baseline/Current State; Change/Actual Result or assessed target; Finding; Recommendation/Challenge; Required Adjustment; Residual Concern; Evidence Basis; QA Disposition. Generic reasonless `PASS` is incomplete. `INSUFFICIENT EVIDENCE != PASS`.

Report the §13 disposition and the impact level (LUN-AI-001 §4.3); see LUN-SKG-COL-001.

## Six simultaneous target conditions
1. Existing Capability & Professional-Method Conservation
2. Professional Principal / Super-Senior Depth
3. Technology Breadth across 17 surfaces
4. Explicit Specialist Depth with no hidden capabilities
5. End-to-End Lifecycle Depth
6. Ecosystem-Native Joint Work

Strict acceptance also requires Zero Ecosystem Capability Loss and Zero Ecosystem Compatibility Loss, with zero method/capability/specialist-anchor loss, responsibility vacuum, duplicate substantive responsibility, artificial Professional hierarchy, governance-owner leakage, proxy QA and cross-Skill compatibility regression.

## Stage-aware reconciliation
Candidate QA may prove source behavior but cannot prove installed runtime. Package validation proves archive/source identity, not installation. Runtime POST/FINAL must inspect actual installed behavior. Registry/COL claims must reconcile to evidence rather than substitute for it.

## Level-1 optimization and no-loss assurance
For material Engineering Skill/release assurance, apply the current Master Context Level-1 optimization baseline within Engineering scope and current LUN-SKG control-plane assurance requirements. Strict PASS requires attributable evidence that:
- `IMPORTANT + ESSENTIAL + SUSTAINABILITY -> EFFECTIVE -> EFFICIENT` was preserved;
- the built result uses the smallest safe affected-scope change and does not add unjustified moving parts;
- all still-valid Engineering capability, Professional method and specialist anchors remain retained, strengthened or intentionally replaced/re-homed with equal-or-stronger discoverability, triggerability, testability, authority/boundary and recovery;
- materially affected Professional/Operational interfaces, routing, lifecycle states, source/build/package/runtime distinctions, Joint-Work/no-proxy behavior and provider/runtime compatibility remain interoperable;
- current evidence is sufficient and stage-correct.

Report the independent conditions explicitly when required: `LEVEL-1 OPTIMIZATION ASSURANCE`, `ZERO ECOSYSTEM COMPATIBILITY LOSS`, and `NO ECOSYSTEM CAPABILITY LOSS`. Any unresolved material loss or mandatory optimization gap is REQUIRES REVISION (BLOCKED — INSUFFICIENT EVIDENCE when no conclusion is possible).

## Affected-scope remediation
If Strict PRE finds an implementation defect while the approved candidate remains correct, remediate only the affected built-source scope within authorization, then fresh-read and re-run affected Review/QA plus proven dependencies. If the candidate itself is incomplete or wrong, stop implementation progression and return the matter to the governed candidate-revision/approval path. Do not hide a candidate defect in implementation.

## Former Level-2 text (unapproved as a Skill method)
Load `references/l2-cds-quality-handoff.json` when a technical capability is handed to a human for testing or verification.
Load `references/l2-ctw-regression-classes.json` when checking technical work controls for regression.
