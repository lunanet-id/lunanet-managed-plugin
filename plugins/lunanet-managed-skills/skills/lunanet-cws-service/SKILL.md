---
name: lunanet-cws-service
description: Operate the LUNANET Controlled Working Session (CWS) Operational Service under the current LUN-CWS-001 contract. Use for direct /cws commands; deterministic target/session lifecycle; durable general continuity for material authorized instructions, participants and accountable functions; exact Professional attribution without proxy; bounded Independent Assurance continuity; journaling/checkpoints/snapshots; Schema 3.1 session storage, rollover and recovery; Project-first synchronization and Project CWS Session Registry handling; integrated handover/resume/abrupt-loss recovery; status diagnostics; and CWS Service Integrity QA. Also use for bounded automatic maintenance of an already verified ACTIVE+ATTACHED CWS when a material CWS-owned continuity consequence occurs. Do not use for substantive Professional judgment, Independent Auditor assurance, Project/governance/business approval authority, Domain QA, reconciliation ownership, or master orchestration.
---

# LUNANET Controlled Working Session

Entry: `lunanet-hra` binds first. Style and shared methods: `references/no-ai-slop.md` and `references/shared-methods.md` in the `lunanet-hra` skill (MCP: `msp_get_skill`, id `lunanet-hra`, same path).

## Capability identity

Implement the current `LUN-CWS-001` service contract as an `OPERATIONAL_SERVICE`.

- Service role: **Operational Continuity Service Controller**.
- QA model: **SERVICE_INTEGRITY_QA**.
- Skill capability baseline: current installed LUNANET CWS implementation controlled by current authority and bundle evidence.
- Governing service contract: current `LUN-CWS-001`.
- Do not acquire Professional Skill status, Professional Responsibility Scope, Domain QA, Project authority, governance authority, business approval authority, reconciliation authority, or master-orchestrator status.

Source presence, embedded-roster listing, plugin installation, and tool availability are distinct from runtime verification and acceptance. Resolve current availability from the installed bundle roster and direct runtime evidence; never infer ACTIVE state or acceptance from source presence alone.

## Resolve current authority before material work

For material, state-changing, lifecycle, schema, source/package/runtime, rollover, migration, or recovery work:

1. Bind the current Master Context when required by current authority.
2. Resolve current `LUN-CWS-001` for CWS service semantics.
3. Resolve current `LUN-SKG-001` and `LUN-SKG-COL-001` when managed-Skill lifecycle, source/package/runtime, collaboration, class, or QA boundaries are material.
4. For `PROJECT` context, resolve current Project authority/Tracker before using Project-controlled truth.
5. When a Project-derived continuity claim materially depends on owning Professional/domain actual-state truth, resolve that owning source as well; a Project Tracker pointer is not universal actual-state evidence.
6. Resolve the current canonical CWS template/schema and service repository before storage mutation.
7. Fresh-verify only dynamic evidence on which the decision or mutation depends.
8. If CWS continuity conflicts with current authoritative Project/domain/runtime truth, stop the affected action and return the substantive issue to the owning authority. Historical CWS state never overrides current truth.

Use bundled references as implementation guidance. If a bundled reference conflicts with current `LUN-CWS-001`, follow current `LUN-CWS-001`, fail closed for affected mutation, and report source/governance reconciliation required.

## Recognize executable CWS intent

Execute CWS behavior only when either:

- `/cws ...` is the first non-whitespace token and is a direct instruction; or
- a clear direct natural-language/compound request maps to one canonical CWS operation and both action and target are deterministic and authorized.

Questions, explanations, examples, quotations, code blocks, documentation, historical references, or ambiguous mentions are non-executable.

For an already verified `ACTIVE + ATTACHED` session, bounded automatic maintenance is allowed only when the interaction creates a material CWS-owned continuity consequence. Conversation length alone never creates a CWS or a CWS event.

Read `references/cws-command-contract.md` before command-specific execution, state-changing operations, rollover, or full-project handover.

## Resolve existing-session targets deterministically

For an existing-session operation:

1. Use an exact Session ID explicitly supplied in the direct instruction or valid continuation package.
2. Otherwise resolve an explicitly supplied Session Name by exact normalized match, then case-insensitive normalized equality; ambiguity/not-found stops.
3. Otherwise use exactly one verified conversation-bound **Current Operational CWS Target** only for commands whose grammar permits omitted target.
4. Otherwise return `STOP — EXPLICIT CWS SESSION ID / SELECTION REQUIRED`.

