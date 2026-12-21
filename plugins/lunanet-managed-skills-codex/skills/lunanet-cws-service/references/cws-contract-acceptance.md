# LUN-CWS-001 method text: minimum acceptance scenarios

This file holds method text of LUN-CWS-001, moved verbatim by Director decision. LUN-CWS-001 points to it; it keeps the same normative force, section numbers and approval rule as that authority.

## **17.3 Minimum v3.x Acceptance Scenarios**

Read-only Engineering inspection or read-only QA with no mutation consequence creates zero CWS persistence.

Mutation-blocking validation creates one bounded continuity result; mutation success/failure/partial/rollback/recovery is recorded without logging the full command sequence.

Material Director/user approval or authorization creates a full decision checkpoint/snapshot after authoritative approval exists.

A material Project checkpoint is followed by CWS checkpoint in the same synchronization interaction.

Project checkpoint success \+ CWS persistence failure preserves Project validity and produces CWS degraded/recovery state.

Abrupt loss between Project and CWS checkpoint is recovered by detecting PROJECT AHEAD OF CWS and persisting only missing continuity consequence.

/cws resume triggers all and only materially applicable Professional Skills in the same conversation using one shared Resume Context Package.

Successful integrated resume requires no second routine Professional handover/resume for the same continuation.

Professional Handler(s) are recorded only for actual participants and never used as substitute proof of QA/approval.

Missing/duplicate/malformed journal records, broken Previous Event, invalid PREPARE/COMMIT, duplicate Decision/WTR, or missing Checkpoint/Snapshot linkage are detected and prevent false FULL/VERIFIED/READY.

Immutable initial Session baseline mutation is detected.

Historical corruption remains preserved and forward recovery establishes a new verified boundary without fabricated history.

Project/domain truth is pointer-first and not copied wholesale into CWS.

Resume works without prior handover and does not reopen unaffected known-good state.

v3.0 additional acceptance scenarios:  
\- Two distinct coherent Session IDs may coexist in one conversation without false attachment conflict.  
\- The same Session ID with conflicting/duplicate/unresolved attachment or binding state fails closed.  
\- When multiple sessions are conversation-bound, one verified Current Operational CWS Target enables routine operation; ambiguous target requires explicit Session ID/selection.  
\- Missing/expired/uncertain local binding requests explicit Session ID and never guesses from any file store or connector, Project similarity, recency or chat title.  
\- A new NON\_PROJECT session in a Project-associated conversation does not inherit another session's Project binding.  
\- Clear direct natural-language/compound CWS action maps to the same canonical operation only with safe deterministic target resolution; questions/examples/quotes remain non-executable.  
\- Routine PRE/POST/FINAL PASS or wording-only activity with no continuity consequence creates zero CWS persistence.  
\- An accepted intermediate material transaction may persist a bounded delta without a full checkpoint when no reconstruction boundary is required.  
\- Durable full-project handover uses Project-first readback, CWS-second continuity, one full handover checkpoint and one continuation package; read-only full-project handover causes zero mutation and zero detach.  
\- Destination use of a valid full package reconstructs once from exact identity, current authority/Project/CWS truth and changed/invalidated/uncertain material without requiring a redundant routine resume/handover workflow.  
\- CWS-first runtime stability dependency blocks dependent Professional Skill runtime mutation only when required by the governing transition plan and never grants CWS professional/governance/Project authority.

# 

