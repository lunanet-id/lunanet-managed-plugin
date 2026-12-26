# Interaction, State, Feedback and Recovery

## Interaction architecture floor
Every meaningful interaction follows a comprehensible chain:
`INTENT -> TRIGGER -> IMMEDIATE ACKNOWLEDGEMENT -> PROCESSING / STATE CHANGE -> OUTCOME -> RECOVERY / NEXT ACTION`.
A click, tap or key action that seems to vanish without acknowledgement or state change does not conform.

## Input-state baselines
- Pointer, where applicable: Default -> Hover -> Focus -> Pressed -> Active/Selected -> Result.
- Keyboard: Default -> Focus -> Activate -> Result.
- Touch: Default -> Pressed -> Selected/Result.
Every actionable region gives perceivable feedback suited to the supported modality. Interactive is not animate everything.

## Action hierarchy
Distinguish primary, secondary, tertiary, destructive and system actions. A region should normally have one dominant primary action when a primary action exists; frequent secondary actions stay available with lower emphasis; rare actions may move into a controlled overflow. Destructive and high-risk actions are visually, spatially and behaviorally distinct from routine primary actions.

## Overlay selection
"Pop-up" is not a component contract; choose an explicit pattern:
- dialog or modal for bounded blocking interaction;
- drawer or side panel for secondary workspace or context;
- bottom sheet for contextual or action surfaces on suitable mobile contexts;
- popover for contextual non-blocking content;
- dropdown or context menu for choices and actions;
- tooltip for short supplementary explanation;
- full-screen dialog for focused tasks that need the full space.

## Modal and focus contract
A true modal defines: purpose; trigger; accessible title; logical initial focus; focus containment; background inertness; keyboard behavior; Escape and backdrop rule; a visible close mechanism; scrolling; unsaved-state handling; actions; loading and error states; responsive transformation; focus restoration. Nested blocking modals are prohibited by default: use state replacement, a stepper, a drawer, inline expansion or a dedicated page unless an approved exception exists.

## Tooltip and popover
A tooltip is supplementary only: essential instructions, errors, warnings, permission explanations and required information always exist outside it. Content shown on hover or focus is accessible and dismissible as the platform and accessibility rules require. Interactive popovers define trigger, focus and keyboard semantics, dismissal, and placement and overflow behavior.

## Semantic layers
Layering uses semantic layer roles or tokens, never arbitrary per-module z-index values. A conceptual order may include: base -> sticky -> dropdown -> popover -> tooltip -> drawer/sheet -> modal -> critical system overlay. Exact numeric values belong to the foundation.

## Keyboard shortcuts
Keyboard accessibility is not the same as keyboard productivity. Shortcuts may accelerate work, but essential capability never depends on shortcuts alone. Control shortcut scope, discoverability and collisions with browser, operating-system and assistive-technology keys; character-only shortcuts offer disable, remap or focus-scoped behavior where applicable.

## Gesture and direct manipulation
Drag and drop, reorder, resize, swipe, long press, sliders, map or topology manipulation and pinch/zoom may accelerate work; essential capability keeps an appropriate alternative where required. High-impact single-pointer actions should avoid irreversible execution on pointer-down unless that is essential or safely reversible.

## Risk-proportional confirmation
Scale the treatment to risk:
- low risk and reversible: execute, with Undo when safe;
- medium risk: confirm where useful;
- high risk or irreversible: explicit confirmation;
- catastrophic or broad scope: strong confirmation that shows target and scope, and typed verification only when justified.
Confirmation never substitutes for good error prevention.

## Loading and processing
Use a skeleton for structured content, a spinner for short work of unknown duration, progress when the work is measurable, and local loading when only part of the page changes. While processing, prevent duplicate submission or repeated high-impact actions where duplication or races are a risk.

## Perceived performance
- Acknowledge user actions promptly even while backend processing continues; long-running operations show truthful progress or state, never fake progress.
- The latest applicable response wins; stale earlier responses never overwrite newer user intent.
- Background refresh should avoid blocking unrelated regions.
- Cache and prefetch may speed things up but never hide stale data; freshness and invalidation stay truthful.
- Exact technical latency targets belong to Engineering or product authority; Design & Product UIUX owns acknowledgement, state honesty and perceived continuity.
- Reserve the space of content that arrives later, such as an image, banner, list or result, so that the layout does not jump while the user reads or aims.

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

