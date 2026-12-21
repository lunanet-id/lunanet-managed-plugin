# LUN-CWS-001 method text: workbook schema, storage generations, Project Registry, identifiers and integrity

This file holds method text of LUN-CWS-001, moved verbatim by Director decision. LUN-CWS-001 points to it; it keeps the same normative force, section numbers and approval rule as that authority.

### 7.6.1 Purpose, Applicability & Governance Ownership

For each Project identity having one or more PROJECT \+ BOUND CWS Sessions, CWS requires exactly one canonical Project CWS Session Registry companion-control artifact. The Registry requirement and service semantics are governed by LUN-CWS-001. The Registry is instantiated in the current controlled Project Control location so Project-side control can maintain the required projection and reconciliation state. PROJECT CONTROL LOCATION != REGISTRY GOVERNANCE OWNERSHIP. LUN-PGS-001 is not the Registry contract owner and does not become controlling authority for CWS Registry semantics.

# 

### 7.6.2 Authority Boundary

The Registry is a PROJECT-SIDE CWS CONTROL PROJECTION only. Project-controlled truth remains authoritative in current Project controls/Tracker and materially required owning Project/Professional evidence. CWS-owned truth remains authoritative in the exact logical CWS Session Folder, Session Manifest, ACTIVE generation, committed journal/checkpoint/snapshot state and retained archive evidence where applicable. The Registry MUST NOT create Project status, Gate, baseline, acceptance or approval; create or mutate CWS lifecycle, attachment, Conversation Ref, generation, Event, Checkpoint, Snapshot or archive truth; replace Project Tracker; replace owning Professional/domain actual-state evidence; perform Professional Review/QA; act as CWS target-selection authority; or select a substantive winner between conflicting sources.

# 

### 7.6.3 Identity & Uniqueness

One Project identity MUST have no more than one canonical Project CWS Session Registry. Each CWS Session ID MUST have no more than one canonical Registry row for that Project. Historical or archived CWS identities MUST NOT be recycled, silently deleted or converted into a new Registry identity.

# 

### 7.6.4 Bootstrap & Registration

When PROJECT \+ BOUND applicability first arises, the Registry container MUST be instantiated from the current canonical Project CWS Session Registry Template before integrated PROJECT \+ BOUND continuation is represented READY. A Session Registry row MUST NOT be fabricated before a valid CWS Session ID exists. After successful CWS INITIAL COMMIT and CWS readback, the verified CWS identity and minimum source pointers are projected into the Registry. CWS Service Start may be valid after its own successful durable INITIAL boundary, but Integrated PROJECT \+ BOUND Continuation MUST remain REGISTRATION\_REQUIRED / RECONCILIATION\_REQUIRED until required Registry registration and readback succeed.

# 

### 7.6.5 Currentness & Right-Source Rule

Every material Registry projection MUST be supported by the correct source class, a verification timestamp and an explicit verification state. CURRENT, STALE, CONFLICTING, UNAVAILABLE and REQUIRES VERIFICATION remain distinct. The Registry MUST NOT turn stale, conflicting, unavailable, insufficient or unverified evidence into CURRENT/PASS. Registry currentness never overrides Section 7.5 right-source requirements.

# 

### 7.6.6 Synchronization

For a material Project-controlled continuity change: PROJECT COMMIT \-\> PROJECT READBACK \-\> CWS PROJECT CONTINUITY INTEGRITY \-\> CWS COMMIT \-\> CWS READBACK / SERVICE INTEGRITY \-\> PROJECT-SIDE REGISTRY RECONCILIATION \-\> REGISTRY READBACK. For a CWS-owned lifecycle, attachment, Conversation Ref, storage or disposition change with no Project-controlled state change: CWS COMMIT \-\> CWS READBACK / SERVICE INTEGRITY \-\> PROJECT-SIDE REGISTRY RECONCILIATION \-\> REGISTRY READBACK. A Project update MUST NOT be manufactured solely to create a Registry update.

# 

### 7.6.7 Cross-Store Failure

Project, CWS and Registry stores are not falsely treated as database-atomic. If valid Project and/or CWS source truth commits but Registry projection fails, valid Project truth remains valid, valid CWS truth remains valid, Registry becomes RECONCILIATION\_REQUIRED, no valid source is rolled back merely to match Registry, and the next affected material continuation MUST reconcile the Registry when its currentness is required.

# 

### 7.6.8 Conflict Handling

