# CWS State Machine, Journal, Storage Generation, Concurrency and Recovery

## 1. Durable identity

One CWS has one immutable logical Session ID, one Session Name, one coherent objective, one stable canonical Session Folder, one minimal Session Manifest, and a monotonic workbook-generation chain. Workbook ID/Generation never replaces Session ID.

A Session ID is permanently consumed only after coherent INITIAL committed history exists and is never recycled after stop/remove/archive.

## 2. Context

Context Class: `PROJECT | NON_PROJECT`.

Project Binding: `NONE | BOUND | REQUIRES_RESOLUTION` as applicable.

`00 - Session` remains immutable initial identity/context baseline. Later changes are committed through journal/projections/snapshots.

## 3. Lifecycle and attachment

Persistent lifecycle: `ACTIVE | STOPPED`.

Attachment: `ATTACHED | DETACHED`.

Chat loss/UI/model/session change does not itself change lifecycle.

Allowed durable service transitions retain prior behavior: INITIAL->ACTIVE+ATTACHED; handover ACTIVE+ATTACHED->ACTIVE+DETACHED; resume ACTIVE+DETACHED or STOPPED+DETACHED -> ACTIVE+ATTACHED; stop -> STOPPED+DETACHED; remove archives STOPPED logical session. Abrupt conversation loss may leave durable `ACTIVE+ATTACHED` referencing a stale prior Conversation Ref; recovery treats this as a transient recovery condition, not a fabricated durable DETACH transition.

## 4. Storage-generation state

Generation operating state: `PREPARED | ACTIVE | SEALED`.

- `PREPARED`: successor exists but is not ordinary writable authority.
- `ACTIVE`: sole ordinary writable generation for the current logical session.
- `SEALED`: service historical predecessor; ordinary writes prohibited.

Lifecycle, attachment, and storage generation are independent state dimensions.

Normal invariant: `COUNT(writable ACTIVE generation for current Session ID) = 1`.

Controlled rollover may temporarily produce zero writable ACTIVE generations. More than one is prohibited.

## 5. Storage Epoch and fencing

Manifest Storage Epoch identifies the current active-writer generation contract. Every state-changing writer must verify current Manifest active generation + Epoch immediately before mutation/commit. A stale writer carrying superseded generation/Epoch fails closed.

Manifest/generation mismatch, duplicate ACTIVE, unknown successor, or unresolved in-progress rollover state blocks ordinary semantic writes until recovery.

## 6. Conversation binding and multi-session behavior

A conversation may carry multiple distinct Session IDs plus at most one verified Current Operational CWS Target for omitted-target operations. `SESSION ATTACHMENT != CURRENT OPERATIONAL TARGET`.

Same Session ID conflicting/duplicate/unresolved binding => STOP. New sessions never inherit another session's Project binding implicitly.

## 7. Persistence classes

`NO_WRITE`: read-only inspection/help/list/status/diagnostics/unchanged QA/intermediate reasoning with no valid material future continuity effect.

`BOUNDED_DELTA_EVENT`: material continuity change without full boundary.

`CHECKPOINT_REQUIRED`: initial/update/handover/stop/recovery/material approval or other current-authority reconstruction boundary, including a material authoritative requirement/directive/constraint/prohibition/preservation boundary that establishes/replaces a controlling reconstruction boundary. `STORAGE_ROLLOVER` creates a verified storage reconstruction boundary when rollover occurs.

`TONE, CAPITALIZATION, EMPHASIS OR REPETITION ALONE != PERSISTENCE TRIGGER`. `VALID AUTHORITY + MATERIAL FUTURE CONTINUITY EFFECT = PERSISTENCE TRIGGER`. Conversation/non-Professional form cannot suppress a valid material continuity consequence.

## 8. Material instruction and participant continuity state

Material authoritative instruction types are `DECISION | REQUIREMENT | DIRECTIVE | CONSTRAINT | PROHIBITION | PRESERVATION_BOUNDARY | TARGET | SCENARIO_PARAMETER | GUARDRAIL`. Instruction lifecycle distinguishes current/effective, superseded, invalidated, and resolved as applicable.