## Feedback taxonomy
Keep semantic severity separate from interaction priority:
- Semantic severity: Success, Information, Warning, Error, Critical.
- Interaction priority: Passive, Informative, Important, Urgent, Blocking.
Critical severity does not automatically mean blocking. Choose the pattern from severity, urgency, persistence, scope and recovery need together.

## Feedback pattern selection
Use the lightest pattern that makes the outcome, risk and required action clear: inline validation, local error, toast or snackbar, banner or message bar, badge or status indicator, local progress or status, notification or activity center, modal dialog. Success does not always need a toast when the resulting state already confirms it. Feedback must answer what happened, whether work is still progressing, what changed, what the user should do next and whether recovery is possible. Avoid transient-only feedback for consequential outcomes.

## Error and recovery
Minimum error contract: what happened -> the impact -> what the user can do next. Error handling should preserve working context and input where safe and provide a next safe action (retry, adjust input or filter, reconnect, request access, restore draft, alternate route). Generic errors should be avoided when safer actionable context exists; explain the actionable cause at the right abstraction, avoid blame and expose escalation or fallback when needed. Never show stack traces, credentials, secrets, sensitive internal paths or security details to ordinary users.

## Partial success and background work
- Bulk, multi-file, sync, import, export, provisioning and other async operations distinguish All Success, Partial Success, All Failed, Cancelled and Queued where applicable.
- Recommended lifecycle (a default sequence, not a mandated one): Requested -> Queued -> Processing -> Completed | Completed with Issues/Partial | Failed | Cancelled. Offline sync may use Pending Sync -> Syncing -> Synced | Sync Failed.
- Long-running work should remain findable through contextual status, an activity or job center, a notification center or an equivalent.
- Retry never blindly duplicates work that already completed.

## Notification fatigue
Deduplicate, prioritize, group or aggregate notifications that share a root cause. Persistent actionable messages never disappear without a recovery route; a toast is not audit history. External notifications (push, email) that are part of the product follow the same severity, fatigue, privacy, localization and deep-link rules and are never the only durable place for critical information that should stay discoverable in the product.

## Empty and unavailable states
Distinguish, where they occur: empty or first use; zero search result; zero filter result; no permission; not available; loading failed; offline; unsupported; archived or removed. Each state explains the real condition and the right recovery or next action.

## Concurrent editing and history
Where concurrent editing matters, silent overwrite should be prevented and the user should have a review, reload or merge path that keeps their work where feasible. For high-impact workflows, authorized users should be able to see meaningful change history (what changed, who, when, previous and new value) as product and security authority allow.

## Optimistic UI
Use only when the action is low-risk, reversible/reconcilable and authoritative system behavior supports it. Do not fake completion for irreversible, financial, security-sensitive or otherwise high-impact actions.

## Interaction ergonomics
Consider keyboard/focus, target size, gesture alternatives, pointer/touch differences, latency, repeated operations, bulk actions, undo, confirmation fatigue and sustained-use efficiency.

## Motion purpose
Motion has a purpose: continuity, spatial relationship, state transition, focus, feedback or, on marketing pages, atmosphere and storytelling. Respect the reduced-motion preference. In working interfaces, continuous decorative movement, large unnecessary spatial shifts and fatiguing animation do not conform.

An animation can be interrupted and never blocks input: a new user action takes effect at once. Leaving motion is shorter than entering motion, because the user has already decided to move on.

## Motion, sound and haptic interaction

Use motion, sound or haptic feedback where it materially clarifies orientation, continuity, acknowledgement, attention or task outcome. Tie each cue to a user intent and actual state transition; define onset, duration, interruption, sequencing and reduced/disabled behavior at the level needed for implementation. Avoid effects that obscure work, imply false completion or delay consequential feedback.

Design coordinated visual, auditory and tactile cues without relying on one modality for essential meaning. Preserve readable persistent state, keyboard/focus continuity, alternatives, user controls and a usable reduced-motion/silent/no-haptic experience. Consider repeated use, distraction, environment and accessibility; consume Engineering device/platform feasibility, Legal safety/accessibility conditions and Commercial brand intent where material.

Return the interaction specification, timing/feedback relationships, accessible alternatives and bounded design acceptance behavior. Use the existing proportionate design-validation method; a specification or prototype does not establish actual device support or runtime behavior. Effects are available techniques, not requirements for all interfaces; preserve an understandable task path when a modality is unavailable or unwanted.