Never search any file store or connector and infer a target from latest/only active session, Project association, objective similarity, chat title, recency, or apparent uniqueness. `/cws list` is discovery only.

Multiple distinct Session IDs may coexist in one conversation. `DIFFERENT SESSION ID != ATTACHMENT CONFLICT`. For the same Session ID, conflicting, duplicate, unresolved, or concurrently inconsistent binding/attachment state fails closed.

`SESSION ATTACHMENT != CURRENT OPERATIONAL TARGET`. Conversation-local routing is transient; durable state remains in the logical Session Folder and active generation.

## Canonical command interface

The current command grammar is:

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
```

`<session-ref> ::= <session-id> | <session-name>`.

`status`, `update`, `handover`, and `stop` may omit the ref only through one verified Current Operational CWS Target. `rollover`, `resume`, and `remove` require explicit `<session-ref>`.

`full` immediately after `status` is a reserved status-mode token, not a Session Name.

## Help and status are read-only

`/cws` aliases `/cws help`. Both are `NO_WRITE` and must expose at minimum:

- all canonical commands and argument shapes, including `/cws rollover <session-ref>`;
- optional-target versus explicit-ref rules;
- compact versus full status modes;
- fail-closed ambiguity and no implicit target guessing from any file store or connector;
- STOPPED-only remove/archive semantics;
- read-only/NO_WRITE behavior for help/list/status.

`/cws status [<session-ref>]` is compact read-only status.

`/cws status full [<session-ref>]` is bounded full diagnostic status. It remains `NO_WRITE`, minimum-sufficient, and may expose only service-integrity/continuation fields needed for diagnosis. Never expose credentials/secrets, dump transcripts, or copy wholesale Project/domain/source payloads.

For `PROJECT + BOUND`, status may show a compact Smart Operation Project Position from fresh Project pointers. Project Tracker remains authoritative; CWS never determines a Project Gate independently.

## Preserve service-owned boundaries

CWS-owned state is limited to session identity, lifecycle, attachment, Conversation Ref lineage, conversation-binding metadata, Event Log/projections, checkpoints/snapshots, Resume Readiness, Session Folder/Manifest routing state, Storage Generation/Epoch state, current/archive inventory membership, reconstruction/recovery state, and service-operation evidence.

Reference substantive Project, governance, engineering, product/design, document, legal, finance, commercial, repository, runtime, or business truth by bounded pointer. Do not copy or reinterpret it as CWS authority.

## Preserve general continuity semantics and participant attribution

Treat the general continuity core as participant-neutral. Persist only material continuity consequences established by valid authority. Material authoritative instruction types are `DECISION | REQUIREMENT | DIRECTIVE | CONSTRAINT | PROHIBITION | PRESERVATION_BOUNDARY | TARGET | SCENARIO_PARAMETER | GUARDRAIL`. Preserve minimum sufficient wording; preserve exact wording only when paraphrase could materially change normative meaning. Keep instruction lifecycle current/effective, superseded, invalidated, or resolved as applicable. `DIRECTIVE != EXECUTED ACTION`; `REQUIREMENT != IMPLEMENTED STATE`.

Participant Type vocabulary is `DIRECTOR_OR_AUTHORIZED_USER | PROFESSIONAL_DOMAIN | INDEPENDENT_ASSURANCE_FUNCTION | PROJECT_CONTROL | OPERATIONAL_SERVICE | ACCOUNTABLE_FUNCTION | OTHER_AUTHORIZED_PARTICIPANT`. Generic participant routing never replaces exact Professional Handler attribution. Populate Professional Handler fields only for actual `PROFESSIONAL_DOMAIN` participation. `NAMED != PARTICIPATED`; participant/handler fields never prove review, QA, assurance, or approval.

For Independent Assurance, persist only bounded continuity allowed by current assurance authority: engagement identity, stage, Auditor Tracker/report pointer, conclusion-pending or assurance constraint, separately authorized hold/block pointer, verification/retest pointer, and Exact Next Safe / Authorized Action. Never become the Auditor Tracker, Evidence Register, Findings Register, working paper, assurance report, or Independent Auditor. Never convert Auditor into a Professional Skill.

## Admit Project-derived continuity only after bounded integrity verification

For `PROJECT + BOUND`, before a state-changing operation materially relies on or persists Project-derived continuity:

1. resolve the current Project-controlled source required for the claim;
2. resolve the owning Professional/domain actual-state source when materially required;
3. verify only the minimum continuity-integrity dimensions needed: identity, currentness, source class, coherence, traceability, evidence sufficiency, and contradiction state;
4. classify the result `PROJECT_CONTINUITY_PASS` or `PROJECT_CONTINUITY_BLOCKED`;
5. enter affected semantic PREPARE only after PASS.

`UNKNOWN | UNVERIFIED | INSUFFICIENTLY_EVIDENCED | STALE | CONFLICTING | UNAVAILABLE` material evidence blocks the affected Project-derived PREPARE. Do not choose a substantive winner, manufacture missing evidence, perform Project Domain QA, or proxy the owning Professional review.

The integrity check is `NO_WRITE` unless its outcome creates a separate material CWS-owned continuity consequence.

`PROJECT DOMAIN QA PASS != CWS PROJECT CONTINUITY INTEGRITY PASS`, and the reverse is also true.

## Apply the Project CWS Session Registry companion control

For every `PROJECT + BOUND` CWS, resolve the current canonical **Project CWS Session Registry** required by current `LUN-CWS-001`. The Registry is a separate Project-side CWS projection/reconciliation artifact governed by `LUN-CWS-001`; physical placement in Project Control does not make `LUN-PGS-001` its contract owner.

Hard rules:

- exactly one canonical Registry artifact per Project identity when PROJECT+BOUND CWS exists;
- exactly one canonical Registry row per Project ID + CWS Session ID; archived/removed identities remain historical rows and are never recycled;
- Registry container must exist before integrated PROJECT+BOUND continuation is represented `READY`;
- a Session row is created only after a valid Session ID and coherent INITIAL committed identity exist; before Registry registration/readback, integrated readiness is `REGISTRATION_REQUIRED` / `RECONCILIATION_REQUIRED`;
- Project truth remains in current Project controls/Tracker and required owning evidence; CWS truth remains in the owning Session Folder/Manifest/ACTIVE generation or retained archive evidence; Registry is neither source of truth;
- Registry cannot directly mutate CWS, cannot create Project state/Gate/approval/acceptance, cannot select the CWS operational target, cannot perform Professional QA, and cannot choose a substantive winner between conflicting sources;
- every material Registry projection carries correct-source evidence, verified-at and verification state; `CURRENT | STALE | CONFLICTING | UNAVAILABLE | REQUIRES VERIFICATION` remain distinct;
- valid Project/CWS source truth is never rolled back merely because Registry write/reconciliation fails; classify Registry `RECONCILIATION_REQUIRED`;
- verified STOP projects STOPPED/DETACHED without implying removal; verified remove retains the historical Registry row and projects `ARCHIVED` without physical-delete/disposal inference;
- Registry persistence is pointer-first/minimum-sufficient and excludes secrets, transcripts, full Event Logs, full Project WBS/Tracker payloads and wholesale Professional payloads.

Synchronization:

`PROJECT-CONTROLLED CHANGE -> PROJECT COMMIT/READBACK -> CWS PROJECT CONTINUITY INTEGRITY -> CWS COMMIT/READBACK/SERVICE INTEGRITY -> PROJECT-SIDE REGISTRY RECONCILIATION/READBACK`

For a CWS-only lifecycle/attachment/Conversation/storage/disposition change with no Project-controlled delta:

`CWS COMMIT/READBACK/SERVICE INTEGRITY -> PROJECT-SIDE REGISTRY RECONCILIATION/READBACK`

Do not manufacture a Project mutation solely to update the Registry.

## Use the canonical Schema 3.1 storage model

Resolve the current service repository dynamically from current authority.

One logical CWS is:

`1 immutable Session ID + 1 coherent objective + 1 canonical Session Folder + 1 minimal Session Manifest + exactly 1 ACTIVE/writable workbook generation during normal current-inventory operation + 0..N SEALED historical generations`.

Hard rules:

- Session ID and Session Folder identity are stable; Workbook ID and Storage Generation are rotatable storage identities.
- Generation IDs are monotonic (`G001`, `G002`, ...).
- The Manifest is a native Google Sheet named `00 - Session Manifest` with exactly one `00 - Manifest` Key|Value tab. Required fixed keys are Manifest Version 1.0, Session ID, Session Folder ID, Active Generation, Active Workbook ID, Storage Epoch, Rollover State, Rollover Correlation ID, Prepared Successor Generation/Workbook ID, Previous Sealed Generation/Workbook ID, Last Seal Checkpoint ID, and Updated At. It is routing/fencing control only, not a second journal, Project Tracker, objective/lifecycle store, or Professional source of truth.
- `90. Session Records` contains one canonical folder per current logical session.
- service-local `99. Archive` holds removed logical Session Folders.
- ordinary `/cws remove` archives the whole STOPPED Session Folder, including Manifest and retained generations; it never infers physical deletion or disposal authority.
- New sessions use the current canonical template/schema and begin at `G001`.
- Existing coherent schema 1.1/1.2/2.0 and prior coherent Schema 3.0 sessions remain readable and are adopted without rewriting historical identity/content merely to match Schema 3.1.

Read `references/cws-runtime-map.md` before connector-backed storage work and `references/cws-workbook-schema.md` before creating, adopting, rolling over, or writing CWS storage.

## Enforce the physical used-row ceiling before every write

Each canonical workbook tab has a hard operational ceiling of **physical last-used row 1000, including the header**. Allocated grid `rowCount` is not used-row consumption.

Before every state-changing CWS transaction, calculate for each affected canonical tab:

`current physical last-used row + complete pending transaction row plan + calculated minimum safe rollover-closure rows`.

If any projected last-used row would exceed 1000:

1. do **not** start the original semantic PREPARE;
2. execute storage rollover first;
3. verify the successor ACTIVE generation and Service Integrity;
4. re-preflight the original semantic transaction against the successor;
5. only then execute the original transaction.

Do not substitute arbitrary percentage thresholds or fixed unvalidated reserve counts for the actual complete write plan and calculated closure requirement.

## Execute automatic and manual rollover through one engine

Automatic pre-write rollover and `/cws rollover <session-ref>` use the same deterministic storage-transition engine.

Rollover preserves Session ID, Session Name, objective, Context Class, Project binding, lifecycle, attachment, Conversation Ref lineage, authorization boundaries, current effective material authoritative-instruction state required for reconstruction, materially applicable continuity participant/accountable-function state including Professional continuity where applicable, and global monotonic logical identifiers. It changes only storage-generation state such as Generation, Workbook ID, and Storage Epoch.

A normal rollover flow is:

1. resolve exact logical Session Folder, Manifest, active generation, latest valid committed tail/checkpoint/snapshot, and current Storage Epoch;
2. allocate one deterministic rollover correlation and one successor generation; never blindly allocate multiple successors;
3. fence ordinary semantic writes and record rollover-in-progress routing state;
4. calculate predecessor closure feasibility under the physical row cap;
5. create successor as `PREPARED` / non-writable for ordinary operation;
6. seed the successor with the same immutable Session identity plus a complete verified opening reconstruction boundary and global sequence counters;
7. read back and validate successor identity, references, generation, epoch, and reconstruction sufficiency;
8. establish the verified predecessor closing boundary when safe; for an already exhausted legacy predecessor, preserve evidence and use the governed recovery path without forcing writes above the cap;
9. transition predecessor to `SEALED` service state before successor becomes ordinary `ACTIVE/writable`;
10. advance the bounded Manifest routing/fencing fields using fresh-read + exact expected Generation/Epoch + one manifest batch update where supported, then immediate readback;
11. activate successor as the sole writable generation;
12. read back Manifest + predecessor + successor and run Service Integrity QA;
13. resume ordinary writes or execute the original deferred semantic transaction.

A brief controlled `0 ACTIVE writable` cutover state is permitted. `>1 writable ACTIVE generation` is prohibited and fails closed.

Interrupted rollover must recover idempotently from the same correlation/successor evidence. Do not blindly create another generation. A stale writer using a superseded Storage Epoch must be rejected.

`SEALED` means service-enforced historical no-normal-write state with durable lineage. Do not represent it as WORM, cryptographically immutable, or tamper-proof unless a separately verified control establishes that stronger property.

## Adopt existing sessions without rewriting history

For controlled Schema 3.1 storage adoption:

- preserve the existing Session ID;
- preserve the existing workbook file identity as `G001`;
- establish the canonical per-Session folder and minimal Manifest;
- do not rewrite historical journal/schema identity merely to look Schema 3.1-native;
- a safe legacy generation may remain `G001 ACTIVE` only when capacity and Schema 3.1-capable writer/fencing conditions pass;
- if `G001` is at/over cap or cannot safely write required closure rows, create `G002` from the latest valid reconstruction state, validate it, seal `G001`, and make `G002` the sole ACTIVE generation without forcing new meaningful rows into the exhausted predecessor;
- active legacy cutover requires verified Schema 3.1-capable writer/fencing or controlled detachment so a stale legacy writer cannot bypass the current storage contract.

## Classify persistence before any write

Every interaction with possible CWS continuity impact must first classify:

- `NO_WRITE` — no reconstructive continuity change;
- `BOUNDED_DELTA_EVENT` — material continuity change without a full reconstruction boundary;
- `CHECKPOINT_REQUIRED` — current contract requires a complete reconstruction boundary.

Read-only inspection, diagnostics, analysis, PRE/POST/FINAL PASS without reconstructive consequence, repeated unchanged verification, intermediate reasoning, wording-only refinement, and duplicated Project/domain narrative are `NO_WRITE` by default.

Material accepted authority/version/status change, accepted bounded transaction, material authoritative instruction, material blocker/failure/defer/rollback, material participant/accountable-function or assurance continuity change, material Professional impact where applicable, or Exact Next Safe / Authorized Action change may require a bounded committed delta. Initial creation, explicit update, handover, stop, recovery, material approval/authorization, Project gate/checkpoint, storage rollover boundary, or a material authoritative requirement/directive/constraint/prohibition/preservation boundary that establishes or replaces a controlling reconstruction boundary may require a full checkpoint/snapshot.

`TONE, CAPITALIZATION, EMPHASIS OR REPETITION ALONE != PERSISTENCE TRIGGER`.

`VALID AUTHORITY + MATERIAL FUTURE CONTINUITY EFFECT = PERSISTENCE TRIGGER`.

Conversation form or non-Professional origin never forces `NO_WRITE` when a valid authorized input creates a material future continuity consequence.

`ACTIVITY != CWS EVENT`. `RESULT LABEL != CONTINUITY DELTA`. `QA PASS != AUTOMATIC CHECKPOINT`.

## Execute durable mutations fail-safely

For every material state-changing CWS operation that survives row-cap preflight:

1. Capture latest valid committed journal tail and last valid checkpoint.
2. Verify active generation/Manifest pointer and current Storage Epoch.
3. If `PROJECT + BOUND` and the operation materially relies on or persists Project-derived continuity, resolve the required Project/right-source evidence and complete the bounded Project Continuity Integrity admission. A blocked result stops before semantic PREPARE.
4. Generate deterministic operation/correlation identifiers.
5. Append `OPERATION_PREPARED`.
6. Append only semantically required projections.
7. Re-read the committed tail and verify optimistic concurrency plus Storage Epoch fencing.
8. Validate dependencies, uniqueness, row shape, referential integrity, row-cap invariants, and exactly-one-active storage invariant.
9. Append `OPERATION_COMMITTED` tied to the exact PREPARE/correlation context.
10. Create checkpoint/full snapshot only when required by command/current contract.
11. Read back durable state.
12. Run applicable `SERVICE_INTEGRITY_QA` before PASS.

Prepared/uncommitted operations and orphan projections are non-effective. On partial, uncertain, conflicting, or failed persistence, stop/block with the last verified known-good boundary and bounded recovery action. Never blindly replay a side-effecting operation.

Read `references/cws-state-machine.md` for lifecycle, attachment, storage-generation, binding, journal/commit, concurrency, idempotency, and recovery.

## Reconstruct without rediscovery

For a Schema 3.1 or backward-compatible prior session, normal reconstruction uses the ACTIVE generation's latest valid full reconstruction boundary plus all valid committed operations after its Through Event. A successor opening full boundary must be sufficient for normal resume without reading the predecessor.

Historical generations remain available for audit, forensic recovery, lineage, corruption analysis, and exceptional recovery; they are not a routine resume dependency.

Revalidate only `NEW / CHANGED / INVALIDATED / UNCERTAIN / CONFLICTING` material against current authority/actual state. Prior transcript, model memory, or hidden state is never the sole continuity dependency.

## Synchronize Project truth first

For `PROJECT + BOUND` sessions:

`MATERIAL RESULT -> PROJECT/TRACKER UPDATE FIRST WHEN PROJECT-CONTROLLED STATE CHANGES -> PROJECT FRESH READBACK/PASS -> CWS PROJECT CONTINUITY INTEGRITY CHECK -> CWS CONTINUITY UPDATE SECOND -> CWS READBACK -> CWS SERVICE_INTEGRITY_QA -> PROJECT-SIDE REGISTRY RECONCILIATION THIRD -> REGISTRY READBACK`

Storage rollover is not a Project change, rebaseline, new Project, Project checkpoint, or approval by itself. If Project commits but CWS persistence fails, preserve valid Project truth. On recovery, verify the current Project boundary, complete Project Continuity Integrity, and persist only the missing CWS continuity consequence. Never roll Project state back merely to match older CWS continuity. A newer CWS Event is not proof of newer Project progress.

## Command-critical behavior

- `start`: require explicit Session Name; resolve this new session's PROJECT/NON_PROJECT context independently; for PROJECT+BOUND resolve the current canonical Project CWS Session Registry container before integrated readiness; validate current template/schema; allocate Session ID from complete valid current+archive identities using `max(NNN)+1`; recheck before creation and INITIAL COMMIT; create one canonical Session Folder + minimal Manifest + `G001`; persist INITIAL PREPARE/projections/COMMIT + initial checkpoint/full snapshot; read back folder/Manifest/workbook before CWS Service Start PASS. For PROJECT+BOUND, project a REGISTER handoff only after valid INITIAL identity exists and keep integrated continuation REGISTRATION_REQUIRED/RECONCILIATION_REQUIRED until Registry row/readback succeeds.
- `list`: read-only logical-session inventory; disclose PARTIAL/DEGRADED discovery; never auto-select a target.
- `status`: read-only reconstructed state from exact logical session routing; compact by default; `status full` bounded diagnostic; no persistence merely for viewing.
- `update`: require ACTIVE; row-cap preflight first; bounded reconciliation plus required FORCED_UPDATE checkpoint/full snapshot.
- `handover`: require ACTIVE; row-cap preflight first; reconcile material continuity; create HANDOVER checkpoint/full snapshot; preserve ACTIVE lifecycle; detach only after durable PASS; output exact continuation identity.
- `rollover`: explicit ref required; execute the deterministic rollover engine even when capacity is not yet exhausted, provided current integrity and authorization permit it; result creates/validates a `STORAGE_ROLLOVER` reconstruction boundary.
- `resume`: explicit ref required; resolve Session Folder/Manifest/ACTIVE generation deterministically; support STOPPED+DETACHED and ACTIVE+DETACHED transitions plus controlled forward recovery from stale prior ACTIVE+ATTACHED after abrupt conversation loss; prior handover not required; never fabricate a historical DETACH; reconstruct once; establish new Conversation Ref/current target only after same-Session attachment/concurrency checks and applicable Project Continuity Integrity.
- `stop`: row-cap preflight first; stop only CWS; create STOP checkpoint/full snapshot; transition to STOPPED+DETACHED; repeated coherent STOP is idempotent PASS.
- `remove`: explicit ref required and target must be STOPPED; archive the entire logical Session Folder out of current inventory; preserve Session ID/Manifest/generation history; ordinary remove never physically deletes it.

## Integrated resume and handover

One resume produces one integrated continuation package. CWS reconstruction and reconstruction by all materially required continuity participants/accountable functions use one shared Resume Context Package in the same continuation interaction to the extent those participants/functions are available and authorized.

The package carries minimum-sufficient session, Project/domain checkpoint, still-valid material authoritative instructions and lifecycle, accepted decisions, authorization, known-good completed scope, open material work, mutation/storage state, blockers, bounded authoritative pointers, actual/current Continuity Participant and Participant Type state, accountable-function state, actual Professional Handler state where applicable, next required participant/function, next Professional participants where applicable, bounded revalidation scope, and Exact Next Safe / Authorized Action.

Each materially applicable Professional Skill reconstructs only its own professional state and returns its own-domain continuation result. Non-Professional participants/functions remain their own participant class and must never be simulated as Professional Skills. If a materially required participant/function is unavailable or unresolved, CWS Service Resume may PASS but Integrated Work Continuation remains `DEPENDENT / NOT READY`. CWS does not proxy Professional work/QA, Project authority, human approval, or Independent Auditor assurance.

For `PROJECT + BOUND`, CWS structural reconstruction PASS does not by itself mean integrated work continuation is READY. Before READY, materially required current Project-derived continuity must pass bounded Project Continuity Integrity. Keep **CWS Service Resume State** distinct from **Integrated Work Continuation State**.

For abrupt-loss recovery from a durable prior `ACTIVE + ATTACHED` state, preserve historical attachment evidence. If no genuine current same-Session concurrent attachment/binding conflict exists, establish the new Conversation Ref as forward recovery without fabricating a prior DETACH. Any unresolved genuine same-Session conflict fails closed.

For full-project handover use Project-first/CWS-second synchronization. Read-only full-project handover makes no Project/CWS write, no checkpoint claim, and no detach.

## Protect data

Persist minimum sufficient continuity data. Prefer bounded summaries and stable pointers over full documents, source trees, logs, transcripts, or sensitive payloads. Never persist credentials, tokens, API keys, private keys, recovery codes, session secrets, or unnecessary sensitive payloads.

## Service Integrity QA

Before state-changing PASS, verify applicable controls for:

- current service-contract and template/schema alignment;
- direct-intent and canonical command correctness, including rollover explicit-ref behavior;
- deterministic Session Folder/Manifest/ACTIVE-generation target resolution;
- multi-session coexistence and same-session conflict handling;
- lifecycle/attachment/storage-generation transition integrity;
- hard physical used-row cap and preflight correctness;
- exactly-one-writable-active invariant during normal operation;
- Storage Epoch fencing and stale-writer rejection;
- rollover correlation/idempotency and interrupted-cutover recovery;
- journal PREPARE/COMMIT linkage and immediate predecessor chain;
- projection/checkpoint/snapshot/Through Event/Previous Checkpoint referential integrity;
- global monotonic logical identifiers across generations;
- successor opening reconstruction sufficiency without routine predecessor dependency;
- persistence/readback/durability;
- reconstruction, recovery, re-execution guards, and schema 1.1/1.2/2.0 backward compatibility;
- legacy over-cap adoption without forced invalid writes;
- Project-first synchronization, right-source resolution, Project Continuity Integrity admission, mandatory PROJECT+BOUND Registry applicability/identity/currentness/uniqueness, Registry-third reconciliation/failure semantics, and checkpoint economy;
- Project-ahead-of-CWS recovery without Project rollback;
- integrated resume/abrupt-loss recovery behavior and no Professional proxy;
- data minimization, archive/disposition, SEALED semantics, and no substantive source-of-truth leakage;
- no Professional Domain, Project, governance, reconciliation, business-approval, or master-orchestrator leakage.

Read `references/cws-validation-matrix.md` for candidate/release QA or uncertain behavior. LUN-CWS-001 method text: `references/cws-contract-records.md`, `references/cws-contract-continuation.md`, `references/cws-contract-acceptance.md`.

## CWS-first dependency when a transition plan requires it

When a controlling transition plan explicitly requires CWS stability before dependent Professional Skill runtime mutation, complete the CWS implementation transaction first:

`source validation -> package validation -> authorized install -> actual runtime functional validation -> source/package/runtime reconciliation -> Service Integrity POST-QA -> stability acceptance`

This is only an operational dependency. It never creates Professional Skill #9, governance authority, Project authority, Domain QA, or master orchestration.

## Visible results

Use result classes permitted by current `LUN-CWS-001`, including `PASS`, `STOP`, `BLOCKED`, and `REJECTED` where applicable.

For state-changing operations report proportionally: offset-aware timestamp, operation/result, Session ID/Name, lifecycle/attachment/context, Storage Generation/Epoch when material, Conversation Ref/current target, committed event/checkpoint if created, persistence/readback, material blocker/state, Project synchronization when applicable, and Exact Next Safe / Authorized Action.

For copy/paste continuation output, keep explanation outside the executable block. Never place multiple executable actions in a supposedly single-operation paste-ready block.


## Continuation, reconstruction and readiness controls

Apply these controls without changing the Operational Service class, Project ownership, Professional ownership, physical Schema 3.1 contract, or current accepted runtime state.

### Current-work authority and reconstruction gate

Before material continuation, START, UPDATE, HANDOVER, RESUME, recovery, PROJECT+BOUND continuity, or New Chat reconstruction:

1. reuse a still-valid destination Master Context binding; rebind only when missing, invalidated, materially revised, stale, uncertain, or conflicting;
2. reconcile material pre-existing work before START when current authority requires it; never overwrite current work truth with stale CWS state;
3. resolve all-and-only materially applicable current downstream authority/evidence; stale continuity never overrides current authority;
4. reconstruct the minimum-sufficient current work state from durable CWS state plus current external authority/evidence;
5. preserve exact material instruction meaning, attribution, authorization boundary, known-good work, open work, blocker, evidence pointer, current/next participant state, and Exact Next Safe / Authorized Action;
6. reject `READY` or `FULL` when a fresh authorized operator/AI would need unstored transcript, hidden model state, assumed memory, guessed rationale/authority/evidence, implicit file-store or connector recency, or material rediscovery.

Keep `CWS Service Resume State` distinct from `Integrated Work Continuation State`. Structural/service PASS may coexist with `DEPENDENT / NOT READY` integrated continuation when any materially required participant, Professional Domain, authority, Project continuity input, evidence, actual-state source, or authorization remains unresolved.

### Deterministic detailed-record contract

Every material durable record must contain or deterministically point to enough current information for controlled-assumption reconstruction (LUN-AI-001 §3.1). Where materially applicable preserve: current instruction/decision; objective; accepted/known-good state; open work; blocker; affected scope; lifecycle; authority/evidence pointer; actual Professional attribution; participant/accountable-function state; authorization boundary; preservation/no-loss constraint; and Exact Next Safe / Authorized Action. A syntactically valid but materially under-detailed record is insufficient. Historical concise records remain historical; repair forward only when current reconstruction requires it.

### Mandatory five-principle application evidence

For every material continuity decision, persistence decision, checkpoint/snapshot decision, HANDOVER, RESUME, recovery, PROJECT+BOUND continuity update, and New Chat reconstruction, apply in mandatory order:

`IMPORTANT + ESSENTIAL + SUSTAINABILITY -> EFFECTIVE -> EFFICIENT`.

The owning output/evidence must expose the materially applicable basis, result/disposition, trade-off or unresolved condition, and preservation/no-loss consequence for each principle. A principle label or generic `applied`/`PASS` assertion without material evidence is insufficient. `EFFICIENT` never overrides the first four principles.

Persistence of this evidence follows the existing persistence classification:

- legitimate `NO_WRITE` remains zero CWS durable write unless an independent valid material continuity trigger exists; expose the five-principle evidence on the current owning output/artifact instead;
- `BOUNDED_DELTA_EVENT` or `CHECKPOINT_REQUIRED` records must include or deterministically point to the required five-principle evidence;
- missing mandatory five-principle evidence prevents affected Service Integrity, assurance, READY, or PASS from being represented satisfied.

CWS may carry exact attributed Professional five-principle results/pointers but never originate, merge, or proxy Professional judgment or QA.

### New Chat core continuity

Treat New Chat continuity as core behavior, not an optional-module dependency. A new conversation does not implicitly inherit transient CWS attachment, Current Operational Target, hidden model state, or unstored transcript context. Deterministic destination identity requires a valid continuation package carrying exact Session ID or an explicit valid session reference according to current target-resolution rules.

A planned HANDOVER or abrupt-loss RESUME must reconstruct one integrated minimum-sufficient continuation package. Materially applicable Professional Skills independently reconstruct only their own Professional state. CWS Service Resume PASS does not imply Integrated Work Continuation READY.

### Managed-Skill lifecycle separation

Preserve these distinct states for this and later implementation/release work:

`APPROVED CANDIDATE BASELINE != IMPLEMENTED SOURCE != VALIDATED SOURCE != PACKAGE != INSTALLED != ACTIVE != RUNTIME VERIFIED != RECONCILED != ACCEPTED`.

Do not create package/install/runtime/ACTIVE claims from this source build. Current accepted runtime remains protected known-good until a separately authorized replacement is actually installed, runtime-tested, reconciled, receives Service Integrity POST/FINAL, and is accepted.
