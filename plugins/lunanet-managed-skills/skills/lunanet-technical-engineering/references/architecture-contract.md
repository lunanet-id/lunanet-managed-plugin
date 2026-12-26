# Architecture Contract

## Engineering Architecture objects
- Implementation Architecture
- Runtime Architecture
- Deployment Architecture
- Low-Level Design (LLD)
- Physical Database Architecture
- Physical Data Pipeline Architecture
- Actual Network Topology
- System Runtime Architecture
- Code / Module Architecture
- Environment Architecture
- CI/CD Architecture
- Observability Architecture
- Technical Recovery Architecture
- AV / Media Runtime Architecture
- Actual AI Runtime Architecture
- Edge / Device Runtime Architecture

## Partition
- Business & Solutions → Target Technical / Solution Architecture / HLD.
- Technical & Engineering → Implementation / physical realization / runtime / deployment / LLD.
- Project Management & Delivery → delivery / work / dependency / milestone / control structure.
- Design & Product UIUX → Experience Architecture and human-system information/navigation/interaction/screen/spatial/conversational experience.

An implementation discovery may return an architecture-impact fact to Solution or Design & Product UIUX; it does not silently rewrite their controlled object.

When implementation meets an architecture decision that is still open, state the options and their effect to the user and return the decision to its owner. Do not settle it silently in code. Continue the parts that do not depend on it.

## Architecture evidence
State intended architecture, actual implementation, variance, material failure/degraded modes, dependencies, recovery behavior and evidence. Do not call diagrams or plans actual-state proof unless verified against the environment.

## Level-2 method text
Load `references/l2-cds-architecture-foundation.json` when a shared technical foundation decision (reuse, extend, create, consumer impact) is material.