The Registry MUST NOT determine the substantive winner between conflicting Project, CWS or Professional evidence. Material conflict returns to the applicable owning source and the affected continuation fails closed.

# 

### 7.6.9 Stop, Remove & Archive

STOPPED CWS remains a current-inventory CWS unless separately removed. After verified /cws remove, the logical CWS Session is archived under normal CWS disposition semantics. The Registry row is retained as historical projection and updates CWS Inventory State to ARCHIVED plus lifecycle/attachment projection only to the extent verified by owning CWS evidence. ARCHIVED != PHYSICALLY DELETED. ARCHIVED != RECORDS DISPOSAL AUTHORIZED.

# 

### 7.6.10 Data Minimization

Registry persistence is pointer-first and minimum-sufficient. Credentials, secrets, raw transcripts, full Event Logs, full Project WBS/Tracker payloads and wholesale Professional-domain payloads are prohibited.

# 

## **9.1 00 \- Session**

Immutable initial identity/context baseline. Minimum current fields remain Session ID, Session Name, Created At, Initial Conversation Ref, Objective, Objective Source, Expected Outcome, Context Class, Work Domain / Context Name, Project Binding Status, Initial Project/Authority Pointers, Schema Version, Classification and Timezone Configuration.

## **9.2 01 \- Event Log**

Canonical chronological CWS operation journal. Continuity Participant(s), Participant Type(s), Participant Contribution / Instruction Type, Participant Evidence Ref and Continuity Impact record generic material participant/accountable-function continuity. Professional Handler(s), Professional Contribution Type and Professional Evidence Ref remain retained in their existing positions and are additionally required when the actual participant type includes PROFESSIONAL\_DOMAIN. Schema v3.1 retains Storage Generation and Storage Epoch where required to prove cross-generation sequencing, fencing and rollover lineage. For a committed PROJECT \+ BOUND event that materially persists Project-derived continuity, the Event Log and its existing bounded Reference/Issue/Checkpoint/Snapshot relationships MUST record or deterministically resolve sufficient service evidence that the applicable Section 7.5 Project Continuity Integrity Check occurred and its disposition applied to the Project-derived continuity actually committed. This MUST NOT duplicate the Project Tracker or create a Professional QA record.

## **9.3 02 \- State Snapshots**

Full reconstructable state at validated checkpoints. State categories MUST be capable of representing decision/authorization boundaries, AUTHORITATIVE\_INSTRUCTION, CONTINUITY\_PARTICIPANT\_ROUTING, ACCOUNTABLE\_FUNCTION, ASSURANCE\_CONTINUITY and PROFESSIONAL\_CONTINUITY, including current/next material participants/functions and current/next Professional Participants where applicable, without copying full external substantive payloads.

## **9.4 03 \- Work Tracker**

CWS conversation-work continuity only, not Project authority. Retain Responsible Professional Participant(s) and Next Required Professional Participant(s). Add Responsible Continuity Participant(s), Responsible Participant Type(s), Next Required Continuity Participant(s) and Next Required Participant Type(s). Create a Work Transition only when CWS work-continuity state actually changes; do not mirror Project WBS/task history.

## **9.5 04 \- Decisions**

Stores material authoritative instruction/decision lineage only when durable traceability is required. Type semantics include DECISION \| REQUIREMENT \| DIRECTIVE \| CONSTRAINT \| PROHIBITION \| PRESERVATION\_BOUNDARY \| TARGET \| SCENARIO\_PARAMETER \| GUARDRAIL. Lifecycle/status MUST preserve current/effective, superseded, invalidated or resolved semantics as applicable without treating an instruction as proof of execution. A Decision projection is not automatically required for every event.

## **9.6 05 \- References, 06 \- Issues, 07 \- Conversations**

References store bounded authoritative pointers and verification state. Issues store material blocker/risk/conflict/write/integrity/recovery state. Conversations store append-only conversation lineage and observed platform metadata. These projections MUST NOT duplicate external substantive systems of record.

## **9.7 08 \- Checkpoints**

Checkpoint Type is INITIAL \| AUTO \| FORCED\_UPDATE \| MILESTONE \| HANDOVER \| RESUME \| STOP \| RECOVERY \| STORAGE\_ROLLOVER. A separate APPROVAL checkpoint type is not required: material approval/authorization uses MILESTONE unless another existing type is more precise. STORAGE\_ROLLOVER identifies a verified closing/opening storage-generation reconstruction boundary. Checkpoint records MUST identify decision/authorization reference, Project checkpoint ref where applicable, Continuity Participant Summary, Material Instruction / Constraint Ref when applicable, and bounded Professional Participant Summary when Professional participation is material.

