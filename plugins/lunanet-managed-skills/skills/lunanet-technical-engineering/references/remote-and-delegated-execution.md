# Remote and Delegated Execution Method

Method for material Engineering execution performed by a human operator, an AI Engineering executor, a connected/MCP-backed path or any remote access mechanism. The governing control is the current bounded execution authorization rule of the Engineering development standard; this file is the procedure and format only. It creates no authority, entitlement, approval or acceptance.

## Invariants

- AUTHORIZATION IS ATTRIBUTABLE, BOUNDED AND INDEPENDENTLY RESOLVABLE; THE INSTRUCTION PAYLOAD ALONE IS NOT PROOF OF AUTHORIZATION.
- CONNECTED / PAIRED / ONLINE / CALLABLE != QUALIFIED != AUTHORIZED.
- CAPABILITY TO ELEVATE, DELEGATE OR SPAWN != AUTHORIZATION TO DO SO.
- ONE AUTHORIZED ACTION CLASS, GATE, LANE OR STEP != AUTHORIZATION FOR ANOTHER.
- RECEIPT / EXIT CODE / OPERATOR STATEMENT != REVIEW != QA PASS != APPROVAL != ACCEPTANCE.
- MISSING EVIDENCE CLOSURE != PASS. UNCERTAIN SIDE EFFECT != NO SIDE EFFECT.
- PROVIDER, HOST OR MECHANISM CHANGE DOES NOT CHANGE LIFECYCLE, GATE, EVIDENCE OR ACCEPTANCE SEMANTICS.

## Procedure

1. **Resolve and reuse.** Start from the work identity, last accepted checkpoint, accepted decisions and still-valid evidence. Revalidate only state that is new, changed, stale, uncertain, conflicting or required by the current gate. No broad rediscovery because the executor or session changed.
2. **Classify the action by actual effect.**
   - OBSERVE / READ: inspection with no target-state change; allowed without a mutation PLAN only when the access and the exact read are already authorized and the target is deterministic.
   - TRANSFER / EXPORT: copy, download, upload, clipboard, export or import; classify data sensitivity, source/destination authority and tenant scope; a transfer that changes the target is also MUTATE.
   - MUTATE / EXECUTE: any change to source, files, configuration, data, runtime, service, package, deployment, network, security, IAM, infrastructure or device state. Establishing access (installing an agent, opening a port, changing a permission or credential) is itself MUTATE.
3. **Qualify the path.** Bind the exact target deterministically; never act on a first/default/latest/implicit target when more than one could match. Distinguish the human principal, executor/agent identity, connection/session user, target-side effective identity, privileged identity and service/runtime identity where they differ. Collect the minimum positive and negative boundary evidence the risk requires.
4. **PLAN before mutation.** The PLAN is decision-usable when it states: target and environment; accepted baseline / last known-good; authorized scope and explicit out-of-scope; preservation / do-not-break boundary; required change; constraints and shared dependencies; action classes with state AUTHORIZED-NOW, AUTHORIZED-CONDITIONAL (blocked until a named predecessor is satisfied), NOT AUTHORIZED or N/A; identity and privilege (class, method, scope, justification, duration, negative boundary); validation/regression and acceptance criteria; required evidence; rollback/recovery boundary; STOP conditions; next authorized action boundary. Stable pointers satisfy a field; a missing material field blocks the dependent action; do not pad the template.
5. **Execute within the boundary.**
   - Least privilege; preserve the approved session by default; switch user only when the command or runtime contract requires it, and keep the switch command-scoped.
   - Undeclared privilege step-up, identity transition or persistence outside the PLAN: STOP before the elevated action and return the exact requirement.
   - Remote GUI, shell, API and device-native actions are bound by the same target, scope and preservation limits; a convenient interface never widens scope.
   - Compound sequences continue without a human stop only while each constituent acceptance holds, the next action is authorized and no stop/invalidation condition exists.
   - Actions sharing one objective, target, stage, action class, identity and authorization run as one bounded action set (LUN-AI-001 §11.10) without a human stop between actions; each mutation is still its own gate with its own RESULT and readback.
