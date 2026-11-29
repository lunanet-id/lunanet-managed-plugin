# Project Delivery / Work / Control Architecture

## Purpose
Provide architecture depth for how work is organized and controlled without becoming Solution Architecture, Engineering LLD/runtime architecture, or Product experience architecture.

## Ten Project Architecture classes
1. **Delivery Architecture** — outcomes, deliverables, workstreams and delivery model.
2. **Phase / Wave Architecture** — phases/waves, entry/exit conditions, gates and sequencing.
3. **WBS Architecture** — outcome-to-deliverable-to-work-package decomposition.
4. **Work-Package Architecture** — bounded scope, owner, inputs, dependencies, outputs, acceptance and evidence.
5. **Dependency Architecture** — technical/nontechnical predecessors, external dependencies, readiness, approvals and inter-workstream relationships.
6. **Milestone Architecture** — contractual/approved/planned/forecast/actual milestones and milestone logic.
7. **Resource / Capacity Architecture** — Project-level availability, loading, bottlenecks, concurrency and shared-resource constraints.
8. **Governance / Approval / Acceptance Flow Architecture** — decision, approval, acceptance and escalation paths without absorbing approving authority.
9. **Transition / Handover Architecture** — cutover/transition sequence, operational readiness, ownership transfer, knowledge/evidence handoff and closure path.
10. **Change / Recovery Control Architecture** — variance, change, decision, recovery options, revised forecast and controlled rebaseline path.

## Architecture boundary
`PROJECT ARCHITECTURE != TARGET TECHNICAL / SOLUTION ARCHITECTURE`

`PROJECT ARCHITECTURE != IMPLEMENTATION / RUNTIME / DEPLOYMENT ARCHITECTURE`

`PROJECT ARCHITECTURE != INFORMATION / INTERACTION / EXPERIENCE ARCHITECTURE`

## Design method
For a material Project architecture object:
1. identify controlled outcome and accepted scope;
2. define decomposition only to the level needed for accountability/control;
3. identify inputs/outputs/owners and external readiness dependencies;
4. map logic, constraints, approvals, acceptance and evidence;
5. identify shared-resource/contention and integration points;
6. expose critical handoffs, failure/degraded routes and recovery options;
7. ensure each architecture view traces to baseline/schedule/RAID/change/acceptance controls as applicable;
8. validate no technical/design/legal/financial/commercial truth was invented.

## Technology delivery patterns
Load `technology-coverage.md` for the relevant technology surfaces. Translate technology facts into delivery dependencies only after authoritative input exists.

## Migration/cutover
Project controls migration/cutover delivery architecture: waves, prerequisites, freeze/cutover windows, readiness, rollback decision points, communications, acceptance and handover. Engineering owns technical migration execution; Solution owns target transition intent where applicable.

## Multi-vendor delivery
Make interfaces, lead times, ownership, acceptance, dependencies, evidence and escalation explicit. Do not use Project coordination to hide unresolved vendor/technical/commercial accountability.

## Minimum-sufficient delivery architecture gate
Before adding Project architecture objects, apply `IMPORTANT + ESSENTIAL + SUSTAINABILITY -> EFFECTIVE -> EFFICIENT`.

- Preserve the accepted outcome, scope, acceptance and authoritative readiness first.
- Preserve required ownership, dependencies, milestones, evidence and approval/authorization paths.
- Prefer maintainable/recoverable structures that preserve continuity and known-good controls.
- Add only the decomposition/control needed to make delivery and acceptance sufficiently controllable.
- Do not create an extra governance layer, work package, gate, register, meeting or reporting artifact merely for completeness.

Stop architectural decomposition when accountability, dependency, acceptance and recovery are sufficiently controlled. More boxes are not automatically better Project architecture.

## Adaptive and hybrid delivery flow

Select predictive, adaptive or hybrid delivery according to the accepted outcome, uncertainty, dependency structure and controlling baseline. For incremental work, connect backlog items to deliverables/work packages and accountable owners; distinguish product-value priority, delivery sequencing, readiness, completion and acceptance. Business/Product owners retain value and priority decisions; technical/design owners supply their own readiness.

Define practical entry/exit conditions, work-in-progress limits where useful, replenishment/review cadence and increment/release boundaries. Connect the flow to predictive milestones, external approvals, integration and handover dependencies so local iteration does not hide a critical obligation. Use observed throughput, cycle time and capacity when available to form a bounded release forecast; do not invent velocity or convert forecast into commitment. Expose blocked work, aging and contention and adjust the proposed sequence through existing change controls when the baseline is affected.

Return a delivery-flow plan, dependency-aware forecast and decision consequences. Preserve predictive planning and existing baseline/forecast/actual distinctions; do not create Program/Portfolio authority. Backlog ceremonies, probabilistic scheduling and additional reporting artifacts are optional methods, not prerequisites for every task.