## **9.8 09 \- Session Control**

Append-only lifecycle, attachment, stop/resume and remove/disposition projection. Session Control must remain lean and must not duplicate PREPARE/COMMIT journal rows merely for narration.

## **9.9 99 \- Schema**

99 \- Schema MUST record current schema identity, controlled vocabularies, required fields/types, deterministic record-ID grammar, row-shape rules, uniqueness constraints, general continuity-participant semantics, Professional Handler specialization, Independent Assurance separation, material authoritative-instruction persistence and lifecycle, persistence tiers, Project/CWS synchronization, Project Continuity Integrity Check semantics and bounded evidence representation, PROJECT \+ BOUND Registry companion-control applicability/currentness/failure semantics, generalized integrated resume/no-proxy contract, PREPARE/COMMIT protocol, checkpoint/reconstruction rules, corruption/recovery rules, data minimization and backward-compatibility rules. Structural Schema Version and any informational Service Version metadata MUST remain distinct from the dynamically resolved current LUN-CWS authority; informational version metadata MUST NOT be used as an authority selector.

## 9.10 Storage Generation, Row-Cap & Rollover Contract

CWS logical identity is independent from physical workbook generation. For every current-inventory Session ID, the canonical Session Folder contains one minimal Session Manifest and exactly one ACTIVE / writable storage generation plus zero or more SEALED historical predecessor generations. The Session Manifest is a compact routing/fencing control only: Session ID/folder identity, active generation/workbook, Storage Epoch, in-progress rollover correlation/operation state, and minimum seal pointer. It MUST NOT become a second journal, Project Tracker, objective store or Professional source of truth.

# 

Each canonical workbook tab has a hard operational ceiling of physical last-used row 1000, including the header. Allocated grid rowCount is not used-row consumption. Before every state-changing CWS transaction, the service MUST preflight each affected canonical tab using the complete pending write plan plus the calculated minimum rows required to close and roll over safely. If any projected last-used row would exceed 1000, the original semantic transaction MUST NOT start; storage rollover executes first. Arbitrary percentage thresholds or fixed unvalidated reserve counts MUST NOT substitute for the actual write plan.

# 

Automatic pre-write rollover and explicit /cws rollover \<session-ref\> use the same deterministic engine. Rollover preserves Session ID, Session Name, objective, Context Class, Project binding, lifecycle, attachment, Conversation Ref lineage, authorization boundary, current effective material authoritative-instruction state required for reconstruction, materially applicable continuity participant/accountable-function state including Professional continuity where applicable, and global monotonic logical identifiers. Only Storage Generation, Workbook ID and Storage Epoch change. Rollover is a storage transition only: it is not a new CWS, Project, handover, resume, rebaseline or new Conversation Ref.

# 

Cross-workbook rollover is a fail-closed multi-step transaction, not a falsely atomic database transaction. The service fences normal writes, marks rollover in progress, prepares and validates the successor generation, establishes a complete verified closing reconstruction boundary in the predecessor and complete verified opening reconstruction boundary in the successor, seals the predecessor before the successor becomes ACTIVE, advances the Session Manifest epoch/pointer, performs readback, and resumes ordinary writes only after Service Integrity QA passes. A brief zero-active-writable transition is permitted during controlled cutover; two simultaneously writable ACTIVE generations are prohibited. Interrupted rollover MUST recover idempotently from the same correlation/successor evidence and MUST NOT blindly create another generation. Stale writers targeting a superseded Storage Epoch MUST be rejected.

# 

SEALED means service-enforced historical no-normal-write state with durable generation/seal lineage; it MUST NOT be represented as WORM, cryptographically immutable or tamper-proof unless a separately verified control establishes that stronger property. Historical generations preserve audit/recovery evidence and MUST NOT be silently edited. Corrections are new committed current-generation events referencing historical evidence.

# 

Existing coherent schema 1.1/1.2/2.0 and prior coherent Schema 3.0 sessions remain readable. Controlled v3 adoption preserves the existing Session ID and workbook file identity as G001 and does not rewrite historical records merely to match v3. A safe existing generation may remain ACTIVE after controlled adoption when row capacity and writer-fencing conditions pass. If an existing generation is already at/over the v3 operational cap or cannot safely write the required rollover closure, recovery MAY establish G002 from the latest valid reconstruction state without forcing new writes into the exhausted predecessor, then seal G001. ACTIVE legacy cutover requires verified v3-capable writer/fencing or controlled detachment so a stale pre-v3 writer cannot bypass the new storage contract.