Participant Type is `DIRECTOR_OR_AUTHORIZED_USER | PROFESSIONAL_DOMAIN | INDEPENDENT_ASSURANCE_FUNCTION | PROJECT_CONTROL | OPERATIONAL_SERVICE | ACCOUNTABLE_FUNCTION | OTHER_AUTHORIZED_PARTICIPANT`. Generic participant state and Professional Handler state are separate dimensions. A missing materially required participant/function prevents false Integrated Work Continuation READY; never synthesize or proxy the missing participant.

Independent Assurance state is pointer-first and bounded; CWS never becomes the Auditor or assurance record system.

## 10. Capacity preflight state transition

No semantic state-changing operation may enter PREPARE until capacity preflight passes.

Per affected canonical tab:

`last-used row + complete pending transaction rows + calculated safe rollover-closure rows <= 1000`.

If false, transition to `ROLLOVER_REQUIRED` before semantic PREPARE. After successful rollover, recompute original transaction preflight in successor.

For `PROJECT+BOUND` operations that materially rely on or persist Project-derived continuity, a second transient admission guard follows successful storage preflight: `PROJECT_CONTINUITY_CHECK_REQUIRED -> PROJECT_CONTINUITY_PASS | PROJECT_CONTINUITY_BLOCKED`. These are operation/recovery conditions, not new persistent lifecycle values. `PROJECT_CONTINUITY_BLOCKED` stops before affected semantic PREPARE.

## 10. Journal protocol

For a material operation after preflight:

1. read latest committed tail/checkpoint plus Manifest/ACTIVE generation/Epoch;
2. allocate deterministic Event/Correlation/projection IDs;
3. append PREPARE;
4. append only required projections;
5. re-read immediate predecessor and verify optimistic concurrency + Epoch fencing;
6. validate row shape, uniqueness, references, row cap, and storage invariants;
7. append COMMIT referencing exact PREPARE/correlation;
8. create required checkpoint/snapshot;
9. read back;
10. Service Integrity QA.

PREPARE without COMMIT and orphan projections are non-effective.

## 11. Rollover state machine

Canonical phases:

`NORMAL_ACTIVE`
-> `ROLLOVER_FENCED`
-> `SUCCESSOR_PREPARED`
-> `SUCCESSOR_VALIDATED`
-> `PREDECESSOR_SEALED`
-> `MANIFEST_CUTOVER`
-> `SUCCESSOR_ACTIVE`
-> `ROLLOVER_VERIFIED`
-> `NORMAL_ACTIVE`.

Required controls:

- one deterministic correlation + successor identity;
- ordinary writes fenced before cutover work;
- successor opening full reconstruction boundary is complete and validated;
- predecessor closing boundary created where safe; exhausted legacy predecessors use governed recovery instead of invalid writes;
- predecessor is SEALED before successor becomes ordinary ACTIVE/writable;
- Manifest active pointer and Epoch advance are read back;
- global Event/Checkpoint/Snapshot/Decision/etc. sequences continue, never reset;
- no two writable ACTIVE generations;
- interrupted rollover recognizes/reuses same successor/correlation;
- stale writer to superseded Epoch rejected.

## 12. Reconstruction

Normal Schema 3.1 reconstruction (and backward-compatible prior schema reconstruction):

`ACTIVE generation latest valid full boundary + all valid committed operations after Through Event = current CWS continuity state`.

A successor opening boundary must support normal resume without predecessor access. Historical generations are audit/forensic/recovery evidence, not routine reconstruction dependencies.

## 13. Recovery

Historical defects remain evidence. Never fabricate or silently rewrite corrupt/missing history.

Forward recovery establishes last proven valid logical state, records the exception, reconciles affected current state, and creates a new clean boundary where required.

Rollover recovery cases include:

