# CWS Workbook Schema and Template Contract

## 1. Structural identity

Current new-session structural identity is **Schema Version 3.1**. Schema 3.1 is additive to prior Schema 3.0; it generalizes participant/accountable-function and material-authoritative-instruction continuity while retaining current storage-generation, fencing, rollover and Project controls. The current governing `LUN-CWS-001` service contract is resolved dynamically. Any Service Version value stored as implementation metadata is informational only and is not an authority selector.

Each storage-generation workbook retains exactly these 11 canonical tabs:

1. `00 - Session`
2. `01 - Event Log`
3. `02 - State Snapshots`
4. `03 - Work Tracker`
5. `04 - Decisions`
6. `05 - References`
7. `06 - Issues`
8. `07 - Conversations`
9. `08 - Checkpoints`
10. `09 - Session Control`
11. `99 - Schema`

The Session Manifest is a separate minimal routing/fencing artifact in the Session Folder. It is **not** a twelfth workbook tab and not a second journal.

Existing coherent schema 1.1/1.2/2.0 and prior coherent Schema 3.0 sessions remain readable and are adopted without mass migration or historical rewrite.

## 2. 00 - Session

Immutable initial logical identity/context baseline. Minimum fields remain Session ID, Session Name, Created At, Initial Conversation Ref, Objective, Objective Source, Expected Outcome, Context Class, Work Domain/Context Name, Project Binding Status, Initial Project/Authority Pointers, Schema Version, Classification, Timezone Configuration.

For Schema 3.1-native generations, include/resolve storage metadata needed to self-identify Generation and applicable Storage Epoch/lineage without changing immutable logical Session identity.

Later context/project/authority changes remain committed events/snapshots rather than overwrite of the initial baseline.

## 3. 01 - Event Log

Canonical chronological logical-session operation journal.

Retain all v2 controls: unique monotonic Event Seq/ID, offset-aware timestamp, Session ID/Name, Conversation Ref, Event Type/Phase, command/operation/result, lifecycle/attachment before-after, Triggered By, Correlation ID, immediate Previous Event ID, Prepared Event ID for COMMIT, Checkpoint ID, material summary/state/evidence/blocker/next action, and actual Professional Handler/contribution/evidence/continuity-impact fields when material.

Schema 3.1 retains Storage Generation and Storage Epoch required for cross-generation sequencing/fencing/lineage and appends, after Storage Epoch, `Continuity Participant(s)`, `Participant Type(s)`, `Participant Contribution / Instruction Type`, and `Participant Evidence Ref`. Existing Professional Handler(s), Professional Contribution Type, Professional Evidence Ref and Continuity Impact remain in their existing positions. Professional fields are additionally required only when actual Participant Type includes `PROFESSIONAL_DOMAIN`; generic participant fields never replace exact Professional attribution. Logical Event sequence is global across generations and never resets.

## 4. 02 - State Snapshots

Full reconstructable state at validated checkpoints. Retain current objective, lifecycle/attachment/conversation, Project binding, still-valid material authoritative instructions/decisions/authorization, known-good completed scope, open work/mutation/blockers, current/next continuity participants/accountable functions, current/next Professional participants where applicable, bounded assurance continuity, pointers, checkpoint relationship, Resume Readiness, Exact Next Action. Use the existing key/value row model; no new physical columns are required. Add state categories `AUTHORITATIVE_INSTRUCTION | CONTINUITY_PARTICIPANT_ROUTING | ACCOUNTABLE_FUNCTION | ASSURANCE_CONTINUITY | PROFESSIONAL_CONTINUITY` alongside still-valid existing categories.

For rollover, support complete predecessor closing and successor opening full reconstruction boundaries. Successor opening state must be sufficient for normal resume without reading predecessor.

New IDs continue `CWS-SNAP-YYYYMMDD-NNN-NNNNNN`; historical `CWS-SNP-*` remains valid.

## 5. 03 - Work Tracker

Conversation-work continuity only, not Project authority. Preserve Responsible Professional Participant(s) and Next Required Professional Participant(s), then append `Responsible Continuity Participant(s)`, `Responsible Participant Type(s)`, `Next Required Continuity Participant(s)`, and `Next Required Participant Type(s)`. IDs remain logical-session global across generations.

## 6. 04 - Decisions

Material authoritative instruction/decision lineage only. Type vocabulary is `DECISION | REQUIREMENT | DIRECTIVE | CONSTRAINT | PROHIBITION | PRESERVATION_BOUNDARY | TARGET | SCENARIO_PARAMETER | GUARDRAIL`. Preserve effective/superseded/invalidated/resolved lifecycle as applicable. An instruction record is not proof of execution. IDs remain logical-session global. Rollover itself does not require a Decision unless a distinct material decision/instruction exists.