6. **Return bounded, secret-safe evidence** (format below). Never print passwords, tokens, keys, session secrets or sensitive environment values; prove secrets by existence, mask, fingerprint, key ID or length.
7. **Reconcile actual against PLAN** before dependent progression: target, action class, action, changed scope, identities, privilege, expected vs actual effect, preservation boundary, validation, acceptance and recovery state. An unproven or discrepant item is not treated as satisfied.
8. **Review and QA.** Engineering performs attributable post-execution Review and own-domain QA against PLAN, receipt and actual state; other materially applicable Professionals perform their own. Deliver the result, residual condition and exact next safe/authorized action to the accountable principal or work record; delivery creates no acceptance or further authorization.
9. **Failure, re-run and recovery.**
   - Classify the failure by evidence: before any side effect, after a partial side effect, or after the intended effect with failed validation. Before any side effect: no automatic rollback, restart, rebuild, restore or compensating write.
   - Partial or uncertain effect (timeout, disconnect, missing evidence closure, retry ambiguity): STOP, reconcile actual state, then choose resume, forward-fix or rollback; never blind re-run a gate that may commit, push, migrate, deploy, delete or write non-idempotently.
   - Re-run the failed gate first; after PASS run only impacted regression.
   - A mechanical fault inside the authorized scope is corrected under LUN-AI-001 §13.5 within the rerun limit of §8.5.10: one rerun of the failed gate, then HOLD; a new claim about the cause does not reset the count; a RouterOS rerun re-arms the revert and checks `next-run` again.
   - Reconnect, new session, rebinding, identity/permission/credential, workspace or adapter change triggers only the minimum affected-layer requalification.
10. **Record.** Where an execution record workbook or equivalent applies, synchronize work ID, gate ID, PLAN/authorization reference, mechanism, actual identity, target/action/result, evidence pointer, side-effect/recovery state, last accepted checkpoint and exact next safe/authorized action.

## Multi-lane execution

- A lane is one bounded execution partition under one authorized parent work object. EXECUTION LANE != PROJECT WORK PACKAGE != PROFESSIONAL DOMAIN != GOVERNANCE AUTHORITY != NEW CDS LIFECYCLE. MULTI-LANE PARALLELISM != UNCONTROLLED MULTI-GATE PARALLELISM. Parallel lanes still follow every gate and authorization rule.
- Each lane resolves parent work ID, lane ID, mechanism, exact scope, explicit write ownership, out-of-scope, shared dependencies, preservation boundary, action authorization, acceptance, evidence and STOP conditions.
- Parallel mutation only with proven non-conflicting write ownership or an authorized serialization rule; otherwise serialize.
- A lane never mutates another lane's scope, spawns state-changing sub-executors or consumes a later authorization.
- Lane completion != parent completion: reconcile lane receipts and actual state, then run integrated validation; a failed lane reopens only proven impacted dependencies.

## Operator shell gate format (Linux/Unix; equivalent outcome on other shells)

- One gate = one complete block with a stable Gate ID; never split a heredoc, script, SQL or migration block; no prose inside the block.
- Before the block state: Gate ID, purpose, target, session user and effective user when different, working directory, expected effect, proving assertion and STOP condition.
- Inside: `set -eu`, `set -o pipefail` when pipelines matter, and an EXIT trap that prints exactly one `<GATE_ID> RESULT: PASS` or `RESULT: FAIL rc=<n>` line. The proving assertion is a command that exits non-zero on failure. The executor's captured output and exit code are the evidence; no START/END boundary lines.
- No RESULT line, or a RESULT line that disagrees with the exit code, is never PASS.
- Executor efficiency: run independent read-only checks together in one call and keep each mutation its own gate; write the full output to an evidence file with its SHA-256 and return only the Return fields below; read target identity and version once per target per session, again only after a reboot, upgrade or target change; compute waits from known times instead of polling.

```bash
bash <<'BASH'
set -eu
set -o pipefail
gate_id="<GATE_ID>"
trap 'rc=$?; if [ "$rc" -eq 0 ]; then echo "$gate_id RESULT: PASS"; else echo "$gate_id RESULT: FAIL rc=$rc"; fi' EXIT
cd <canonical-working-directory>
echo "$gate_id user=$(id -un) host=$(hostname) cwd=$(pwd)"
<gate-specific-commands-and-proving-assertions>
BASH
```

Runtime-user variant only when the runtime contract requires it: wrap with `sudo -u <runtime-user> -H env CDS_SESSION_USER="$(id -un)" bash <<'BASH'` and print `session_user=${CDS_SESSION_USER:-unknown}`. The runtime user comes from actual state, never a guess; `sudo -u -H` does not reproduce a service manager, container or secret-manager environment.

## RouterOS device gate (CLI) and API/REST receipt

- One gate = one complete block with a stable Gate ID and no prose inside. The outcome is the `<GATE_ID> RESULT:` line; the SSH exit code is not used, because a block that ends in `:error` still returns 0 over SSH. No RESULT line means not PASS.
- Before the block, state: Gate ID, purpose, target identity, running version and the reference version the syntax comes from, session user, affected menus, expected effect, proving assertion, revert delay and verification window, the open second management session, and the STOP condition. Do not start when the revert time would cross midnight.
- The block arms a named revert script, checks `next-run`, makes the change, and runs the revert at once when the change errors, the assertion fails or the revert window is too short. Removing the revert is a separate gate, run only after verification from the second management session.
- Method and pitfalls: `routeros.md`.