- recognized PREPARED successor with old generation still active: validate and continue same rollover;
- predecessor sealed + successor prepared/non-active: recover/complete the same successor cutover;
- zero active with coherent in-progress correlation: deterministic recovery;
- multiple active or conflicting Manifest/generation state: fail closed for manual reconciliation;
- legacy predecessor exhausted: construct successor from latest valid reconstruction state without forcing invalid predecessor writes.

If Project is ahead of CWS, preserve Project truth, verify the current Project/right-source boundary, complete bounded Project Continuity Integrity, and persist only the missing continuity consequence. Never roll Project state back merely to match CWS.

Abrupt-loss recovery may begin from durable `ACTIVE+ATTACHED` when the recorded prior conversation is unavailable/stale. Reconstruct durable state and verify same-Session attachment/binding/concurrency evidence. If there is no genuine current concurrent attachment conflict, perform forward recovery by establishing a new Conversation Ref while preserving historical attachment evidence; do not fabricate a historical DETACH. Genuine/unresolved same-Session concurrent attachment fails closed.

## 14. Re-execution guard

If interrupted/failed/uncertain work may already have changed external actual state, reconcile actual state before repeating side effects. `RECONCILE BEFORE RE-EXECUTION`.

Repeated coherent stop is idempotent. Duplicate operation or rollover identity fails closed rather than replaying blindly.

## Registry integration states and transitions

Registry integration is orthogonal to CWS lifecycle/attachment. Minimum integration states are `REGISTRATION_REQUIRED`, `CURRENT`, `STALE`, `CONFLICTING`, `UNAVAILABLE`, `REQUIRES VERIFICATION`, and `RECONCILIATION_REQUIRED`. CWS lifecycle may be valid while Registry integration is not current. A new PROJECT+BOUND Session receives a Registry row only after coherent INITIAL COMMIT/readback. No Registry state may fabricate ACTIVE/STOPPED, ATTACHED/DETACHED, Conversation Ref, Event, Checkpoint, generation or Project Gate truth. Cross-store failure preserves the last valid Project/CWS state and leaves Registry reconciliation pending.



## 13. Reconstruction and readiness dimensions

Track service reconstruction and integrated-work readiness as separate dimensions:

- `CWS_SERVICE_RESUME = PASS | NON-PASS | BLOCKED`;
- `INTEGRATED_WORK_CONTINUATION = READY | DEPENDENT / NOT READY | BLOCKED`.

Service reconstruction PASS requires coherent logical session/storage state. Integrated READY additionally requires materially sufficient current authority/evidence and all materially required participant/accountable-function/Professional reconstruction or current-stage dependency resolution.

A missing required participant never becomes CWS or Host proxy output. A stale Project/domain/runtime pointer never becomes current truth.

### Reconstruction sufficiency
A full reconstruction boundary is sufficient only when a fresh authorized operator/AI can continue the material work without unstored transcript, hidden memory, guessed authority/rationale/evidence/authorization, or material rediscovery that should have been durable. Preserve or deterministically point to objective, current instructions/decisions, accepted known-good state, open work, blockers, evidence, participant/Professional attribution, lifecycle, authorization, no-loss constraints, and Exact Next Safe / Authorized Action.

### Detailed-record acceptance
Reject an under-detailed material record even if structurally valid when zero-assumption reconstruction is not possible. Accept compact records only when they remain reconstruction-complete. Preserve historical concise records and use forward recovery/checkpoint supplementation instead of historical rewrite.

### Five-principle gate
For every material continuity/persistence/checkpoint/HANDOVER/RESUME/recovery/PROJECT+BOUND/New Chat decision, require attributable `IMPORTANT`, `ESSENTIAL`, `SUSTAINABILITY`, `EFFECTIVE`, and `EFFICIENT` evidence in that precedence. Missing mandatory evidence prevents affected READY/PASS/Service Integrity from being represented satisfied. The persistence class remains independent: legitimate NO_WRITE creates no durable event solely for this evidence.

### New Chat transition
New Chat never inherits transient attachment/current target. Planned HANDOVER and abrupt-loss RESUME must converge on deterministic Session identity and one shared minimum-sufficient continuation package; materially applicable Professional Skills reconstruct their own state independently.