## 7. 05 - References, 06 - Issues, 07 - Conversations

References: bounded authoritative pointers + verification state. For materially committed Project-derived continuity, retain only the minimum Project/right-source pointers needed to prove the applicable Project Continuity Integrity basis.

Issues: material blocker/risk/conflict/write/integrity/recovery state, including Project Continuity Integrity blockers and rollover failure/recovery when material.

Conversations: append-only Conversation Ref lineage. Rollover does not create a new Conversation Ref by itself.

## 8. 08 - Checkpoints

Checkpoint Type:

`INITIAL | AUTO | FORCED_UPDATE | MILESTONE | HANDOVER | RESUME | STOP | RECOVERY | STORAGE_ROLLOVER`

`STORAGE_ROLLOVER` identifies verified closing/opening storage-generation reconstruction boundary and must resolve relevant Generation/Workbook/lineage evidence.

All checkpoints retain Snapshot ID, Through Event, Previous Checkpoint, validation/completeness/authority/actual-state/Resume Readiness, decision/authorization ref, Project checkpoint ref and Professional Participant Summary where material, then append `Continuity Participant Summary` and `Material Instruction / Constraint Ref`.

## 9. 09 - Session Control

Append-only lifecycle, attachment, stop/resume, and disposition projection. Keep lean; do not duplicate journal PREPARE/COMMIT. Storage-generation state should be recorded only where needed for reconstructive service control and not as narrative duplication.

## 10. Session Manifest contract

Per logical Session Folder, maintain one native Google Sheet named `00 - Session Manifest`, with exactly one tab `00 - Manifest` and fixed `Key | Value` rows. This is a routing/fencing control artifact, not another CWS workbook.

Required fixed keys are: `Manifest Version`, `Session ID`, `Session Folder ID`, `Active Generation`, `Active Workbook ID`, `Storage Epoch`, `Rollover State`, `Rollover Correlation ID`, `Prepared Successor Generation`, `Prepared Successor Workbook ID`, `Previous Sealed Generation`, `Previous Sealed Workbook ID`, `Last Seal Checkpoint ID`, and `Updated At`.

`Manifest Version` is `1.0`. `Rollover State` vocabulary is `IDLE | PREPARING | CUTOVER | RECOVERY_REQUIRED`. Non-applicable values use `N/A`.

Manifest must not duplicate objective, lifecycle journal, Event Log, Project Tracker, Work Tracker, Professional truth, or full checkpoint/snapshot state.

Manifest mutation requires fresh read, exact expected active Generation/Epoch, bounded update, and immediate readback. During cutover, bounded manifest routing/fencing fields are updated together in one manifest batch operation where supported; this does not imply cross-workbook atomicity. Manifest pointer must agree with generation-local identity/state. Mismatch fails closed.

## 11. Physical used-row hard cap

Every canonical tab has hard operational ceiling physical last-used row **1000 including header**.

`gridProperties.rowCount` is allocation, not consumption.

Before each state-changing transaction, service calculates on every affected tab:

`current last-used row + complete pending write rows + calculated minimum safe rollover-closure rows`.

If result would exceed 1000, rollover occurs before original semantic PREPARE. No meaningful row above 1000 may be committed under normal Schema 3.1 storage operation.

No arbitrary reserve percentage or fixed unvalidated reserve count.

## 12. Rollover storage semantics

Generation IDs are monotonic `G001...Gn`.

Generation states: `PREPARED | ACTIVE | SEALED`.

Normal current-inventory invariant: exactly one writable ACTIVE generation. Brief zero-active cutover allowed. Two writable ACTIVE generations prohibited.

Only storage identity changes across rollover; logical Session ID and global logical sequences continue.

SEALED is service no-normal-write history, not an automatic WORM/cryptographic immutability claim.

## 13. `99 - Schema` required semantic controls

`99 - Schema` must express:

- structural Schema Version 3.1 and explicit separation from dynamically resolved governing service authority; any Service Version metadata is non-authoritative;
- exact 11-tab structural contract;
- controlled vocabularies/required fields/types/ID grammar/row-shape/uniqueness;
- persistence tiers, Project-first synchronization, right-source rules, and Project Continuity Integrity admission;
- generalized integrated resume/no-proxy contract including generic participant/accountable-function resolution, Professional specialization, missing-participant NOT READY behavior, and Independent Assurance separation;
- PREPARE/COMMIT and optimistic-concurrency controls;
- Storage Generation / Epoch / Manifest routing-fencing semantics;
- physical used-row cap 1000 and transaction-aware preflight;
- automatic/manual rollover same-engine contract;
- `STORAGE_ROLLOVER` checkpoint semantics;
- exactly-one-active, sealing, stale-writer, idempotent recovery invariants;
- successor opening reconstruction sufficiency;
- data minimization and no SOT leakage;
- legacy schema 1.1/1.2/2.0 adoption and over-cap recovery;
- remove/archive whole Session Folder semantics;
- help/status/rollover command contract.

