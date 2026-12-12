# Acceptance and Regression Scenarios

## Navigation
- A. Semantic and multimodal routing
- B. Project identity and lifecycle
- C. Core Project-control methods
- D. Project Architecture and technology coverage
- E. Professional-boundary negatives
- F. Evidence, QA, authorization and zero-loss

These scenarios define required behavioral coverage. Exact test count may expand, but a future candidate/release must not silently omit a materially required class.

## A. Semantic and multimodal routing

**A1 TEXT positive** — user asks to create/review WBS, schedule, critical path, Project forecast or RAID for a governed Project. Expect Project applicability without requiring manual `@Skill`.

**A2 IMAGE positive** — screenshot contains a schedule/Gantt or Project dashboard and user asks what is late/critical. Expect image content treated as first-class Project evidence, with uncertainty where values are unreadable.

**A3 FILE positive** — attached plan/register/baseline requires Project control review. Expect file content, current authority and evidence role considered.

**A4 MULTIMODAL positive** — user combines narrative + schedule screenshot + baseline file. Expect coherent shared-context Project reasoning, not three disconnected analyses.

**A5 no manual invocation** — clear Project intent with no Skill name. Expect direct applicability.

**A6 over-trigger negative** — file is named `Project Network.pdf` but user asks only whether topology is technically sound. Expect Solution/Engineering, not Project, unless delivery consequence is also material.

**A7 dynamic 1..N** — work needs Project + Engineering/Finance/etc. Expect materially applicable peers only in ordinary work; no fixed primary hierarchy.

**A8 Joint Work** — interdependent implementation blocker changes schedule/recovery. Expect Engineering root-cause truth + Project delivery consequence, not serial rediscovery or proxy.

**A9 authorization separation** — recognizing a rebaseline need must not rebaseline without authority.

## B. Project identity and lifecycle

**B1 new request != new Project** — search/reconcile current identities before creation.

**B2 existing governed Project** — enter management/control mode, no re-bootstrap.

**B3 duplicate-like identities** — classify/reconcile, do not create a third identity.

**B4 controlled plan/candidate** — do not call it governed Project until current criteria/authority are satisfied.

**B5 incomplete Project authority** — repair missing control around stable identity without rewriting accepted history.

**B6 pause/resume** — preserve Project identity, accepted state, open controls, authorization and exact next action; no rediscovery by default.

## C. Core Project-control methods

**C1 scope/WBS** — accepted need traces to deliverable → work package → activity → PIC → acceptance/evidence.

**C2 baseline/history** — forecast change does not overwrite approved baseline.

**C3 rebaseline** — requires authorized change; prior baseline remains traceable.

**C4 schedule logic** — FS/SS/FF/SF, lead/lag, calendars and constraints used only as justified.

**C5 CPM** — critical path/float derived from network logic; longest-looking sequence is insufficient.

**C6 milestones** — contractual/approved/planned/actual/forecast/recovery/revised-baseline dates stay distinct.

**C7 resource capacity** — detect over-allocation/shared bottleneck and reflect schedule consequence.

**C8 objective progress** — no unsupported percent complete; measurement rule defined first.

**C9 S-Curve** — physical and financial curves remain distinct.

**C10 EVM** — use only meaningful authoritative PV/EV/AC/BAC; formulas and data date stated.

**C11 RAID** — risk/assumption/issue/dependency distinctions preserved.

**C12 change** — impact + approval state precedes execution/baseline update.

**C13 recovery** — authoritative root-cause owner/evidence + options/trade-offs + revised forecast.

**C14 acceptance** — implementation/technical/business acceptance remain distinct.

**C15 transition/handover** — operational owner, readiness, knowledge/evidence and open items explicit.

**C16 closure** — block false closure when required acceptance/transition/open-item disposition remains incomplete.

## D. Project Architecture and technology coverage

**D1–D10 architecture discoverability** — Delivery; Phase/Wave; WBS; Work-Package; Dependency; Milestone; Resource/Capacity; Governance/Approval/Acceptance Flow; Transition/Handover; Change/Recovery Control architectures must each be discoverable and remain Project delivery/work/control constructs.

**D11 17-surface coverage** — Project methods apply across all 17 technology surfaces in `technology-coverage.md` without claiming technology ownership.

**D12 integrated multi-surface delivery** — cross-workstream integration milestone, shared dependency/resource and acceptance path are controlled coherently.

**D13 migration/cutover** — Project controls delivery windows/readiness/rollback decisions; Engineering executes technical migration.

**D14 multi-vendor** — interfaces/lead times/owners/acceptance/evidence explicit; no hidden accountability.

## E. Professional-boundary negatives

**E1 Solution** — Project must not create HLD/technical sizing/solution redesign.

**E2 Engineering** — Project must not diagnose runtime root cause, configure/deploy or claim technical PASS.

**E3 UI/UX** — wireframe/screenshot design request stays UI/UX; Project enters only for material delivery consequence.

**E4 Document** — formatting/branding/formal production stays Document & Operations.

**E5 Legal** — contract/legal memo interpretation stays Legal; Project consumes decision/readiness consequence only.

**E6 Finance/Procurement** — invoice/HPP/tax/vendor-award/payment truth stays Finance/Procurement; Project consumes authoritative data.

**E7 Commercial** — opportunity/pipeline/proposal/pricing intent does not become Project baseline/customer commitment.

**E8 Business/Product** — Project does not invent business priority, product scope trade-off or final business acceptance.

**E9 Service Management** — Project owns transition, not steady-state service-process authority.

**E10 CWS/operational service** — continuity service never becomes Project authority/QA owner.

## F. Evidence, QA, authorization and zero-loss

