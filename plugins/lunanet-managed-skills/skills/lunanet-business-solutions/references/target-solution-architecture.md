# Target Solution Architecture / HLD Router

## Contents
1. HLD method
2. 19-family inventory
3. Specialist-pack routing
4. Applicability and discoverability
5. HLD inputs/outputs
6. Integrated coherence

## 1. HLD method
Translate verified requirements into a coherent target technical state. Architecture is a decision model, not a diagram checklist. Select only materially applicable families; explicitly disposition omitted families when ambiguity would otherwise remain. Apply the Solution optimization order `IMPORTANT + ESSENTIAL + SUSTAINABILITY -> EFFECTIVE -> EFFICIENT`: preserve verified need/requirements, mandatory controls, resilience/supportability/lifecycle and accepted known-good architecture before selecting the minimum-sufficient effective target. Prefer simpler equal-or-better architecture; reject under-design that is cheaper/faster but materially weaker.

## 2. Canonical 19-family inventory
1 Network Architecture
2 Data Architecture
3 Database Architecture
4 Cloud Architecture
5 System / Infrastructure Architecture
6 Digital / Web Architecture
7 Application Architecture
8 Software / Developer Platform Architecture
9 API / Integration Architecture
10 Mobile Solution Architecture
11 Communication Architecture
12 Visual / Display Architecture
13 AV Architecture
14 Real-Time 3D / Spatial / XR Architecture
15 AI Architecture
16 IoT / Edge / OT Architecture
17 Cybersecurity Architecture
18 Physical Infrastructure Architecture
19 Service Architecture

RAG Architect and Agentic System Architect are adaptive specialist lenses under AI Architecture; they do not change the 19-family inventory.

## 3. Specialist-pack routing
- `architecture-infra-connectivity.md` → families 1, 4, 5, 18
- `architecture-data-integration.md` → families 2, 3, 6, 7, 8, 9, 10
- `architecture-comms-visual.md` → families 11, 12, 13, 14
- `architecture-edge-security.md` → families 15, 16, 17
- `architecture-service.md` → family 19

Load only packs required by the current solution.

## 4. Applicability and discoverability
Every materially applicable family must have an explicit named section/decision in the output or be traceably represented in the target model. A family may be `NOT MATERIAL` with a defensible reason. Do not hide Database, Developer Platform, API/Integration, Mobile, XR or Service behind generic “platform” or “infrastructure” umbrellas.

## 5. HLD inputs/outputs
Inputs: verified need/requirements, current baseline/constraints, evidence, external Professional inputs, material NFRs and acceptance intent.  
Outputs: family-level target decisions, component/service classes, integrations, capacity/resilience intent, security/operational dependencies, technical cost/value drivers, assumptions/risks and acceptance basis.

Architecture method detail for digital/platform work: `references/l2-dpas-architecture-method.json`; record fields: `references/l2-dpas-record-templates.json` (carried-over Level-2 text, not approved as a skill method).

## 6. Integrated coherence
Validate cross-family dependencies, capacity alignment, failure domains, security boundaries, lifecycle/supportability, observability, operational burden and total technical cost/value. Reject locally optimal choices that degrade the whole solution.

## Integrated service feasibility

For an integrated solution, trace verified customer needs to only the applicable service components, site/access/upstream constraints, interfaces, sizing, failure domains and support dependencies. Derive materially required quantities and BoM/BoQ from a documented basis. Compare feasible alternatives and identify constraints before proposing capacity or coverage. Return lifecycle cost drivers to Finance, qualified scope to Commercial, implementation requirements to Engineering and sequencing dependencies to delivery controls. Keep technical acceptance intent distinct from actual commissioning results.

## Service-specific architecture decisions

Use the existing specialist-pack router to deepen material decisions: connectivity reachability, capacity and carrier dependency; cloud workload, restore and resilience; voice signaling/media and contact-center interfaces; display/AV/XR content, device and spatial interfaces; and automation telemetry, command authority and safe degraded behavior. Record the applicable family, decision, interface, NFR, source constraint and acceptance intent. Do not force unrelated families into a solution or infer physical feasibility from a diagram. Preserve the canonical family inventory and existing specialist ownership.

## Simulation-based solution design

Use analytical, queueing or discrete-event modeling when load interaction, contention, variability or failure behavior materially changes the target architecture choice. Define the decision and system boundary, then obtain supported workload/arrival patterns, service capacity, operating windows, dependencies and constraints. Distinguish measured inputs, owner-qualified forecasts and explicitly labeled scenarios; do not invent distributions or treat a modeled throughput as an actual result.

Represent resources, queues, routing and material bottlenecks at sufficient fidelity to compare feasible designs. Check units, conservation and limiting cases; examine material capacity, concurrency, degraded-mode and recovery alternatives without imposing a simulator on simple sizing. Compare outcomes and sensitivities on the same input basis, including operational burden and technical cost drivers. Return the preferred target option, conditions and limitations, capacity/failure implications and acceptance intent. Engineering supplies actual behavior and owns implementation validation; Finance assesses economics, delivery controls assess timing and Commercial receives qualified capacity statements.

Reuse a sufficient existing model and select the simplest adequate analysis. Simulation is an available decision method, not a required artifact or runtime-proof gate for every HLD task; preserve the canonical family inventory and all integrated service feasibility methods.
