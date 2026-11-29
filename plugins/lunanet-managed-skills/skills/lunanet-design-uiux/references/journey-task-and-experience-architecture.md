# Journey, Task and Experience Architecture

## Purpose
Model how users progress from intent to outcome across systems, channels and operational states before screen-level design.

## Journey architecture
For material journeys identify:
- actor/role and goal;
- entry conditions and trigger;
- stages/touchpoints/channels;
- user actions and decisions;
- system/service dependencies;
- handoffs;
- expected feedback/state;
- failure/degraded paths;
- completion and post-completion needs.

Separate current-state evidence from target-state design.

## Task architecture
For high-value or complex tasks model:
`Goal -> prerequisites -> user decision/action -> system response -> next decision -> outcome/recovery`.

Reduce unnecessary steps without deleting required safety, compliance or business controls. Use progressive disclosure where it lowers cognitive load without hiding consequential state.

## Flow quality
Check:
- clear entry/exit;
- no dead ends;
- reversible actions where appropriate;
- preserved working context;
- permission-aware branching;
- async/background continuity;
- interruption/resume;
- empty/error/degraded states;
- escalation/fallback;
- accessibility of the task path.

## Cross-channel experience
When a journey spans web/mobile/voice/physical/agent/notification channels, preserve identity, state continuity and handoff clarity. Do not assume backend synchronization; consume authoritative system behavior.

## Acceptance
A journey/task flow is not complete merely because the happy path exists. Material acceptance requires state, exception, recovery and decision consequences sufficient for implementation and QA.

## Journey/task optimization gate
For material flow change, optimize in this order:
1. preserve the user/business outcome and consequential truth;
2. preserve essential decisions, states, controls, exceptions, recovery and accessibility;
3. reuse sustainable cross-journey patterns and continuity where equal-or-stronger;
4. prove the user can complete and comprehend the task under materially applicable conditions;
5. only then remove avoidable steps, branching, context switches or ornamental interaction.

Do not reduce step count by hiding required state, confirmation, permission, safety, trust or recovery. Reopen only the proven affected journey/task segment.

## Personalized and adaptive task experience

Use personalization when expertise, explicit preferences or authorized task context materially improves comprehension or task completion. Consume Business/Product decisions about permissible adaptation, Legal privacy constraints and Engineering's actual data/algorithm capability. Distinguish novice/expert guidance, user-configurable preferences and context-dependent presentation from viewport responsiveness.

Define the default experience and the smallest useful adaptation: what changes, why, what remains stable and how the user recognizes and controls it. Preserve discoverability, consistent navigation and consequential state. Provide appropriate override, reset, preference persistence and fallback when context is missing, incorrect, unavailable or unwanted. Prevent adaptation from hiding essential choices or making authorized tasks inaccessible; a displayed role or personalized view must not change permissions or business rules.

Return adaptive task flows, state/exception behavior and user-control requirements for Engineering implementation. Evaluate the material comprehension and recovery questions using the existing proportionate UX method; do not claim user preference or study outcomes without actual evidence. Keep the default experience usable without personalization and avoid requiring adaptive algorithms or extra research for every interface.
