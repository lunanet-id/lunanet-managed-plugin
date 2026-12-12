# CWS Runtime, Authority and Repository Map

## 1. Dynamic authority routing

Resolve current Master Context, current `LUN-CWS-001`, current `LUN-SKG-001`/`LUN-SKG-COL-001` when managed-Skill lifecycle is material, current Project authority for Project-controlled truth, current canonical CWS template/schema, and current service repository pointers. When a Project-derived continuity claim materially depends on owning Professional/domain actual-state truth, resolve that owning source as well; Project Tracker is not universal actual-state evidence. Historical CWS records never override current authoritative truth.

## 2. Storage ownership

CWS owns session identity; lifecycle/attachment; Conversation Ref lineage; Event Log/projections; checkpoints/snapshots; Resume Readiness; canonical Session Folder/Manifest routing; Storage Generation/Epoch; current/archive inventory membership; reconstruction/recovery state; and service-operation evidence only.

Substantive Project/domain/repository/runtime/finance/legal/commercial/customer truth remains external.

## 3. Repository model

`90. Session Records` contains one canonical folder per current logical Session ID.

Each Session Folder contains:

- one minimal Session Manifest;
- exactly one ordinary ACTIVE/writable workbook generation during normal operation;
- zero or more SEALED historical generations.

Removed logical sessions are moved as whole Session Folders to service-local `99. Archive` where supported.

The Manifest is routing/fencing state, not a central global registry and not a second journal.

## 4. Generation identity and state

Logical Session identity is independent from workbook storage identity.

- Session ID: immutable.
- Session Folder: stable.
- Generation: monotonic `G001...Gn`.
- Workbook ID: generation-specific.
- Storage Epoch: monotonic fencing value for active-writer eligibility.
- Generation operating states: `PREPARED | ACTIVE | SEALED`.

Normal invariant: exactly one writable ACTIVE generation per current logical Session ID. A brief zero-active state is allowed during controlled cutover. More than one writable ACTIVE generation is an integrity failure.

## 5. Minimal Session Manifest

The implementation representation is one native Google Sheet named `00 - Session Manifest` inside the Session Folder, with exactly one tab `00 - Manifest` and a fixed two-column `Key | Value` control surface. It is not a CWS journal workbook and does not use the 11-tab schema.

Required keys:

- `Manifest Version` = `1.0`;
- `Session ID`;
- `Session Folder ID`;
- `Active Generation`;
- `Active Workbook ID`;
- `Storage Epoch`;
- `Rollover State` = `IDLE | PREPARING | CUTOVER | RECOVERY_REQUIRED`;
- `Rollover Correlation ID`;
- `Prepared Successor Generation`;
- `Prepared Successor Workbook ID`;
- `Previous Sealed Generation`;
- `Previous Sealed Workbook ID`;
- `Last Seal Checkpoint ID`;
- `Updated At`.

Empty/non-applicable values use `N/A`. The manifest does not duplicate objective, Project state, Professional state, Event Log, lifecycle journal, or full checkpoint state.

Manifest mutation uses fresh-read + exact expected active generation/Epoch + bounded update + immediate readback. For a rollover cutover, one manifest batch update should change the bounded routing/fencing fields together where technically supported, but cross-workbook state is still not falsely treated as atomic. Manifest updates must be cross-checked against generation-local identity/state. Mismatch => fail closed/recovery; do not guess.

## 6. New-session allocation

For target service date:

1. enumerate complete valid current logical-session identities;
2. enumerate complete valid archive identities;
3. validate historical identity as persisted Session ID + coherent INITIAL committed history;
4. allocate `max(NNN)+1`; never recycle gaps;
5. incomplete discovery/collision => STOP;
6. recheck before folder/workbook creation and again before INITIAL COMMIT/PASS;
7. create Session Folder + Manifest + `G001` using current canonical template/schema;
8. read back identity and initial reconstruction boundary before PASS.

## 7. Physical used-row preflight

Every state-changing transaction must first resolve physical last-used row on every affected canonical tab. Allocated grid row count is not used consumption.

For each affected tab calculate:

`current last-used row + complete pending transaction rows + calculated safe rollover-closure rows`.

Hard ceiling is physical row 1000 including header. If any projection exceeds 1000, automatic rollover occurs before the original semantic PREPARE. After rollover, recompute preflight in successor before executing the deferred operation.

## 8. Rollover transaction

Cross-workbook rollover is application-level fail-closed state transition, not database atomicity.

Core phases:

`RESOLVE -> FENCE -> MARK IN-PROGRESS -> PREPARE SUCCESSOR -> SEED OPENING BOUNDARY -> READBACK/VALIDATE -> CLOSE/SEAL PREDECESSOR -> ADVANCE MANIFEST/EPOCH -> ACTIVATE SUCCESSOR -> READBACK/QA -> RESUME`.

The engine must preserve logical Session continuity and global IDs. Manual `/cws rollover` and automatic capacity rollover use the same engine.

