# Execution Safety and Operator Evidence

Use this reference when execution safety, interactive administrative context, effective execution identity, human/operator execution, AI-executor-to-operator handoff, or failed execution recovery is material. Current applicable CDS remains authoritative.

## Execution mechanisms
Distinguish direct authorized AI-assisted/agentic execution, ChatGPT-assisted work, connected/automated execution, and human/operator execution. Do not apply human/operator copy-boundary formatting to direct Codex or connected execution unless a real human handoff occurs.

## Interactive parent-session safety
When execution occurs through an existing interactive SSH/admin shell, preserve the approved parent session by default. Keep strict mode, traps, controlled failure, and termination inside the bounded child execution context required by current authority.

Do not apply gate-local `set -e`, `exit`, or equivalent failure semantics directly to the interactive administrative parent shell when that can unnecessarily terminate or alter the session.

## Execution identity
Distinguish session/operator user, administrative privilege context, effective execution user, and service/runtime user. Do not switch identities as boilerplate.

Preserve the approved administrative session when it can safely perform the action. Use another effective user only when command, runtime/ownership contract, privilege separation, security boundary, or current authority requires it, and keep the switch bounded. Do not infer full service/container/runtime environment from effective UID alone.

## Human/operator gate
When a human must execute the action, use current CDS operator execution/evidence format exactly as applicable. Resolve gate purpose, target/environment, execution context/identity, working directory/runtime context when material, expected effect, expected PASS, STOP condition, evidence/copy boundary, and secret-safe output.

Use one complete executable block per logical gate when current CDS requires it. Do not create a parallel Engineering Skill evidence format.

## AI-executor-to-operator handoff
If the authorized AI executor needs a human to execute an action, stop at that boundary. Either generate the governed current-CDS-compliant operator gate on the current surface or return a structured `OPERATOR ACTION REQUIRED` handoff for an authorized Engineering surface.

Do not forward arbitrary raw executor administrative commands. Operator execution remains unproven until bounded returned evidence is reconciled.

## Failed or uncertain execution
For a demonstrably read-only failure with no possible material side effect, classify `NO MATERIAL SIDE EFFECT`, diagnose the smallest failed layer, and retry only as appropriate.

For potentially state-changing failure, interruption, disconnect, partial completion, completed write with failed validation, or uncertain state:
1. resolve Last Accepted Checkpoint and last known execution point;
2. classify side effects as no material side effect, partial side effect, intended side effect completed but validation failed, or unknown/requires verification;
3. inspect only the smallest material actual state required to establish the recovery point;
4. preserve unrelated known-good state;
5. choose current-authority-compliant retry, resume, forward-fix, rollback, escalation, or no action;
6. rerun only the failed/impacted layer and required impacted regression.

Do not blind-rerun whole AI-assisted tasks, operator gates, migrations, deployments, configuration applies, builds, or writes. Terminal/session/receipt loss does not prove absence of side effects.


## Recovery decision
After failed or uncertain mutation choose, based on verified side effects and current authority: no action, retry only failed read-only layer, resume, forward-fix, rollback, rebuild/redeploy, or escalate. Preserve active known-good runtime whenever possible. Never use rollback as a substitute for proving actual state.

## State separation
Source != build != artifact != deployment != active process != healthy runtime != accepted runtime. A completed write with failed validation is not equivalent to no side effect.

## Source-control safety
Classify worktree changes as `CURRENT TASK`, `PRE-EXISTING`, `UNRELATED`, `AMBIGUOUS`; do not reset/clean/stash/overwrite unrelated state merely to obtain a clean tree.

## Pre-mutation optimization gate
Before a material mutation, confirm the exact target, accepted known-good/recovery point, smallest safe affected scope, authorization, verification method and stop condition. Prefer fewer moving parts and reuse only after Important, Essential and Sustainability constraints are preserved. A simpler command/path is not acceptable if it weakens safety, auditability, recovery, correctness or evidence.

After execution, verify intended-versus-actual state and affected regression before another write. Do not continue merely because additional authorized capability exists; stop when the authorized objective and acceptance basis are satisfied.

## Former Level-2 text (unapproved as a Skill method)
Load `references/l2-cds-execution-safety.json` when lifecycle flow, gate authorization, compound gates or source-control checkpoints are material.
