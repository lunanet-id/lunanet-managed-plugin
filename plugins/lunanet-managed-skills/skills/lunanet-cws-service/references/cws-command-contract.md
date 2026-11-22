# CWS Command and Smart Operation Contract

## 1. Canonical slash grammar

```text
/cws
/cws help
/cws start "<session name>" [objective]
/cws list
/cws status [<session-ref>]
/cws status full [<session-ref>]
/cws update [<session-ref>]
/cws handover [<session-ref>]
/cws rollover <session-ref>
/cws resume <session-ref>
/cws stop [<session-ref>]
/cws remove <session-ref>

<session-ref> ::= <session-id> | <session-name>
```

`full` immediately after `status` is reserved status-mode syntax.

May omit ref only through one verified Current Operational CWS Target: `status`, `update`, `handover`, `stop`.

Require explicit ref: `rollover`, `resume`, `remove`.

## 2. Executable intent and target resolution

Slash invocation executes only when `/cws` is the first non-whitespace token and is a direct instruction. Clear direct natural-language/compound intent may map to a canonical operation only when action, target, and authorization are deterministic.

Questions, examples, quotes, documentation, historical mentions, and ambiguity are non-executable.

Existing-session target order:

1. exact Session ID explicitly supplied;
2. explicit Session Name by exact normalized equality then case-insensitive normalized equality;
3. one verified conversation-bound Current Operational CWS Target only where the command permits omission;
4. otherwise `STOP — EXPLICIT CWS SESSION ID / SELECTION REQUIRED`.

Never infer target from Drive latest/only/recency, Project similarity, objective, or chat title.

## 3. Help minimum payload

`/cws` aliases `/cws help`; both are `NO_WRITE`.

Help must state every command, argument shape, optional-versus-explicit target rules, compact/full status distinction, reserved `full`, fail-closed ambiguity/no Drive guessing, `/cws rollover <session-ref>` semantics, and STOPPED-only whole-session-folder archive behavior for remove.

## 4. Start

`/cws start "<session name>" [objective]`

- Require explicit coherent Session Name/objective before durable creation.
- Resolve PROJECT/NON_PROJECT independently; never inherit another session's Project binding implicitly.
- Validate current template, exactly 11 canonical tabs, structural Schema Version 3.1, required `99 - Schema` controls, and compatibility with the current dynamically resolved `LUN-CWS-001` contract. A Service Version field, when present as implementation metadata, is not an authority selector.
- Enumerate complete valid current + archive Session IDs and allocate `max(NNN)+1`; never recycle gaps.
- Recheck candidate ID before folder/workbook creation and before INITIAL COMMIT.
- Create one canonical Session Folder, one minimal Session Manifest, and `G001` workbook.
- Persist INITIAL PREPARE/projections/COMMIT plus initial full checkpoint/snapshot in `G001`.
- Set Manifest active pointer/Storage Epoch only after required readback/integrity checks.
- PASS only after folder + Manifest + G001 identity and reconstructability verify.

## 5. List

Read-only logical-session inventory discovery. Enumerate discoverable current Session Folders and resolved lifecycle/active-generation state. Removed/archive sessions do not appear. Disclose PARTIAL/DEGRADED discovery. Never auto-select a target.

## 6. Compact/full status

`/cws status [<session-ref>]` and `/cws status full [<session-ref>]` are `NO_WRITE`.

Resolve logical Session Folder -> Manifest -> sole ACTIVE generation -> reconstruct current state. Full mode may expose bounded Generation/Epoch/integrity/recovery state when useful. Never expose secrets, transcripts, or wholesale Project/domain/source payloads.

## 7. State-changing preflight

Before `update`, `handover`, `stop`, resume mutations, automatic maintenance, or any other semantic write:

1. resolve Manifest + ACTIVE generation + Storage Epoch;
2. build the complete pending transaction row plan;
3. calculate minimum safe rollover-closure rows per affected canonical tab;
4. compare projected physical last-used row to hard ceiling 1000 including header;
5. if any projection exceeds 1000, rollover before semantic PREPARE and then re-preflight the original operation;
6. if `PROJECT+BOUND` and the operation materially relies on or persists Project-derived continuity, resolve the required current Project/right-source evidence and complete bounded Project Continuity Integrity; PASS permits semantic PREPARE, while `UNKNOWN | UNVERIFIED | INSUFFICIENTLY_EVIDENCED | STALE | CONFLICTING | UNAVAILABLE` blocks the affected PREPARE.

Allocated grid `rowCount` is not used-row consumption. No arbitrary reserve percentage or fixed unvalidated reserve count. Storage-only rollover does not by itself trigger broad Project rediscovery.

## 8. Update

