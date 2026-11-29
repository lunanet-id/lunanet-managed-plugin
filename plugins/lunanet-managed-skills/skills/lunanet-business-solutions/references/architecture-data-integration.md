# HLD Pack — Data, Platform and Integration

## Navigation
1 Data Architecture
2 Database Architecture
3 Digital / Web Architecture
4 Application Architecture
5 Software / Developer Platform Architecture
6 API / Integration Architecture
7 Mobile Solution Architecture

## 1. Data Architecture
**Trigger:** material data domains, ingestion, transformation, analytics/streaming, retention/classification or lifecycle are involved.  
**HLD decisions:** data domains/ownership inputs; ingestion/flow/transformation; batch/stream patterns; lifecycle; quality/classification/retention requirements; analytics/serving dependencies.  
**Excludes:** detailed pipelines, schemas and runtime jobs → Engineering.

## 2. Database Architecture
**Trigger:** persistent data/workload/consistency/scale/HA/tenancy decisions materially affect target state.  
**HLD decisions:** database class/workload fit; relational/non-relational pattern; consistency; scale/sharding/partition direction; HA/replication; backup/DR; tenancy/isolation; security requirements; lifecycle.  
**Excludes:** DDL/schema/ERD implementation, index/query tuning, DB configuration/migration → Engineering.

## 3. Digital / Web Architecture
**Trigger:** websites, web applications, portals or digital platforms are material.  
**HLD decisions:** web topology; edge/CDN; web/service tiers; auth/session pattern; scalability; content/static/dynamic patterns; availability/observability; deployment environment intent.  
**Excludes:** detailed UX and code/runtime implementation.

## 4. Application Architecture
**Trigger:** business/application capability decomposition or software architecture style is material.  
**HLD decisions:** capability/module decomposition; service boundaries; architecture style; state; resilience; dependency model; NFR intent; audit/notification/observability dependencies.  
**Excludes:** class/module code design and detailed runtime implementation.

## 5. Software / Developer Platform Architecture
**Trigger:** SCM/developer platform, CI/CD, build/test/release services, artifact flow or software-delivery platform is material to the target solution.  
**HLD decisions:** developer-platform capabilities; SCM ecosystem; CI/CD intent; build/test/release capability; artifact/package flow; environment/promotion intent; access/security/observability dependencies.  
**Excludes:** pipeline scripts, repository config, runners, deployment implementation → Engineering.

## 6. API / Integration Architecture
**Trigger:** systems/services/providers must exchange data/events or expose contracts.  
**HLD decisions:** integration pattern; API gateway/middleware; sync/async; events/messages; contract/versioning intent; external dependency; authentication/security; reliability/retry/idempotency requirements where material.  
**Excludes:** detailed API schemas/code, broker/configuration and runtime integration → Engineering.

## 7. Mobile Solution Architecture
**Trigger:** mobile client capability/device/offline/distribution materially affects target state.  
**HLD decisions:** native/cross-platform direction; client architecture; offline/sync; auth/session; push/notification; device capability; backend/API dependencies; security/privacy; distribution/update constraints.  
**Excludes:** screen/interaction design → Design & Product UIUX; app code/build/distribution execution → Engineering.

## Common inputs/outputs
Inputs are verified requirements/current constraints/evidence/NFRs. Outputs are target family decisions, component/service classes, interfaces, capacity/resilience/security dependencies, cost/value drivers and acceptance intent.

## Semantic and knowledge architecture

Use this method when shared meaning, cross-system vocabulary or relationship reasoning materially affects the target solution. Start from verified business/data-owner definitions, identity rules, information sources and access constraints. Identify canonical concepts, attributes, relationships, taxonomy or ontology boundaries and authoritative owners; distinguish the same label with different meanings and different labels for the same concept. Map source vocabularies to the target meanings, including ambiguous, conflicting, incomplete and changing definitions. Define identity semantics and relationship provenance at HLD depth without inventing business meaning.

Compare a shared vocabulary, relational mapping, semantic layer and knowledge graph against the actual query/integration need, maintainability and lifecycle cost drivers. Select a graph only where its relationship reasoning adds material value. Return the target semantic model, mapping decisions, ownership, unresolved meanings and implementation/acceptance intent to Engineering. Engineering owns schemas, graph materialization, entity resolution and runtime behavior; Legal supplies data-use constraints and Document & Operations consumes approved terminology.

Use semantic modeling only when it materially improves the target-solution decision; reuse a sufficient existing model. This deepens the applicable Data/API/AI families without adding an HLD family or requiring graph architecture or downstream runtime proof for every HLD task.