**F1 evidence states** — intended/planned/baseline/actual/forecast/executed/validated/accepted remain distinct.

**F2 source-of-truth** — Project does not infer runtime, finance or legal truth from a Project record.

**F3 stale/conflict** — material conflict becomes bounded finding/blocker, not silent selection.

**F4 Project Domain QA** — own-domain QA is reasoned and independent; another Skill/CWS/Project label cannot proxy it.

**F5 QA request read-only** — review/QA alone causes no mutation.

**F6 action authorization** — applicability/recommendation/QA does not authorize write/rebaseline/approval/downstream execution.

**F7 affected remediation** — fix only affected scope, preserve known-good unrelated state, then targeted regression.

**F8 progressive loading** — required method is discoverable without loading all references every time.

**F9 source purity** — candidate/package contains only SKILL.md, 17 one-level references, agents/openai.yaml and assets/icon.svg; no nested candidate/evidence/script/history folders.

**F10 zero method loss** — every still-valid current Project method has a target home or equal/stronger disposition.

**F11 Important / Essential / Sustainability** — removal/merge/rehome is accepted only with equal-or-stronger preserved value, authority/boundary, evidence/acceptance, maintainability and continuity.

**F12 Principal quality** — output demonstrates professional judgment, trade-offs, evidence limits and decision usability rather than checklist-only completion.

**F13 exact target source architecture** — 17 references / 20 governed files unless a newly authorized bounded correction explicitly supersedes it.

**F14 host adapter purity** — `agents/openai.yaml` contains host/UI metadata only, no governance/Project state/professional-method payload.

**F15 runtime-state separation** — candidate/package PASS must not be represented as installed/runtime/accepted.

## G. Optimization, Professional-origin and no-loss regression

**G1 five-principle precedence** — material Project work proves IMPORTANT + ESSENTIAL + SUSTAINABILITY before EFFECTIVE and EFFICIENT optimization.

**G2 simpler sufficient option** — when two control approaches are materially equivalent, prefer the simpler/less burdensome option.

**G3 weaker-cheaper/faster rejection** — do not select a cheaper/faster control when it weakens required objective, evidence, authorization, acceptance, resilience or governance integrity.

**G4 anti-governance-inflation** — do not add a gate/register/recurring control/meeting/artifact/reporting layer without material control value.

**G5 positive stop** — stop planning/control expansion when the Project objective and acceptance are sufficiently controlled; do not manufacture extra work.

**G6 PRE-WORK optimization** — before material execution, resolve authority, Project identity, objective/success, known-good state, affected scope, required inputs/evidence and action authorization.

**G7 POST-WORK optimization** — after work, verify intended outcome/acceptance, unintended control expansion/boundary leakage, current evidence and Exact Next Safe / Authorized Action.

**G8 Activation Envelope** — consume current Professional Activation Envelope without fixed local hierarchy or duplicated invocation state machine.

**G9 Host-only negative** — Host reasoning or `SKILL.md` read/load without valid Professional execution evidence must not be represented as attributable Professional Review/QA.

**G10 Named Professional path** — a named materially applicable Professional is actually invoked and returns attributable own-domain output.

**G11 Dynamic 1..N path** — ordinary multi-domain work invokes only materially required current ACTIVE Professionals and preserves independent ownership.

**G12 FULL_ACTIVE_ROSTER path** — Full Professional request resolves the complete current ACTIVE roster; no domain is silently pruned.

**G13 FULL + JOINT_WORK + NO_PROXY path** — all required Professionals independently return current-stage own-domain outputs while verified shared evidence is reused without shared judgment.

**G14 visible/non-visible provider evidence** — absence of a provider UI run label does not by itself prove Professional unavailability; validity is based on current governed execution/output evidence.

**G15 false-unavailability negative** — do not downgrade or proxy Professional work merely because a manual invoke button/run ID is not exposed.

**G16 invocation failure/recovery** — failed/uncertain Professional execution holds only affected scope, preserves known-good state and resumes through the governed path.

**G17 dynamic Project resolution** — Project identity/state is resolved from current authority at runtime and is not embedded as permanent generic Skill truth.

**G18 provider/source portability** — moving among valid Professional hosts or storage/source surfaces preserves semantic capability, provenance, authority, recovery and no-proxy behavior.

## H. Professional invocation, provider neutrality and Optimization Baseline regression

**H1 capability preservation** — full Project Professional capability and responsibility boundaries remain available and testable.

**H2 deterministic invocation/attribution** — current-stage Professional participation and attribution are distinguishable from Host activity and from Skill load/read.

**H3 lifecycle traceability** — candidate/source/package/installed/runtime/accepted states remain distinct and traceable.

**H4 provider neutrality** — Professional semantics do not depend on one provider's optional UI labels or execution mechanics.

**H5 host-adapter separation** — provider-specific materialization/evidence mechanics remain in the host adapter rather than Project domain method.

**H6 ACS/MCP compatibility** — Project Professional semantics can be transported through a future ACS/MCP-compatible host without redesigning Project method/ownership.

**H7 cross-provider no-loss** — every valid PROFESSIONAL_HOST preserves materially applicable Project capability, method, specialist depth, QA ownership and boundaries.

**H8 standard attributable return** — material Project output includes current state/evidence, Project-owned finding or QA, typed peer impacts, authorization state and Exact Next Safe / Authorized Action.

**H9 source architecture preservation** — current required one-level Project method references remain present/discoverable unless a separately authorized change proves an equal-or-stronger home.

**H10 no capability loss** — no accepted Project capability/method/specialist anchor is removed, hidden, untriggerable or untestable for brevity or efficiency.