`/cws update [<session-ref>]`

Requires ACTIVE. Run capacity preflight first. Reconcile bounded current continuity, persist PREPARE/projections/COMMIT, create FORCED_UPDATE full checkpoint/snapshot, read back, Service Integrity QA, then PASS. STOPPED => BLOCKED with resume as next action.

## 9. Handover

`/cws handover [<session-ref>]`

Requires ACTIVE and deterministic target. Run capacity preflight. Reconcile continuity; commit HANDOVER and full checkpoint/snapshot; preserve ACTIVE lifecycle; detach only after durable PASS; return exact Session ID continuation identity.

Full-project handover follows Project-first/CWS-second. Read-only full-project handover performs zero mutation/checkpoint/detach.

## 10. Rollover

`/cws rollover <session-ref>` requires explicit target and uses the same engine as automatic rollover.

The operation is a storage transition, not a new CWS/Project/handover/resume/rebaseline/Conversation Ref.

Required behavior:

1. resolve exact Session Folder, Manifest, sole ACTIVE generation, latest valid continuity boundary, and current Storage Epoch;
2. reject unresolved/multiple-active/ambiguous generation state;
3. allocate one deterministic correlation and one successor Generation;
4. fence semantic writes and mark rollover in-progress;
5. create successor `PREPARED` / not ordinary-writable;
6. seed complete opening reconstruction boundary and global logical counters;
7. read back/validate successor;
8. create predecessor closing boundary where safe; for exhausted legacy predecessor use governed recovery without forcing invalid writes;
9. seal predecessor before successor is ordinary ACTIVE/writable;
10. advance Manifest pointer + Storage Epoch and activate successor as sole writable generation;
11. read back Manifest/predecessor/successor; validate lineage, no ID reset, no two ACTIVE writable, opening-boundary reconstructability, stale-writer fencing, and Service Integrity;
12. create/resolve `STORAGE_ROLLOVER` checkpoint evidence and PASS only after verified cutover.

Interrupted rollover must reuse the same recognized successor/correlation. Never blindly create another successor. A brief zero-active state is permitted during controlled cutover; two writable ACTIVE generations are prohibited.

## 11. Resume

`/cws resume <session-ref>` requires explicit target.

Resolve Session Folder/Manifest/sole ACTIVE generation. Support `STOPPED+DETACHED -> ACTIVE+ATTACHED`, `ACTIVE+DETACHED -> ACTIVE+ATTACHED`, and controlled forward recovery when durable state remains `ACTIVE+ATTACHED` to a previous conversation that is unavailable/stale after abrupt loss. Prior handover is not required.

For stale prior `ACTIVE+ATTACHED`, reconstruct durable state, verify same-Session attachment/binding/concurrency evidence, and distinguish stale historical attachment from a genuine current concurrent attachment. If no genuine conflict exists, preserve historical attachment evidence and establish the new Conversation Ref without fabricating a historical DETACH. Any unresolved genuine same-Session conflict fails closed.

Validate Manifest/generation/Epoch, journal chain, latest full opening/current boundary, later commits, current authority, and materially changed actual state. Normal resume must not require historical predecessor generations when the ACTIVE generation opening boundary is valid. For `PROJECT+BOUND`, complete bounded Project Continuity Integrity before integrated work continuation is marked READY.

Establish new Conversation Ref/current target only after CWS integrity PASS and applicable Project-continuity admission. One resume uses one shared Resume Context Package and all materially required continuity participants/accountable functions. Materially applicable Professional Skills reconstruct their own state independently; non-Professional participants/functions are not simulated as Professional Skills. Missing materially required participant/function keeps Integrated Work Continuation DEPENDENT / NOT READY. Keep CWS Service Resume State distinct from Integrated Work Continuation State.

## 12. Stop

`/cws stop [<session-ref>]`

Stop only CWS. Run capacity preflight. Commit STOP full checkpoint/snapshot and transition to STOPPED+DETACHED. Repeated coherent stop is idempotent `PASS — ALREADY STOPPED`.

## 13. Remove

`/cws remove <session-ref>` requires explicit target and STOPPED lifecycle.

Archive the entire logical Session Folder, including Manifest and retained generations, from current inventory to service-local archive where supported. Preserve Session ID/history. Ordinary remove never physically deletes records or implies disposal authority.

## 14. Legacy adoption

Existing coherent schema 1.1/1.2/2.0 and prior coherent Schema 3.0 workbooks remain readable. Controlled adoption preserves same Session ID and existing workbook file ID as `G001`, creates Session Folder/Manifest, and does not rewrite historical rows/schema identity.

