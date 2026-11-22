# Data, Database and Migration Engineering

Use this reference for relational/data model, database implementation, schema migration, data transformation, and material data-state work.

## Data-model coherence
For governed material models, keep implementation coherent with authoritative ERD/data model or equivalent. Resolve material entities/tables, relationships, PK/FK, cardinality, constraints, ownership, scope, and lifecycle.

Do not let schema implementation become the only place where important relationship knowledge exists for a complex governed system.

## Pre-migration baseline
Before a material migration or data-state transition, inspect only the applicable baseline, which may include:
- current migration head/version;
- actual schema/object/constraint state;
- relevant database role/ownership/permission;
- material data invariant or counts;
- application/runtime compatibility boundary;
- exact known-good/recovery reference where state can be damaged.

Do not assume the documented schema equals the actual database state.

## Migration history safety
- Do not rewrite an accepted/applied migration in place as normal corrective practice.
- Prefer a forward corrective migration or new controlled change once history is established.
- Modifying an unapplied/local-only migration is permissible only when evidence proves it is not shared accepted history and current authority allows it.
- Identify destructive/irreversible steps before execution.
- Consider expand-migrate-contract or equivalent compatibility strategy when rolling/compatible transition is required.

## Post-migration reconciliation
A migration tool exit code is not sufficient acceptance.

After material apply, verify actual target state proportionally:
1. migration head/version;
2. intended schema objects/constraints;
3. relevant ownership/permissions;
4. material row/count/business/data invariants where applicable;
5. actual application/runtime read/write path affected by the change.

If intended and actual database state differ or remain uncertain, stop before downstream mutation.

## Transactions, locks and concurrency
When material, reason about transaction boundaries, isolation, lock contention, concurrency, uniqueness, duplicate effects, retry semantics, queue/event ordering, and recoverability. Do not introduce a retry that can duplicate a non-idempotent write.

## Data protection boundary
Apply current privacy/data-protection authority for classification, minimization, non-production data, encryption, retention/deletion/legal hold, and sensitive-data handling. Engineering implements controls; it does not invent legal retention or privacy purpose.

## Performance
Use actual evidence for targeted query/index/schema optimization. Do not denormalize, add cache, introduce replicas, or redesign storage solely for theoretical performance benefit.

## Recovery
Application rollback and database recovery are separate concerns. Before irreversible work, understand which state can be rolled back, restored, forward-fixed, or must be recovered from backup.


## Expanded Data Engineering
Include ingestion, pipelines, ETL/ELT, transformations, streaming, validation, lineage implementation, quality mechanisms, orchestration and analytics processing.

## Expanded Database Engineering
Include physical architecture, schemas/tables/collections, indexes/query behavior, transactions, isolation, locking, concurrency, consistency, replication, partitioning, sharding, clustering, HA/failover, security, tuning, observability, upgrades, recovery and decommissioning.

## Migration safety
Applied history is evidence; do not rewrite it casually. Prefer forward corrective migration and expand-migrate-contract where applicable. Validate backfills, application paths, compatibility, backup/restore and post-migration actual state. Application rollback != database recovery.

## Knowledge graph and rule engine implementation

Use graph or rule-engine implementation when authoritative requirements justify it and sufficient existing components cannot meet the need. Consume Solution's target semantic model and domain-owner definitions, identity rules, constraints and precedence; preserve Legal conditions and existing data/API/execution controls. Engineering implements these rules and must not invent policy or resolve a substantive conflict by coding an assumed priority.

Implement source-to-entity mapping, authorized ingestion, relationship materialization and provenance, entity resolution and graph queries appropriate to the approved semantics. Handle ambiguous matches, duplicates and inconsistent relationships without silently merging authoritative identities. Keep updates, deletions, access boundaries and dependent consumers coherent.

For rule/constraint evaluation, translate authoritative conditions into executable rules; define supplied precedence, conflict/unknown handling, deterministic evaluation where required and traceable explanations. Separate evaluation from effectful actions so execution still requires authorization, idempotency and recovery. Apply existing affected validation to changed mappings, representative rules, denied/unknown paths and material data invariants; reuse unaffected evidence.

Return implementation decisions, observed results, unresolved semantic/policy questions and recovery limitations. Graphs, training and rule engines are optional technical means, not infrastructure mandates or substitutes for substantive owner approval.
