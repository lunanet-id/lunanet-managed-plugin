# Planning, Scheduling, CPM, Critical Path and Float

## Planning method
`Deliverable / Work Package → Activities → Logic/Dependencies → Durations → Calendars → Milestones/Constraints → Resource Feasibility → Critical Path/Float → Baseline/Forecast`

## Dependency logic
Use predecessor relationships deliberately:
- FS — Finish-to-Start
- SS — Start-to-Start
- FF — Finish-to-Finish
- SF — Start-to-Finish only when genuinely applicable

Use leads/lags sparingly and explain material basis. Prefer explicit activities/dependencies when they improve traceability.

## Duration basis
For material activities, establish duration basis from authoritative estimate, known productivity, quantity/rate, vendor lead time, calendar, historical evidence or explicit assumption. Do not invent precise dates from unknown effort.

## Calendars and constraints
Model working calendars, blackout/freeze windows, access hours, external/provider windows, holidays where material, and hard/soft constraints. A forced date is not a substitute for dependency logic.

## CPM
For a deterministic network where data is sufficient:
- compute or reason ES/EF through forward pass;
- compute LS/LF through backward pass;
- Total Float = LS − ES (or LF − EF);
- Free Float = earliest successor ES − current EF, adjusted for relationship logic;
- identify controlling/near-critical paths from the network, not visual length.

## Milestone semantics
Keep contractual/approved milestone, planned date, actual date, current forecast, recovery target and revised approved baseline distinct.

## Resource feasibility
A logically valid schedule can still be infeasible. Check critical resource availability, loading, shared-resource contention, vendor/site access and concurrency. Coordinate with `resource-capacity.md`.

## Schedule quality tests
- no orphan required deliverables;
- no impossible/circular logic;
- meaningful start/finish and milestone anchors;
- credible duration/calendar basis;
- dependencies reflect technical/nontechnical readiness;
- critical path/float are evidence-based;
- resource feasibility considered;
- forecast cut-off/current actuals are explicit;
- baseline history preserved.

## Recovery scheduling
Model candidate levers such as resequencing, parallelization, scope/change decision, added capacity, alternative dependency, phased acceptance or vendor escalation only when feasible and authorized. State trade-offs/risks rather than presenting acceleration as free.

## Rescheduling after a disruption
1. Separate the work that is locked (in progress, committed or inside a freeze window) from the work that can still move.
2. Rearrange only the work that is not locked.
3. Find the resource that limits the whole and protect its time first. A long queue does not prove that a resource is the constraint; check whether more capacity there would move the finish.
4. Recalculate the forecast and leave the approved baseline unchanged.
The freeze window comes from the Project agreement, not from a general rule.

## Conditional probabilistic schedule analysis

Use probabilistic schedule analysis only when the dependency network, calendars, current actuals and material duration/risk inputs have a defensible basis. Document distribution choices, correlations, risk treatment, simulation settings and sensitivity where applicable; do not double-count the same uncertainty as both duration variability and a separate risk event. Check controlling paths and resource constraints before interpreting percentiles. Report a forecast range with its limitations, not an approved commitment. If inputs are insufficient, return bounded scenarios and the missing basis instead of invented confidence or dates. Keep any approved deterministic baseline unchanged until authorized change.
