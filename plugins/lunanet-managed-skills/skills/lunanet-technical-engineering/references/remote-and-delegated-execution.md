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
6. **Return bounded, secret-safe evidence** (format below). Never print passwords, tokens, keys, session secrets or sensitive environment values; prove secrets by existence, mask, fingerprint, key ID or length.
7. **Reconcile actual against PLAN** before dependent progression: target, action class, action, changed scope, identities, privilege, expected vs actual effect, preservation boundary, validation, acceptance and recovery state. An unproven or discrepant item is not treated as satisfied.
8. **Review and QA.** Engineering performs attributable post-execution Review and own-domain QA against PLAN, receipt and actual state; other materially applicable Professionals perform their own. Deliver the result, residual condition and exact next safe/authorized action to the accountable principal or work record; delivery creates no acceptance or further authorization.
9. **Failure, re-run and recovery.**
   - Classify the failure by evidence: before any side effect, after a partial side effect, or after the intended effect with failed validation. Before any side effect: no automatic rollback, restart, rebuild, restore or compensating write.
   - Partial or uncertain effect (timeout, disconnect, missing evidence closure, retry ambiguity): STOP, reconcile actual state, then choose resume, forward-fix or rollback; never blind re-run a gate that may commit, push, migrate, deploy, delete or write non-idempotently.
   - Re-run the failed gate first; after PASS run only impacted regression.
   - Reconnect, new session, rebinding, identity/permission/credential, workspace or adapter change triggers only the minimum affected-layer requalification.
10. **Record.** Where an execution record workbook or equivalent applies, synchronize work ID, gate ID, PLAN/authorization reference, mechanism, actual identity, target/action/result, evidence pointer, side-effect/recovery state, last accepted checkpoint and exact next safe/authorized action.

## Multi-lane execution

- A lane is one bounded execution partition under one authorized parent work object. EXECUTION LANE != PROJECT WORK PACKAGE != PROFESSIONAL DOMAIN != GOVERNANCE AUTHORITY != NEW CDS LIFECYCLE. MULTI-LANE PARALLELISM != UNCONTROLLED MULTI-GATE PARALLELISM. Parallel lanes still follow every gate and authorization rule.
- Each lane resolves parent work ID, lane ID, mechanism, exact scope, explicit write ownership, out-of-scope, shared dependencies, preservation boundary, action authorization, acceptance, evidence and STOP conditions.
- Parallel mutation only with proven non-conflicting write ownership or an authorized serialization rule; otherwise serialize.
- A lane never mutates another lane's scope, spawns state-changing sub-executors or consumes a later authorization.
- Lane completion != parent completion: reconcile lane receipts and actual state, then run integrated validation; a failed lane reopens only proven impacted dependencies.

## Operator shell gate format (Linux/Unix; equivalent outcome on other shells)

- One gate = one complete copy-paste block with a stable Gate ID; never split a heredoc, script, SQL or migration block; no prose inside the block.
- Before the block state: Gate ID, purpose, target, session user and effective user when different, working directory, expected effect, expected PASS, evidence to return and STOP condition.
- Inside: `set -eu`, `set -o pipefail` when pipelines matter, an EXIT trap that preserves the return code and always prints the result and closing boundary; print PASS markers only after the proving assertion succeeds; add a BASELINE section only when prior evidence is invalidated.
- Operator returns the raw output from START COPY to END COPY inclusive, then stops unless continuation is authorized. Missing END COPY is reported as such and is never PASS.

```bash
bash <<'BASH'
set -eu
set -o pipefail
gate_id="<GATE_ID>"; gate_type="<GATE_TYPE>"
gate_exit() { rc=$?; trap - EXIT; echo
  if [ "$rc" -eq 0 ]; then echo "$gate_id RESULT: PASS"; else echo "$gate_id RESULT: FAIL rc=$rc"; fi
  echo "===================== END COPY $gate_id ====================="; exit "$rc"; }
trap gate_exit EXIT
echo "==================== START COPY $gate_id ===================="
echo "=== GATE CONTEXT ==="; echo "gate=$gate_id"; echo "type=$gate_type"
echo "session_user=$(id -un)"; echo "effective_user=$(id -un)"; printf "host="; hostname
echo "=== WORKING DIRECTORY ==="; cd <canonical-working-directory>; pwd
echo "=== EXECUTION / VALIDATION ==="
<gate-specific-commands-and-assertions>
echo "PASS: <specific acceptance statement>."
BASH
```

Runtime-user variant only when the runtime contract requires it: wrap with `sudo -u <runtime-user> -H env CDS_SESSION_USER="$(id -un)" bash <<'BASH'` and print `session_user=${CDS_SESSION_USER:-unknown}`. The runtime user comes from actual state, never a guess; `sudo -u -H` does not reproduce a service manager, container or secret-manager environment.

## Executor instruction and receipt fields

- **Instruction (semantic fields; natural task language is allowed when every material field is resolvable):** work/task ID; objective; lifecycle stage; gate/acceptance boundary; parent work ID and lane ID; PLAN ID, status and authorization reference; mechanism and connected path; bound target; effective identity and privilege boundary; negative boundary evidence; controlling pointers; exact target (environment, repository/workspace, revision, resource); accepted baseline; valid prior evidence to reuse; minimum revalidation; authorized scope; out-of-scope; preservation boundary; required change; constraints; write ownership; action-class authorization matrix (READ, EDIT, TEST, BUILD, INSTALL, ACTIVATE/CUTOVER, COMMIT, PUSH, PR, MERGE, RELEASE/PUBLISH, DEPLOY, ROLLBACK/RECOVER, DELETE/DECOMMISSION, OTHER); validation; acceptance; required evidence; rollback/recovery; STOP conditions; next authorized boundary.
- **Receipt:** work, parent and lane IDs; PLAN/authorization reference; mechanism; human principal/operator; actual path, target binding and effective identity; actual privilege method; target acted on; actions performed; changed scope; reused evidence; targeted revalidation; validation performed; result COMPLETE / PARTIAL / FAILED / UNCERTAIN / NOT EXECUTED; side-effect classification; source-control/checkpoint state; deviation; unproven state; recovery note; evidence pointers; last accepted checkpoint; next safe action; exact next authorized action; authorization envelope status (CURRENT / PARTIALLY CONSUMED / INVALIDATED / EXPIRED); progression eligibility; invalidation trigger; record reference.
- An executor is an execution mechanism, not a second requirements, architecture, Project or governance layer; on material contradiction between contract and actual state it stops the affected mutation and returns DISCREPANCY / IMPACT with exact conflict, scope, evidence and required decision.
- Host adapters translate this contract into native workspace and tool mechanics without changing its semantics; an adapter or control plane does not create a new access path or direct permission.
