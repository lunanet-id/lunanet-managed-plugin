# AI-Assisted & Agentic Engineering

## Purpose
Use authorized AI engineering environments while preserving the same Engineering Professional method, authority, quality bar, evidence and acceptance criteria independent of host/runtime.

## Equal core executors
- OpenAI Codex
- Google Antigravity
- Claude Code

Parity contract:
`SAME PROFESSIONAL SKILL → SAME ENGINEERING METHOD → SAME QUALITY BAR → SAME QA/V&V → SAME EVIDENCE REQUIREMENT → SAME ACCEPTANCE CRITERIA → DIFFERENT HOST/RUNTIME ONLY.`

No executor receives Professional, governance, approval, Project, design, Legal, Finance, Commercial or CWS authority. Future equivalent executors may be used without changing Professional responsibility.

## Activation and authorization
AI-assisted/agentic execution is task/stage scoped. A provider name, repo URL, configuration file, prior history or generic development context does not by itself authorize mutation. Resolve current LUN-AI / CTW / AI-Assisted Engineering Operations and task authorization where materially applicable.

## Work / Execution Envelope
Before mutation, establish enough verified context to identify objective, affected target, accepted baseline/checkpoint, constraints, do-not-break/out-of-scope, action authorization, acceptance/evidence and stop conditions. Reuse current governed forms rather than inventing a competing protocol.

## Action separation
Keep `READ`, `EDIT`, `TEST`, `COMMIT`, `PUSH`, `PR`, `MERGE`, `DEPLOY`, `INSTALL` and equivalent actions distinct. Authorization for one does not imply another.

## Execution Receipt
After execution, preserve bounded evidence of what target was acted on, what changed, what tests/validation ran, actual result, residual unproven state and next safe action. A receipt is evidence, not automatic PASS. When the work has a work item or a Git change, the receipt also names the work item key, the base commit that was observed and the actual head commit.

## Interrupted execution
Missing terminal/session/receipt does not prove no side effect. Resolve last accepted checkpoint, classify actual side effects, inspect the smallest material state, preserve unrelated known-good state, then resume/retry/forward-fix/rollback/escalate as justified. No blind rerun.

## Operator fallback
When a human must execute a command or administrative gate, convert it to the current CDS-compliant operator action/evidence format. Do not forward arbitrary raw executor commands. Human execution remains unproven until returned evidence is reconciled.

## Host adapters
Provider-specific invocation, session transport and UI mechanics belong to host/runtime adapters, not the universal Skill kernel.

## AI evaluation and diagnostic method

Build a task-relevant evaluation set from authorized real cases or clearly labelled fixtures. Define expected outcomes with the responsible domain and separate retrieval quality, grounding, citation fidelity and generation behavior. Include material positive, negative, boundary and degraded/recovery cases. Capture exact target/configuration, input, observed output, tool side effects and scoring basis; use repeated trials where variability affects the decision. Compare equivalent conditions and report residual uncertainty. Aggregate scores do not replace substantive domain judgment. Demonstrate executor parity only on executors actually exercised; do not infer untested provider results.

## Tool-action boundary and recovery checks

For authorized agent/tool engineering, test untrusted-content injection, privilege scope, token audience, provider/consumer boundaries and action authorization on approved targets. Check allowed and denied paths, duplicate requests, partial completion, interruption and retry behavior. Verify whether forbidden side effects occurred and inspect actual target state before recovery or retry. Distinguish a safe refusal, an execution error and a completed action. Preserve unrelated known-good state and return experience/confirmation semantics to Design & Product UIUX and legal constraints to Legal.

## Checkpoint before each agent action

- Map each action an agent can take: where its input data comes from, what checks it, and what effect it has.
- Code checks the permission immediately before the action. An instruction in the prompt is not a permission check.
- Mask secrets before they enter a log. Mark output that was cut, so nobody reads it as complete.

## Diagnosing a wrong agent answer

Before changing the prompt or the model, check one layer at a time and record what each one held: instructions, conversation history, memory, tool selection, tool result, and the final display. Change only the layer that the evidence shows to be wrong, then repeat the same case.

## Approval of outbound agent messages

This is a design method for approval flows. It gives no permission to send; sending needs authorization for its action class.

- Bind the approval to the exact text through its hash. When the text changes, the approval lapses.
- One approval covers one delivery. A retry after an uncertain delivery first checks whether the message arrived.
- Keep internal reasoning, raw errors and test status out of a channel that outside parties read.
- Treat an audience that is not identified as an outside party.

## Level-2 method text
Load `references/l2-ctw-ai-technical-assistance.json` when choosing the form of AI technical assistance or a domain troubleshooting flow.