\- /cws help and /cws aliases expose the minimum command contract: canonical commands/argument shapes, optional-target versus explicit-ref rules, compact/full status distinction, read-only/NO\_WRITE behavior, fail-closed ambiguity, no implicit target guessing from any file store or connector, and STOPPED-only remove/archive semantics.  
\- /cws status full \[\<session-ref\>\] selects bounded full diagnostic mode; \`full\` is a reserved status-mode token in that syntactic position, optional target resolution follows Section 5.4, and the operation remains read-only/NO\_WRITE.  
\- Full diagnostic status exposes only minimum-sufficient service-integrity/continuation state and never credentials/secrets, raw transcript dumps, or wholesale Project/domain/source payloads.  
\- Allocated grid rowCount of 1000 with low physical used rows does not trigger rollover.

\- If the complete pending transaction plus calculated safe rollover-closure rows would project any canonical tab beyond physical used row 1000, rollover occurs before the original semantic PREPARE and no meaningful row above 1000 is committed.

\- G001 → G002 preserves the same logical Session ID and continuation state; G001 becomes SEALED, G002 becomes the sole ACTIVE / writable generation, and global logical identifiers continue without reset.

\- The verified opening full reconstruction boundary in G002 is sufficient for normal resume without reading G001; historical predecessors remain available for audit, forensic recovery and lineage.

\- Interrupted rollover after successor preparation recovers the same successor/correlation idempotently; it does not blindly create G003 or another duplicate generation.

\- A stale writer using a superseded Storage Epoch is rejected. More than one writable ACTIVE generation fails closed. Zero writable ACTIVE generations with recognizable in-progress rollover evidence enters deterministic recovery rather than guessing.

\- A legacy schema 1.1/1.2/2.0 session already at or beyond the operational row cap may establish the successor from the latest valid reconstruction state without rewriting history or forcing closure rows into an exhausted predecessor.

\- Abrupt-loss resume with prior chats unavailable reconstructs the same logical Session ID from the ACTIVE generation and current authority, without transcript dependency.

# 

### Project Continuity Integrity acceptance additions:

\- Valid Project continuity: current Project state/evidence is coherent; integrity check passes; CWS persists only the required continuity consequence.  
\- Missing Project evidence: a material Project-control claim lacks required evidence; affected Project-derived CWS persistence does not proceed as trusted current continuity.  
\- Conflicting Project controls: CWS detects the conflict and returns it to Project authority; CWS does not choose the substantive winner.  
\- Stale or superseded evidence cannot silently satisfy a current Project-continuity claim.  
\- PROJECT AHEAD OF CWS preserves Project authority; CWS verifies and catches up only the missing continuity consequence.  
\- A newer CWS service/storage event MUST NOT be interpreted as newer Project progress.  
\- Professional Handler or Skill name without attributable participation MUST NOT satisfy required Professional Review/QA.  
\- Read-only status may detect and display a Project-continuity integrity condition with NO\_WRITE.  
\- Abrupt PROJECT \+ BOUND resume reconciles current Project continuity before Integrated Work Continuation is READY.  
\- Project commit followed by CWS persistence failure preserves Project truth and recovers only the missing CWS consequence after integrity verification.  
\- Storage-only rollover does not trigger a full Project audit or unnecessary Project rediscovery.  
\- A Project Tracker reference MUST NOT substitute for an owning domain actual-state source where that source is materially required.  
\- Unsupported assumption MUST NOT fill missing material continuity evidence.  
\- An integrity failure with a material CWS-owned continuity consequence may persist a bounded CWS integrity blocker without deciding substantive Project truth.  
\- An integrity failure without a material continuity consequence remains NO\_WRITE.

# 

### Project CWS Session Registry acceptance additions:

\- PROJECT \+ BOUND first use requires exactly one canonical Project CWS Session Registry companion-control artifact for the Project; NON\_PROJECT does not.  
\- Registry governance/semantics resolve from current LUN-CWS-001; physical placement in Project Control does not make LUN-PGS the Registry contract owner.  
\- Registry container exists before integrated PROJECT \+ BOUND continuation is represented READY; a Session row is created only after a valid CWS Session ID and coherent INITIAL committed identity exist.  
\- Exactly one canonical Registry row exists per Project ID \+ CWS Session ID; archived/removed Session identities retain historical Registry projection and are not duplicated or recycled.  
\- Project-controlled change follows PROJECT COMMIT/READBACK \-\> CWS PROJECT CONTINUITY INTEGRITY \-\> CWS COMMIT/READBACK \-\> REGISTRY PROJECT-SIDE RECONCILIATION/READBACK.  
\- CWS-only lifecycle/attachment/storage/disposition change does not manufacture a Project update; CWS commit/readback is followed by Registry reconciliation only.  
\- Registry lag/failure never rolls back valid Project or CWS source truth; the Registry becomes RECONCILIATION\_REQUIRED until reconciled.  
\- STALE, CONFLICTING, UNAVAILABLE, INSUFFICIENT or unverified Registry/source evidence does not normalize to CURRENT/PASS and cannot substitute for the owning source.  
\- Registry cannot select the CWS operational target, create Project Gate/approval truth, create CWS lifecycle truth, perform Professional QA, or choose a substantive winner between conflicting sources.  
\- STOP projects verified STOPPED/DETACHED state without implying remove. Verified /cws remove preserves the historical Registry row and projects ARCHIVED without physical-delete/disposal inference.  
\- Registry persistence remains pointer-first and minimum-sufficient; credentials, secrets, transcript dumps, full Event Logs, full WBS/Tracker payloads and wholesale Professional/domain payloads are prohibited.

# 

### General Continuity acceptance additions (GEN-01..GEN-15):

GEN-01 Director Requirement Persistence — a valid material Director requirement with future continuity effect is persisted even when introduced in ordinary conversation.  
GEN-02 Director Prohibition Persistence — a valid material prohibition that changes permitted continuation is preserved as an effective control boundary.  
GEN-03 Preservation Boundary — a valid material preservation boundary survives resume/rollover and prevents unauthorized loss or rewrite.  
GEN-04 Tone Is Not Trigger — capitalization, harshness, emphasis or repetition alone creates no persistence.  
GEN-05 General Conversation Material Delta — non-Professional conversational form does not suppress persistence when valid authority plus material future continuity effect exists.  
GEN-06 Superseded Instruction — superseded/invalidated/resolved instruction lineage is preserved and stale instruction does not remain effective.  
GEN-07 Independent Assurance Participant — bounded Independent Assurance continuity may be routed without converting Auditor into a Professional Skill.  
GEN-08 No Auditor Proxy — CWS never performs or fabricates Independent Auditor assurance, findings, evidence register, working paper or report.  
GEN-09 Non-Professional-Only Resume — integrated continuation may reconstruct a materially non-Professional participant-only state without fabricating Professional participation.  
GEN-10 Missing Required Accountable Function — a materially required unavailable/unresolved accountable function prevents false Integrated Work Continuation READY.  
GEN-11 Mixed Participant Resume — Director/authorized user, Professional, Project, Operational Service, Independent Assurance and other accountable participants remain correctly typed and independently attributable.  
GEN-12 Professional Attribution Regression — existing exact Professional Handler semantics and NO-PROXY controls remain intact.  
GEN-13 Project Regression — Project-first synchronization, Project Continuity Integrity and Project CWS Registry controls remain intact.  
GEN-14 Legacy Schema Compatibility — coherent Schema 3.0 and earlier supported sessions remain readable without historical rewrite; Schema 3.1 is additive.  
GEN-15 No Duplicate Persistence — one material continuity consequence creates only semantically required projections and never a duplicate substantive source of truth.

## 18.12 Acceptance Additions

In addition to all still-valid current acceptance scenarios, affected implementation/runtime acceptance MUST verify at minimum: START with and without material pre-start work; valid-binding reuse and mandatory rebinding on invalidation; all-and-only downstream authority resolution; NON\_PROJECT no-Project invention; PROJECT identity reconciliation/no re-bootstrap; Project-owned reconstruction before Integrated READY; UPDATE/HANDOVER resume sufficiency; detach only after sufficient durable boundary; service PASS distinct from Integrated READY; exact material instruction preservation; no Professional synthesis/proxy; executor authority remains outside CWS; bounded revalidation of stale/changed authority; supported schema/session compatibility; controlled forward reconciliation of recoverable incomplete boundaries; false-FULL/false-READY prevention; unresolved required external inputs remaining unresolved while blocking only dependent results; a materially complex continuity boundary reconstructed by a fresh authorized operator/AI without unstored transcript, hidden memory, guessed rationale/authority/authorization/dependency/evidence/next action or material rediscovery; a deliberately under-detailed record rejected as insufficient even when syntactically valid; a compact record accepted only when controlled-assumption reconstruction (LUN-AI-001 §3.1) remains complete; historical concise records preserved without rewrite and repaired forward when material reconstruction requires it; every material CWS continuity decision, persistence decision, checkpoint/snapshot decision, HANDOVER, RESUME, recovery, PROJECT+BOUND continuity update and New Chat reconstruction producing independently traceable IMPORTANT, ESSENTIAL, SUSTAINABILITY, EFFECTIVE and EFFICIENT basis/result/disposition in mandatory precedence rather than labels only; persistence-classification separation proving that a legitimate NO\_WRITE result creates no CWS durable event solely to evidence the five-principle decision while the current owning output/artifact still exposes sufficient attributable five-principle evidence; BOUNDED\_DELTA\_EVENT and CHECKPOINT\_REQUIRED durable records including or deterministically pointing to the required five-principle evidence; missing mandatory five-principle evidence preventing affected assurance / Service Integrity / READY / PASS from being represented satisfied without manufacturing a persistence event; EFFICIENT reduction rejected when it removes detail required by the first four principles or controlled-assumption reconstruction; and Professional five-principle judgments remaining independently attributable without CWS synthesis/proxy.  
The following CWS Optimization Baseline §36 New Chat regression scenarios 27–35 are mandatory core acceptance requirements and MUST NOT depend on use of an optional New-Chat Continuity module:  
27\. Planned New Chat HANDOVER reconstructs one integrated continuation package from the durable HANDOVER boundary and exact Session ID without requiring prior-chat transcript or hidden model memory.  
28\. Abrupt-loss New Chat RESUME succeeds from the latest valid full snapshot plus subsequent valid committed operations even when no planned HANDOVER occurred.  
29\. A New Chat MUST NOT inherit another conversation's transient CWS binding implicitly; destination reconstruction requires deterministic Session identity from a valid continuation package or explicit valid Session reference.  
30\. Every material New Chat continuity/reconstruction path applies IMPORTANT \+ ESSENTIAL \+ SUSTAINABILITY → EFFECTIVE → EFFICIENT before representing continuation READY.  
31\. New Chat reconstruction preserves all materially required current instructions, decisions, known-good work, open work, blockers, evidence pointers, participant/accountable-function state, Professional attribution, authorization boundary and Exact Next Safe / Authorized Action.  
32\. Materially applicable Professional Skills independently reconstruct their own Professional state during New Chat continuation; CWS does not proxy Professional reconstruction, Review, QA or judgment.  
33\. CWS Service Resume PASS remains distinct from Integrated Work Continuation READY; unresolved required participant, authority, evidence, Project continuity, Professional or actual-state dependency returns DEPENDENT / NOT READY with the exact unresolved dependency.  
34\. New Chat continuity does not depend materially on unstored transcript, hidden model state, assumed memory, implicit target guessing from any file store or connector or broad rediscovery of continuity that should have been durably preserved.  
35\. EFFICIENT New Chat continuity uses minimum-sufficient durable state, pointer-first evidence, known-good reuse, affected-scope revalidation and bounded persistence; efficiency MUST NOT remove IMPORTANT, ESSENTIAL or SUSTAINABILITY content required for EFFECTIVE continuation.  
Existing accepted validation remains required and MUST NOT be displaced by these additions.