## 14. General continuity semantic controls

`99 - Schema` must additionally define:

- Participant Type: `DIRECTOR_OR_AUTHORIZED_USER | PROFESSIONAL_DOMAIN | INDEPENDENT_ASSURANCE_FUNCTION | PROJECT_CONTROL | OPERATIONAL_SERVICE | ACCOUNTABLE_FUNCTION | OTHER_AUTHORIZED_PARTICIPANT`;
- material authoritative instruction type: `DECISION | REQUIREMENT | DIRECTIVE | CONSTRAINT | PROHIBITION | PRESERVATION_BOUNDARY | TARGET | SCENARIO_PARAMETER | GUARDRAIL`;
- `VALID AUTHORITY + MATERIAL FUTURE CONTINUITY EFFECT = PERSISTENCE TRIGGER`;
- tone/capitalization/emphasis/repetition alone are not persistence triggers;
- conversation/non-Professional form does not suppress a valid material continuity delta;
- generic participant routing and exact Professional Handler attribution coexist; non-Professional actors never populate Professional Handler fields;
- Independent Assurance continuity is bounded pointer-first and never turns CWS into Auditor/Tracker/Evidence/Findings/report;
- integrated resume resolves all materially required participants/functions and keeps Integrated Work Continuation NOT READY when a required participant/function is unresolved;
- rollover preserves current effective material authoritative-instruction state and materially applicable participant/accountable-function continuity including Professional continuity where applicable.

## 15. Legacy adoption

Controlled Schema 3.1 storage adoption keeps same Session ID and existing workbook file ID as `G001`, moves/organizes it under stable Session Folder where applicable, creates minimal Manifest, and does not rewrite historical records/schema identity.

Safe G001 can remain ACTIVE only after writer/fencing/capacity verification. Over-cap/exhausted G001 may yield G002 from latest valid reconstruction state without forcing closure rows above the operational cap; after successor validation/cutover, G001 becomes SEALED history.

## 16. Integrity and false-ready prohibition

Event/Checkpoint/Snapshot/projection references must resolve. Duplicate IDs, broken immediate Previous Event, invalid PREPARE/COMMIT, Manifest mismatch, multiple writable ACTIVE generations, stale Epoch writer, row-cap violation, invalid rollover lineage, or incomplete opening reconstruction boundary prevent `FULL / VERIFIED / READY` until reconciled.

## Project CWS Session Registry companion template

The Project CWS Session Registry is a separate companion artifact and is NOT a 12th Schema 3.1 tab. Current structural CWS Schema is 3.1 for new canonical template use; prior coherent Schema 3.0 remains backward compatible. The canonical Registry template supports one artifact per Project identity and one row per Project ID + CWS Session ID with bounded identity/routing/currentness fields plus a separate reconciliation-health surface. Informational `Service Version` metadata in the CWS Session Workbook is non-authoritative; current LUN-CWS-001 is dynamically resolved and controls service semantics. Existing coherent sessions are not rewritten merely to match newer service/template metadata.



## Semantic reconstruction — no physical Schema 3.1 change

No new tab or column is introduced for semantic reconstruction. Use the existing Schema 3.1 structures and key/value full-snapshot model to carry or deterministically point to reconstruction-complete state.

For materially complex full boundaries, the existing snapshot/state rows must preserve enough current information to reconstruct without undeclared assumption (LUN-AI-001 §3.1), including as applicable:
- current material authoritative instruction/decision and lifecycle;
- accepted/known-good completed scope;
- open work/mutation and blocker;
- current authority/evidence pointers and verification state;
- Project binding/current Project checkpoint where applicable;
- current and next continuity participants/accountable functions;
- actual and next Professional participants where applicable;
- authorization boundary;
- preservation/no-loss constraints;
- CWS Service Resume State;
- Integrated Work Continuation State;
- Exact Next Safe / Authorized Action.

Five-principle evidence uses existing owning output/evidence fields and existing Event/Reference/Snapshot relationships. For `NO_WRITE`, keep zero CWS durable rows unless an independent persistence trigger exists. For `BOUNDED_DELTA_EVENT` or `CHECKPOINT_REQUIRED`, include or deterministically point to the attributable `IMPORTANT`, `ESSENTIAL`, `SUSTAINABILITY`, `EFFECTIVE`, and `EFFICIENT` evidence.

A compact boundary is valid only when controlled-assumption reconstruction (LUN-AI-001 §3.1) remains complete. Historical concise records are not rewritten; supplement forward when current continuation requires more detail.