`G001` may remain ACTIVE only when row capacity and Schema 3.1-capable writer/fencing controls pass. If at/over cap or unable to write safe closure, establish `G002` from latest valid reconstruction state, validate it, seal `G001`, and activate `G002` without forcing writes into exhausted history.

## 15. General continuity persistence rules

Before any potential continuity write, apply `VALID AUTHORITY + MATERIAL FUTURE CONTINUITY EFFECT = PERSISTENCE TRIGGER`. Tone, capitalization, emphasis, repetition, conversational form, or non-Professional origin alone are never triggers and never suppress a valid material continuity change.

Material authoritative instruction types: `DECISION | REQUIREMENT | DIRECTIVE | CONSTRAINT | PROHIBITION | PRESERVATION_BOUNDARY | TARGET | SCENARIO_PARAMETER | GUARDRAIL`. Preserve minimum-sufficient wording and lifecycle; do not treat directive as execution or requirement as implementation.

Use Participant Type: `DIRECTOR_OR_AUTHORIZED_USER | PROFESSIONAL_DOMAIN | INDEPENDENT_ASSURANCE_FUNCTION | PROJECT_CONTROL | OPERATIONAL_SERVICE | ACCOUNTABLE_FUNCTION | OTHER_AUTHORIZED_PARTICIPANT`. Generic participant fields coexist with exact Professional Handler fields; never fabricate Professional participation for a non-Professional actor.

## 16. Persistence and Project-first rules

Classify every continuity interaction `NO_WRITE | BOUNDED_DELTA_EVENT | CHECKPOINT_REQUIRED`.

For PROJECT+BOUND material consequences:

`MATERIAL RESULT -> Project/Tracker update first when Project-controlled state changes -> Project readback/PASS -> CWS Project Continuity Integrity -> CWS continuity update -> CWS readback/Service Integrity`.

If Project is ahead of CWS after a CWS failure, preserve valid Project truth, verify the current Project boundary, run Project Continuity Integrity, and persist only the missing CWS consequence. Never roll Project state back to match CWS. Project Domain QA and CWS Project Continuity Integrity remain distinct.

Storage rollover alone never creates Project approval/gate/rebaseline state.

## PROJECT + BOUND Registry companion-control behavior

For PROJECT+BOUND commands, apply the current LUN-CWS-001 Project CWS Session Registry contract. The Registry container must be resolved before integrated readiness; a new Session row is registered only after coherent INITIAL COMMIT/readback. `status` remains NO_WRITE and may expose Registry `CURRENT|STALE|CONFLICTING|UNAVAILABLE|REQUIRES VERIFICATION|REGISTRATION_REQUIRED|RECONCILIATION_REQUIRED` as bounded companion-control state. State-changing commands must never use the Registry as Project/CWS truth or target-selection authority. After a valid CWS write/readback, return the bounded Project-side Registry reconciliation requirement. STOP projects STOPPED/DETACHED; REMOVE retains the historical Registry row and projects ARCHIVED. Registry failure never rolls back valid CWS or Project source truth.



## Command-level reconstruction controls

### START with material pre-existing work
Before `start` commits a new logical session when material work already exists in the destination conversation/context, reconcile that work against current authority and classify what must be preserved into the initial reconstruction boundary. Do not create a session that discards or silently replaces current material instruction, decision, known-good work, open work, blocker, evidence, attribution, authorization, or exact next action. If materially required authority/evidence is unresolved, stop only the dependent START result.

### HANDOVER / RESUME sufficiency
A successful HANDOVER must establish a durable boundary sufficient for an authorized destination conversation to reconstruct without prior-chat transcript or hidden memory. Detach only after that boundary and required Service Integrity checks pass.

A successful RESUME must resolve exact session identity, reconstruct from the latest valid full boundary plus later valid commits and current authority/evidence, then report separately:
- `CWS Service Resume State`;
- `Integrated Work Continuation State`;
- unresolved material dependencies;
- `Exact Next Safe / Authorized Action`.

Never imply `READY` from service PASS when a required participant, Professional, authority, Project input, actual-state source, evidence, or authorization remains unresolved.

### New Chat identity
A new conversation never inherits transient attachment/current target implicitly. Destination identity requires either an exact Session ID in a valid continuation package or an explicit valid session reference. Do not use Drive recency, apparent uniqueness, or 'latest' inference.

### Five-principle evidence and persistence
For every material command result that changes or establishes a continuity boundary, apply `IMPORTANT + ESSENTIAL + SUSTAINABILITY -> EFFECTIVE -> EFFICIENT` and expose attributable evidence. Persistence still follows `NO_WRITE | BOUNDED_DELTA_EVENT | CHECKPOINT_REQUIRED`; never manufacture a write solely to prove a legitimate NO_WRITE decision.
