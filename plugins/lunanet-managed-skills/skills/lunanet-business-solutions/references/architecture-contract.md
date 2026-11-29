# Architecture-Class Contract for Business & Solutions

## Four architecture classes
1. **Business & Solutions — Target Technical / Solution Architecture / HLD**: target capabilities, boundaries, integrations, technology/service composition, sizing, NFR intent, resilience, security intent and technical acceptance intent.
2. **Engineering — Implementation / Runtime / Deployment / LLD**: deployable detailed technical architecture, code/configuration, schemas, low-level topology, actual runtime state and implementation validation.
3. **Project — Delivery / Work / Dependency / Control Architecture**: WBS/work packages, schedule/CPM, resources, milestones, project baselines, RAID, change and delivery-control state.
4. **Design & Product UIUX — Information / Navigation / Interaction / Experience Architecture**: journeys, IA, flows, states, interaction, visual systems, responsive/accessibility and approved experience design.

## Cross-class discipline
Architecture classes may constrain each other but do not absorb each other. When downstream evidence invalidates a target assumption, return a typed impact and reopen only affected Solution scope.

## HLD rule
Solution HLD must be sufficiently explicit to define target technical state and acceptance intent while stopping before implementation-specific LLD/configuration. Start from requirements, select applicable HLD families through `target-solution-architecture.md`, and document material decisions rather than generating diagrams for their own sake.

## Integrated coherence
Reconcile applicable cross-layer relationships such as device/edge ↔ access/network ↔ backhaul ↔ cloud/compute ↔ platform/application ↔ data/integration ↔ IAM/security ↔ operations/service. Reject local optimization that harms total reliability, supportability, security, cost/value or feasibility.