If an interruption occurs, inspect Manifest + generation-local correlation/predecessor/successor evidence and continue/recover the recognized same successor. Never blindly create another generation.

Stale writes carrying an old Storage Epoch are rejected.

## 9. Legacy adoption and over-cap recovery

Existing schema 1.1/1.2/2.0/3.0 workbook becomes `G001` with same file ID under controlled adoption. Historical content is not rewritten.

If capacity and Schema 3.1-capable writer/fencing controls pass, G001 may remain ACTIVE. If already at/over cap or unable to append closure safely, create `G002` from latest valid reconstructable state, verify the opening boundary, seal G001, and activate G002 without forcing new rows into exhausted predecessor history.

## 10. Connector-backed mutation discipline

Before connector writes, read exact tail/target/Manifest/generation state and use bounded deterministic writes. Avoid broad rewrites.

Treat multi-tab and multi-workbook persistence as application-level transactions. After writes, read back exact affected rows/cells/files and verify lineage, pointer, Epoch, references, and invariants before PASS.

## 11. Project-first synchronization

For PROJECT+BOUND material result:

`Project/Tracker update when required -> Project fresh readback/PASS -> CWS Project Continuity Integrity -> CWS continuity update -> CWS readback/Service Integrity`.

For the integrity step, classify the continuity claim, use the proper current source class, verify minimum identity/currentness/coherence/traceability/evidence sufficiency, and block affected semantic PREPARE on unknown, unverified, stale, conflicting, unavailable, or materially insufficient evidence. CWS does not decide substantive Professional correctness.

If Project commits but CWS is behind, preserve Project truth and persist only the missing CWS continuity consequence after fresh Project/right-source verification. A newer CWS Event is not proof of newer Project progress.

Rollover alone does not alter Project identity/baseline/gate/progress.

## 12. Project continuity right-source boundary

Project-controlled state comes from current Project authority/Tracker. Owning Professional/domain actual state comes from the owning current source when materially required. CWS may persist only bounded pointers, integrity disposition, blocker/continuity consequence, and reconstruction references through existing Event/Reference/Issue/Checkpoint/Snapshot relationships. It does not create a second Project Tracker or Professional QA record.

`PROJECT DOMAIN QA PASS != CWS PROJECT CONTINUITY INTEGRITY PASS`.

## 13. Professional collaboration boundary

Professional Skills own substantive judgment and Domain QA. CWS records only bounded continuity consequences and actual handler traceability. Integrated resume invokes all and only materially applicable Professional Skills from one shared package; CWS never proxies them.

## 14. Managed-Skill source/package/runtime boundary

Keep distinct: governance contract state; active source; candidate source; package validation; install state; actual runtime; source/package/runtime reconciliation; Service Integrity QA; ACTIVE promotion/current profile.

`PACKAGE PASS != INSTALL PASS != RUNTIME PASS != RECONCILIATION PASS != ACCEPTED`.

Preserve rollback evidence until replacement is accepted.

## Project CWS Session Registry runtime routing

The canonical reusable `01. Project CWS Session Registry Template` resides in the current LUN-CWS controlled repository. For PROJECT+BOUND, resolve exactly one per-Project Registry in the current controlled Project Control location. It is a companion projection store, not CWS inventory, Manifest, journal, Project Tracker or target resolver. Runtime reads owning Project/CWS sources first and treats Registry currentness as a separate reconciliation state. Project-side Registry writes occur only after owning-source readback; a failed Registry write yields `RECONCILIATION_REQUIRED` and does not roll back valid source truth.



## 15. Current-authority and destination reconstruction routing

For material continuation resolve, in order, only what is needed for the current claim/action:
1. still-valid destination Master Context binding or required rebind;
2. current CWS governance and managed-Skill lifecycle authority;
3. current Project authority for Project-controlled claims;
4. owning Professional/domain actual-state source when materially required;
5. current managed-Skill source/package/install/runtime evidence only for the lifecycle state being claimed.

Do not use memory, transcript, CWS history, Project Tracker, Registry, source text, package metadata, installed state, or runtime evidence outside the state each source can actually prove.

### Destination/New Chat reconstruction
The destination conversation starts with no implicit transient CWS binding. Resolve identity from the valid continuation package or explicit valid session reference, then reconstruct current work from durable CWS state plus current external authority/evidence. Keep CWS service resume and integrated continuation readiness separate.

### Professional participation evidence
Generic participant fields and named Professional handlers do not prove current-stage Professional participation. Preserve exact provider/runtime Professional evidence and attributable current-stage own-domain output where required by current governance. CWS may persist pointers/results only; it does not infer Professional judgment.

### Managed-Skill lifecycle evidence
Keep exact and separate:
`approved candidate baseline -> implemented source -> source validation -> package -> install -> runtime verification -> source/package/installed/runtime reconciliation -> Service Integrity POST/FINAL -> acceptance/current-profile promotion`.
No earlier state proves a later state.
