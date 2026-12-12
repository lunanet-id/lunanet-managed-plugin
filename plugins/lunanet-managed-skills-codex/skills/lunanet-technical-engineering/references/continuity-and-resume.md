# Continuity and Resume

Use this reference for new-chat continuation, interrupted sessions, Current Handover, work identity, preservation, and concurrent-session concerns.

## Resume sequence
1. Resolve project/work identity and current authority.
2. Resolve current Tracker/Current Handover/equivalent control and Exact Next Safe / Authorized Action.
3. Resolve Last Accepted PASS/checkpoint and still-valid decisions/evidence.
4. Check only material actual state that may have changed or become uncertain.
5. Classify state as `VERIFIED`, `INHERITED - STILL VALID`, `REQUIRES VERIFICATION`, `UNKNOWN`, or `CONFLICTING`.
6. Continue only when state is coherent; otherwise reconcile or stop before mutation.

## Normal user experience
The user should normally be able to say `Lanjutkan development <project>` without creating or copying a manual handover prompt. The workflow owns continuity resolution.

## Current Handover
Use the existing rolling Current Handover, Tracker/GitHub control, Project Master Context section, or designated equivalent. Do not create one handover artifact per chat.

Material fields may include project/work item, objective/scope/acceptance, Last Accepted Checkpoint, current working/validation state, decisions/guardrails, do-not-break/out-of-scope, blocker/unknown, Exact Next Safe / Authorized Action, evidence pointers, and bounded execution metadata.

Persist only when the current workflow/source grants write authority. Otherwise retain a bounded continuity delta for the next authorized checkpoint.

## Pre-mutation continuity seed
When material mutation is about to begin and interruption risk matters, ensure an authorized durable control contains or can recover: work item/objective, current scope/acceptance, Last Accepted Checkpoint, preservation boundary, material unknown, and Exact Next Safe / Authorized Action.

## Working vs accepted state
Do not equate `IN PROGRESS`, `PARTIALLY IMPLEMENTED`, `VALIDATION PENDING`, or `INTERRUPTED / UNKNOWN` with accepted PASS/checkpoint state.

## Interrupted recovery
If conversation/session disappears before checkpoint:
- preserve current WIP;
- recover latest durable state;
- inspect bounded actual source/runtime evidence;
- reconstruct only evidenced progress;
- isolate unrecoverable intent instead of asking for full history;
- never assume rollback/completion or discard dirty work.

If interruption occurred during an executable action that could have changed source, runtime, data, database, configuration, infrastructure, deployment, or another material state, apply current CDS side-effect classification and failed-layer/no-blind-rerun controls before resuming mutation. Terminal loss, SSH reconnect, missing executor receipt, or conversation interruption alone does not prove whether side effects occurred.

## Work identity
Prefer existing Tracker/GitHub issue/task identity over inventing a second ID system. Use it to distinguish same task, new work in the same project, and the same previously authorized bounded authorized Engineering-executor continuation.

## Decision and preservation continuity
Carry current accepted decisions, known-good boundaries, out-of-scope items, approved contracts, operator changes, shared foundations, design locks, and runtime/config contracts while still valid. Do not reopen them solely because the chat/session changed.

## Concurrent-session guard
Before material resume mutation, compare material indicators such as work item, branch/worktree, HEAD, uncommitted changes, latest handover/receipt, and open bounded task. If parallel mutation is plausible, resolve current ownership/state before continuing. This is collision detection, not a new locking architecture.


## CWS boundary
CWS may preserve operational continuity when applicable, but Project truth and Professional evidence remain authoritative for substantive continuation. `NEW CHAT != NEW STATE`. `SESSION ATTACHMENT != CURRENT OPERATIONAL TARGET`.
