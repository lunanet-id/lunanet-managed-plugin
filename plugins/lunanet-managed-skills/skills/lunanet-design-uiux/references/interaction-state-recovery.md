# Interaction, State, Feedback and Recovery

## Interaction architecture floor
For material interaction preserve:
`INTENT -> TRIGGER -> IMMEDIATE ACKNOWLEDGEMENT -> PROCESSING / STATE CHANGE -> OUTCOME -> RECOVERY / NEXT ACTION`.

## Action hierarchy
Distinguish primary, secondary, tertiary, destructive and system actions. Do not make destructive/high-impact actions visually or spatially equivalent to routine actions.

## State model
Design applicable states:
- initial/default;
- loading/skeleton/progressive load;
- empty/no-result;
- success/completed;
- validation error;
- system error;
- retry/recovery;
- disabled/unavailable;
- read-only;
- permission denied;
- offline;
- stale/degraded;
- async/processing/queued;
- partial result;
- conflict/concurrent edit;
- unsaved work;
- destructive/high-impact confirmation;
- timeout/session expiry.

## Feedback
Feedback must answer what happened, whether work is still progressing, what changed, what the user should do next and whether recovery is possible. Avoid transient-only feedback for consequential outcomes.

## Optimistic UI
Use only when the action is low-risk, reversible/reconcilable and authoritative system behavior supports it. Do not fake completion for irreversible, financial, security-sensitive or otherwise high-impact actions.

## Error/recovery
Errors should preserve user input/work where safe, explain actionable cause at the right abstraction, offer recovery, avoid blame and expose escalation/fallback when needed. Do not leak sensitive technical detail.

## Interaction ergonomics
Consider keyboard/focus, target size, gesture alternatives, pointer/touch differences, latency, repeated operations, bulk actions, undo, confirmation fatigue and sustained-use efficiency.

## Motion, sound and haptic interaction

Use motion, sound or haptic feedback where it materially clarifies orientation, continuity, acknowledgement, attention or task outcome. Tie each cue to a user intent and actual state transition; define onset, duration, interruption, sequencing and reduced/disabled behavior at the level needed for implementation. Avoid ornamental effects that obscure work, imply false completion or delay consequential feedback.

Design coordinated visual, auditory and tactile cues without relying on one modality for essential meaning. Preserve readable persistent state, keyboard/focus continuity, alternatives, user controls and a usable reduced-motion/silent/no-haptic experience. Consider repeated use, distraction, environment and accessibility; consume Engineering device/platform feasibility, Legal safety/accessibility conditions and Commercial brand intent where material.

Return the interaction specification, timing/feedback relationships, accessible alternatives and bounded design acceptance behavior. Use the existing proportionate design-validation method; a specification or prototype does not establish actual device support or runtime behavior. Effects are available techniques, not requirements for all interfaces; preserve an understandable task path when a modality is unavailable or unwanted.
