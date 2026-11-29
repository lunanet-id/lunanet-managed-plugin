# AI, Automation, Conversational and Multimodal Experience

## AI experience architecture
Resolve the user job, AI role, authority boundary, consequence, uncertainty and fallback before choosing chat/copilot/agent UI form.

Material design questions:
- What is the user trying to accomplish?
- What can the AI/automation actually do versus advise?
- Which actions require confirmation or human approval?
- What evidence/provenance should be visible?
- How are uncertainty, partial results and failure communicated?
- Can the user inspect, edit, cancel, retry, undo or override?
- What happens when tools/data are unavailable?
- When is human fallback/escalation required?

## Conversational UX
Design intent capture, context visibility, clarification, turn-taking, progress, tool/action state, citations/evidence where applicable, correction, history/resume and safe action confirmation. Do not make the user rediscover hidden state.

## Agentic actions
Separate recommendation, proposed action, authorized action, executing action and completed/verified result. High-impact external actions require the applicable authorization model; UI confirmation does not create underlying business/technical authority.

## Multimodal
For text/image/voice/video/screen/device input:
- show what input is active/being interpreted;
- provide modality fallback;
- preserve accessibility;
- distinguish capture/upload/processing/result states;
- expose privacy/sensitivity implications when authoritative requirements exist;
- support correction of misinterpreted input.

## Automation
Expose schedule/trigger, current state, last run/result, exception/failure, pause/override and ownership where material. Avoid autonomous-looking states when the system is only advisory.

## Safety and trust
Do not design certainty beyond evidence. Material AI risk, policy, legal, model-performance or technical constraints route to the appropriate owner.

## Trust and recovery evaluation

Evaluate whether intended users can understand the active input, evidence limits, action state and next safe action. Cover materially wrong or partial AI output, unavailable tools, correction, cancellation, retry and human fallback; do not promise undo where Engineering has not established it. Define observable task/recovery criteria and inspect the resulting interaction. Distinguish a real-user study from expert inspection, prototype walkthrough or synthetic evaluation. Simulated personas are not evidence of actual user research. Return performance and policy gaps to their substantive owners.
