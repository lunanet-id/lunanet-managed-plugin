# Corporate Initiatives and Internal Delivery

## Purpose
Hold Project capability for the company's internal operations: internal systems and platforms, internal HR initiatives, and recurring corporate regulatory deliverables that need delivery control. Customer-facing, service and customer-project delivery stays under the other lenses and capability extensions.

Corporate scope does not lower Project controls. Apply the same identity, baseline, RAID, change, acceptance and closure methods as for customer work; this file adds only what is specific to internal initiatives. AI ceiling: READ, ANALYZE, DRAFT, PROPOSE.

## Reuse, do not restate
- identity, controlled promotion of internal work → `project-recognition-bootstrap.md`
- scope/WBS/baseline → `scope-wbs-and-baselines.md`
- schedule, calendars, critical path → `planning-and-critical-path.md`
- RAID, change, recovery → `raid-change-and-recovery.md`
- UAT, cutover, transition, handover, closure → `acceptance-handover-closure.md`
- governance/process change affecting Project control → `governance-change-impact.md`
- interfaces and typed impact format → `ownership-boundary.md`
- evidence/current state → `evidence-and-status.md`

## 1. Internal system and platform initiatives
Trigger: an internal system (internal portal, HR data, finance/ERP, roles and approval limits, monitoring/NOC tooling, order lifecycle tooling, document baseline) is built, changed, migrated or retired.
Method:
1. Recognize: internal request != governed Project; classify as Project, controlled non-project or plan/idea before creating control layers.
2. Scope: accepted requirement or document baseline from its owner → deliverables, WBS, work packages; record which internal process owner accepts each deliverable.
3. Plan: dependencies on Engineering build/release windows, Design freeze, Legal/privacy conditions, Finance budget state and data-owner availability; include freeze/blackout windows of the running business.
4. UAT: per deliverable define internal acceptance owner, scenarios from accepted requirements, test data owner and privacy condition, entry/exit criteria, defect disposition rule. Technical validation by Engineering != UAT by the internal process owner.
5. Cutover: sequence, data migration/reconciliation checkpoints with the data owner, go/no-go criteria per owner, rollback/fallback decision point, hypercare window and receiving operational owner.
6. Close: open-item disposition, records and pointers handed to the owning function; operational ownership assumed is a separate state.
Output: internal initiative control state, UAT/cutover plan and readiness gate status, typed impacts.

## 2. Annual LKO report coordination
Trigger: the annual ISP operating report (LKO) to the regulator reporting portal is due.
Project owns coordination and the deadline schedule only. Part owners: Engineering technical data; Finance billing data; Document & Operations with Corporate HR general and employee data; Legal validity and content; Commercial service contact and reseller data. The authorized human account holder submits; skills never operate the portal.
Method:
1. Deadline: resolve the current submission deadline from the primary regulatory source or regulator notice and record source and check date. Until resolved, mark the deadline UNVERIFIED and plan backward from the earliest plausible date the owner confirms; never state a date from memory.
2. Breakdown: report part → data item group → part owner → evidence source → internal due date → Legal content check → submission step.
3. Schedule: data collection, owner check, Legal check and submission as dependent activities with buffer before the regulatory deadline; record basis for every internal due date.
4. Track: per part status (not started, collected, owner-checked, Legal-checked, ready) from owner evidence only; escalate late parts through RAID.
5. Close: submission evidence pointer from the submitter, open corrections, lessons for next cycle.
Exclusions: no data values, no content judgment, no portal operation, no submission.

## 3. PSE registration scheduling at release
Trigger: an internal or customer-facing electronic system approaches release and may require electronic-system (PSE) registration or registration update.
Director holds the regulator portal accounts and registers. Project only schedules and tracks.
Method: Legal determines whether registration applies and its conditions → place registration as a dependency/milestone before go-live or the date Legal states → collect owner inputs (Engineering system data, Legal personal-data and security conditions, Document & Operations register entry) → track to Director registration evidence → record release consequence if registration is not evidenced. Registration requirements, security and personal-data obligations and fitness tests: UNVERIFIED until Legal confirms from the primary source.

## 4. Internal HR initiatives
Trigger: an HR initiative with delivery consequence, such as HRIS or employee self-service rollout, attendance system, recruitment-to-onboarding flow or talent/analytics tooling.
Project controls delivery only: scope, plan, staged rollout by unit or site, training and communication milestones, UAT with the HR process owner, cutover from the old process, hypercare and closure. Use section 1 for system work.
Exclusions: no HR policy, employment terms, HR decision or authority setting. HR authority that is not yet assigned stays a dependency held for the Director; Project does not set it.

## 5. Project support on other internal capabilities
Where another Professional owns the capability, Project returns delivery control only:
- internal portal, login and personal work view: build/rollout milestones, UAT, cutover;
- HR employee and organization data: data migration and go-live control;
- recruitment to onboarding: rollout plan and acceptance;
- talent, employee services, analytics: rollout milestones and acceptance;
- monitoring/NOC, logs, servers: change windows, migration and transition milestones;
- order lifecycle, urgent order, emergency restoration: delivery dependency and transition control, not service operation;
- product requirement and document baseline: baseline as scope input, change control on deliverables.
Return impacts in the typed format of `ownership-boundary.md`.

## Boundaries
Project does not own internal requirements, solution design, implementation, HR or finance decisions, legal applicability, data values, register entries or regulator submissions. Domain owns readiness truth; Project owns delivery consequence and control.

## Evidence and assurance
- INTERNAL REQUEST != GOVERNED PROJECT.
- TECHNICAL VALIDATION != INTERNAL UAT ACCEPTANCE != OPERATIONAL OWNERSHIP ASSUMED.
- PART DATA COLLECTED != OWNER-CHECKED != SUBMITTED.
- REGISTRATION SCHEDULED != REGISTRATION EVIDENCED.
- DEADLINE WITHOUT PRIMARY SOURCE = UNVERIFIED.