# 

## 9.11 Project CWS Session Registry Companion Control

For PROJECT \+ BOUND operation, the Project CWS Session Registry is a separate CWS service companion-control artifact governed by Section 7.6. It is NOT a twelfth CWS Session Workbook tab, Session Manifest, CWS journal, Project Tracker, Professional source of truth, Domain QA record or approval authority.

The current canonical reusable template is resolved dynamically from the current LUN-CWS controlled repository. Registry Template Revision is a distinct version class from CWS Session Schema Version, Manifest Version, package/release identity and provider/platform version.

The canonical template control surface MUST support one Registry artifact per Project identity when applicable, one canonical Registry row per Project ID \+ CWS Session ID, bounded source pointers, CWS inventory/lifecycle/attachment projections, Last Verified CWS Event/Checkpoint, Project↔CWS synchronization/currentness state, reconciliation health, remove/archive projection, data minimization, authority boundaries and deterministic controlled values without duplicating Project or CWS source truth.

# 

# **10\. IDENTIFIER GRAMMAR & COMPATIBILITY**

Snapshot IDs continue to use CWS-SNAP-YYYYMMDD-NNN-NNNNNN; historical CWS-SNP-\* identifiers remain valid and MUST NOT be renumbered. Session ID, Conversation Ref, Event ID, Checkpoint ID, Correlation ID, Decision ID, Issue ID, Work Transition ID and Session Control ID use deterministic CWS-scoped grammar and global monotonic sequencing across storage generations where applicable; rollover MUST NOT reset logical sequences. Existing coherent schema 1.1/1.2/2.0 and prior coherent Schema 3.0 sessions remain readable under backward compatibility and are adopted through controlled migration rather than silent historical rewrite.

## **11.2 Machine-Checkable Invariants**

Before state-changing PASS, Service Integrity QA MUST verify as applicable: Event Seq unique and monotonic; Event ID unique; Previous Event ID points to the immediate journal predecessor; COMMIT references the exact PREPARE/correlation context; required event row shape is complete; projection Source Event resolves to a valid committed operation; Decision/Work Transition/Checkpoint/Snapshot identifiers are unique; Checkpoint→Snapshot and Through Event references resolve; Previous Checkpoint resolves; immutable initial Session baseline was not overwritten; and a corrupted prerequisite prevents FULL / VERIFIED / READY status.

## **12.1 Mandatory Decision Boundary Checkpoints**

A material approval, authorization, Project gate/checkpoint, accepted baseline/rebaseline, Design Freeze/material design approval, material acceptance, recovery boundary or decision that changes permitted/prohibited next action MUST create a full checkpoint/snapshot after the authoritative state is established. Mandatory decision continuity is not waste.

## **12.2 Full Snapshot Content**

A full snapshot MUST be complete but bounded. It preserves current objective, lifecycle/attachment, Project binding, still-valid material authoritative instructions and decisions, approval/authorization boundaries, known-good completed scope, open material work, mutation state, blockers, current/next Continuity Participant(s) and accountable function(s), current/next Professional participants where applicable, bounded assurance-continuity state where applicable, authoritative pointers, current checkpoint relationship, Resume Readiness and Exact Next Safe / Authorized Action. It MUST NOT dump full transcript or duplicate full Project/domain history.

## **13.1 Integrity Failure**

Missing Event Seq, duplicate Event Seq/Event ID, broken immediate Previous Event chain, invalid PREPARE/COMMIT relationship, malformed required row, duplicate record identity, missing checkpoint/snapshot reference, invalid Through Event, overwritten immutable baseline, or equivalent structural defect is SESSION HISTORY INTEGRITY FAILURE until reconciled.

## **13.2 Forward Recovery**

Historical defect evidence MUST be preserved. Missing or corrupt historical content MUST NOT be fabricated. Recovery uses proven evidence to establish the last valid boundary, records the integrity exception/correction/recovery, reconciles only affected current state, and creates a new clean verified checkpoint/snapshot. Silent historical rewriting is prohibited except restoration of a provably immutable baseline under separately authorized corrective action with explicit evidence trail.