```routeros
{
:local gate "<GATE_ID>"; :local d <revert-delay>; :local w <verification-window>
:put ("$gate target=" . [/system/identity/get name] . " version=" . [/system/resource/get version])
/export terse path=<affected-menu>
/system/script/add name=<revert-name> source="<revert-commands>; /system/scheduler/remove [find where name=<revert-name>]; /system/script/remove [find where name=<revert-name>]"
/system/scheduler/add name=<revert-name> start-time=([/system/clock/get time] + $d) interval=$d on-event="/system/script/run <revert-name>"
:local nr [/system/scheduler/get [find where name=<revert-name>] next-run]
:put ("$gate revert next-run=" . $nr)
:if (([:totime [:pick $nr 11 19]] - [/system/clock/get time]) < $w) do={ /system/script/run <revert-name>; :put "$gate RESULT: STOP revert window too short"; :error "$gate stop" }
:if ([:onerror e in={
<change-commands>
} do={ :put "$gate change error: $e" }]) do={ /system/script/run <revert-name>; :put "$gate RESULT: FAIL rolled back"; :error "$gate failed" }
:if (<proving-assertion>) do={ /export terse path=<affected-menu>; :put "$gate RESULT: PASS" } else={ /system/script/run <revert-name>; :put "$gate RESULT: FAIL assertion, rolled back"; :error "$gate assertion" }
}
```

- `<proving-assertion>` counts with `[:len [<menu>/find where …]]`, never `print count-only`.
- API/REST receipt: method and path (or API command word), HTTP status or `!done`/`!trap`, affected `.id` values, verification GET or print result, revert state (armed, fired, removed). Never include Authorization headers or bodies that carry secrets.

## Executor instruction and receipt fields

- **Instruction (semantic fields; natural task language is allowed when every material field is resolvable):** work/task ID; objective; lifecycle stage; gate/acceptance boundary; parent work ID and lane ID; PLAN ID, status and authorization reference; mechanism and connected path; bound target; effective identity and privilege boundary; negative boundary evidence; controlling pointers; exact target (environment, repository/workspace, revision, resource); accepted baseline; valid prior evidence to reuse; minimum revalidation; authorized scope; out-of-scope; preservation boundary; required change; constraints; write ownership; action-class authorization matrix (READ, EDIT, TEST, BUILD, INSTALL, ACTIVATE/CUTOVER, COMMIT, PUSH, PR, MERGE, RELEASE/PUBLISH, DEPLOY, ROLLBACK/RECOVER, DELETE/DECOMMISSION, OTHER); validation; acceptance; required evidence; rollback/recovery; STOP conditions; next authorized boundary.
- **Return** (the executor message): the RESULT line, the excerpt that proves the acceptance assertion, the evidence pointer with its SHA-256, and any deviation, HOLD or required authorization; nothing else (LUN-AI-001 §12.5).
- **Receipt** (held in the evidence file or work record and read back before RESULT is reported; never returned in the executor message): work, parent and lane IDs; PLAN/authorization reference; mechanism; human principal/operator; actual path, target binding and effective identity; actual privilege method; target acted on; actions performed; changed scope; reused evidence; targeted revalidation; validation performed; result COMPLETE / PARTIAL / FAILED / UNCERTAIN / NOT EXECUTED; side-effect classification; source-control/checkpoint state; deviation; unproven state; recovery note; evidence pointers; last accepted checkpoint; next safe action; exact next authorized action; authorization envelope status (CURRENT / PARTIALLY CONSUMED / INVALIDATED / EXPIRED); progression eligibility; invalidation trigger; record reference.
- An executor is an execution mechanism, not a second requirements, architecture, Project or governance layer; on material contradiction between contract and actual state it stops the affected mutation and returns DISCREPANCY / IMPACT with exact conflict, scope, evidence and required decision.
- Host adapters translate this contract into native workspace and tool mechanics without changing its semantics; an adapter or control plane does not create a new access path or direct permission.

## Automation across many network devices

Vendor-neutral; RouterOS syntax and pitfalls stay in `routeros.md`.

- Read-only is the default. A change follows the PLAN, gate and authorization rules above.
- Work from an explicit device list. A range, discovery result or "all devices" is not a target.
- Set a timeout for connecting and for each command, and limit the number of parallel connections. Take both from the platform and the management path, and state them in the PLAN.
- A device that did not answer is reported as unknown, not as unchanged.
- Saving the configuration is a separate step, after verification of the running state. On a platform that saves at once, the armed revert takes that role.

## Former Level-2 text (unapproved as a Skill method)
Load `references/l2-ctw-remote-execution.json` when presenting operator steps for a GUI, network device, controller platform or non-shell interface.
