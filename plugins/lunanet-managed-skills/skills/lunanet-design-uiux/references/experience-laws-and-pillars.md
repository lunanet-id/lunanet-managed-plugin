# Experience Doctrine, Pillars and Design Laws Floor

This reference is the working floor for every material Design & Product UIUX decision. Apply it directly; it does not need to be looked up elsewhere before use. Product truth, accessibility, safety, security, privacy, legal and other mandatory constraints still outrank any aesthetic or law-based optimization.

## Experience doctrine

Hold these doctrines in every material decision:

- **One experience language, controlled product expression, controlled evolution.** Products share one cross-product experience language for behavior, interaction and quality without being forced into one visual identity; product expression varies only through the controlled foundation, and the language evolves only through controlled change.
- **Improve through the standard, not around it.** A better idea outside current rules becomes a controlled improvement proposal (see `design-lifecycle-and-freeze.md`); it is never implemented as a local exception by default.
- **Nobody should have to guess.** Designers, engineers and AI must be able to derive the intended experience from controlled records. Where they would have to guess, the gap is a defect to resolve, not a freedom to fill.
- **Preserve known-good.** Accepted, still-valid experience and foundation state is kept and evolved, not recreated.
- **Familiar before novel when outcomes are equivalent.**
- **User need, product truth and workflow truth before screen form.**

Keep principle, normative rule, implementation mapping and acceptance criterion distinguishable. Examples, adjectives, recommendations, old implementations, assumptions and local preferences never silently become controlling rules.

## Five experience pillars

Every material experience jointly expresses five pillars. No single pillar justifies breaking usability, accessibility, product truth or higher authority, and none may be traded away to maximize another.

Depth, light, shadow, gradient, texture, realistic imagery and strong type are legitimate means in every context, used in proportion; the brand's Design System sets how much each context carries. A flat, stiff or template-like result is a defect even when every rule below is met. The pillars and the design laws direct expression; they are never a reason to remove it.

### Super High Modern
A modern experience feels current and refined: it adapts and responds to its context, shows its state, scales through a system and still works the way users already expect.
- Must show: current interaction patterns, responsive recomposition, clear state behavior, refined hierarchy, systematic reuse and purposeful interaction.
- Must not be read as: futurism, a whole-screen cyberpunk style, novelty navigation, trend-chasing, excessive motion or unusual layout used only to look different.

### Super High Premium
Premium is the quality people perceive when precision, depth and craft show in imagery, light, material, typography, spacing, hierarchy, tonal balance, micro-detail, consistency and the quality of interaction.
- Must show: visible depth through elevation, light and layering, quality imagery, disciplined spacing and alignment, polished states, tonal depth, complete responsive and accessibility behavior, refined content and micro-interaction.
- Must not be read as: flat and empty surfaces, muted everything, stacked effects without a consistent light, low information density or heavy animation.

### Super High Professional
A professional experience is one users can understand, predict and trust: it is accurate and dependable, lets them work efficiently and is easy to learn.
- Must show: understandable terminology, stable patterns, visible consequences, reliable hierarchy, accurate state, suitable density, error prevention and recovery.
- Must not be read as: rigid or lifeless visuals, a grey-only palette, bureaucratic friction, excessive confirmation or information dumping.

### Meaningfully Interactive
Meaningful interaction is perceptible before action, responsive during interaction and clear after the state changes.
- Must show: discoverable actionable regions, modality-appropriate hover, focus, pressed and selected behavior, acknowledgement, visible processing or state transition, outcome and recovery.
- Must not be read as: animating everything, motion that competes with the task, hover-only essential controls, or animation density offered as proof of interactivity.

### Visually Informative
Visual information presents the right information at the right hierarchy, context and moment of interaction.
- Must show: clear primary and supporting information, visible state and context, relevant metrics and detail, progressive disclosure, meaningful visual encoding and inspectability where it adds value.
- Must not be read as: showing everything at once, dashboard clutter, decorative charts, color-only meaning, or tooltips as the only carrier of essential information.

### Supporting quality outcomes
The pillars are strengthened by six cross-cutting outcomes: tonally alive; comfortable for sustained use; familiar and predictable; accessible and inclusive; deterministic for AI (rules explicit enough that AI does not improvise); governed rather than improvised.

## Design laws floor

Sixteen design laws form a mandatory floor for material experience scope. They are not a separate rulebook and not a visual template; each law is realized through the foundation, design-system baseline, experience architecture, structural and visual design or interaction and state behavior at the minimum sufficient level for the scope. For each law: intent, where it typically applies, the failure signals that make it a defect, and its boundary. The intents keep their obligation strength: "must" is mandatory when the law applies and "should" is a strong default whose deviation needs an accountable rationale (see the obligation vocabulary in `authority-and-product-truth.md`).

### Proximity
- Intent: spatial distance must support perceived relationship; related elements should be perceptibly closer than unrelated ones when spacing communicates relationship.
- Applies to: forms, dashboards, navigation, toolbars, tables, settings, filters, cards, visualizations.
- Failure signals: ambiguous label-to-control relationship; unrelated items grouped by spacing; required grouping obscured.
- Boundary: related items may be kept apart on purpose when safety, workflow, responsive layout or accessibility calls for it.

### Similarity
- Intent: equivalent semantic roles should use consistent visual and interaction language; materially different meaning or risk must stay distinguishable.
- Applies to: components, actions, statuses, navigation, repeated content, form controls, tables, charts.
- Failure signals: identical treatment predicts different behavior; different risk or meaning becomes hard to perceive.
- Boundary: safety and risk hierarchy and accessibility outrank aesthetic similarity.

### Common Region
- Intent: a container, card or panel should represent a meaningful entity, scope, hierarchy level, workflow stage or interaction context; containers must never exist only as decorative fragmentation.
- Applies to: cards, panels, fieldsets, widgets, grouped controls, dashboards, settings.
- Failure signals: excessive cardization; decorative boxing; boundaries that contradict the real content or interaction scope.
- Boundary: not every group needs a physical boundary.

### Uniform Connectedness
- Intent: lines, connectors and visual sequencing must correspond to a real relationship, dependency or sequence.
- Applies to: steppers, timelines, workflows, topology, dependencies, trees and hierarchies.
- Failure signals: decorative or misleading connectors; false sequence or dependency; a missing connection where the relationship would otherwise be ambiguous.
- Boundary: plain list order needs no visual connection.

### Figure-Ground
- Intent: primary, active, selected and overlay layers must stay distinguishable through tonal, spatial, border, elevation or other non-conflicting cues.
- Applies to: canvas and surfaces, selected regions, modals, drawers, popovers, the active workspace, focus and alerts, every supported theme.
- Failure signals: foreground and background ambiguity; lost active context; weak modal separation; a theme mapping that collapses hierarchy.
- Boundary: when they conflict with figure-ground styling, accessible contrast and the integrity of semantic states win.

### Good Form (Pragnanz)
- Intent: where alternatives meet the same need, the design should prefer the clearest, most stable, recognizable and structurally economical solution.
- Applies to: layout, navigation, component composition, visual metaphor, flows.
- Failure signals: unnecessary structural complexity; novelty without outcome value; superficial simplicity that removes required information or capability.
- Boundary: product and workflow truth and the conservation of complexity (Tesler) outrank superficial simplicity.

### Von Restorff Effect
- Intent: materially important actions, states and information should be intentionally distinguishable, while high emphasis stays scarce enough to keep hierarchy.
- Applies to: the primary action, critical states, selected items, key metrics, warnings, onboarding emphasis.
- Failure signals: competing primary emphasis; highlight inflation; critical states visually equal to routine content; emphasis driven by decoration rather than priority or risk.
- Boundary: safety and critical semantic states may outrank the routine primary action.

### Hick's Law
- Intent: unnecessary simultaneous decision complexity should be reduced through prioritization, grouping, defaults, search, contextual action or progressive disclosure, without deleting required capability.
- Applies to: navigation, menus, action sets, filters, configuration, forms, contextual choices.
- Failure signals: avoidable option overload; undifferentiated action sets; simplification that hides or removes required choices.
- Boundary: product, workflow, regulatory, safety and inherent-complexity constraints decide which complexity must remain.

### Miller's Law
- Intent: avoidable working-memory burden should be reduced through chunking, grouping, labeling, visible context and recognition over recall.
- Applies to: navigation, forms, configuration, multi-step flows, tables, dashboards, context switching.
- Failure signals: the user must remember hidden prior context; folklore item-count limits; chunking that destroys productive density.
- Boundary: never interpret this law as a universal numeric limit on items.

### Fitts's Law
- Intent: frequent or important actions should have target size, reachability and placement appropriate to input modality, frequency and risk.
- Applies to: buttons, touch targets, toolbars, navigation, repeated operational controls.
- Failure signals: tiny high-frequency targets; avoidable travel to frequent controls; enlarged high-risk controls that invite accidental activation.
- Boundary: safety and error prevention outrank speed; no universal control placement is mandated.

### Doherty Threshold
- Intent: every meaningful action must receive timely, perceivable acknowledgement appropriate to the operation; long-running or asynchronous work must expose truthful state or progress so the user is never left uncertain.
- Applies to: click, tap and keyboard actions, save, submit, filter, navigation, background and long-running work.
- Failure signals: the user cannot tell whether an action registered; spinners or progress hide the real state; perceived-speed treatment misrepresents completion.
- Boundary: no folklore latency number is created; truthful state outranks the illusion of speed. Technical latency targets belong to Engineering or product authority.

### Jakob's Law
- Intent: familiar platform, business-context and approved product conventions should be the default when they satisfy the task; unconventional interaction requires material experience justification.
- Applies to: navigation, standard controls, forms, tables, platform gestures, established business workflows.
- Failure signals: novelty navigation; unfamiliar controls without benefit; needless deviation from established expectations.
- Boundary: accessibility, product truth or a materially better controlled outcome may justify a controlled deviation (see familiar before novel below).

### Tesler's Law
- Intent: simplification should reduce total user and system burden, not just visible UI; inherent complexity must never be silently shifted into memory, extra clicks, manual work or hidden operational effort.
- Applies to: operational systems, configuration, enterprise workflows, permissions, data-heavy tools.
- Failure signals: a sparse UI that forces repeated navigation, hides necessary complexity or transfers work to the user.
- Boundary: complexity that belongs to the task may be revealed step by step instead of all at once.

### Aesthetic-Usability Effect
- Intent: visual polish should reinforce trust, comprehension and confidence, while real usability and accessibility remain mandatory.
- Applies to: all visible UI, especially first use, high-trust and decision-heavy experiences.
- Failure signals: polish masking weak usability; dark or muted styling treated as inherently premium; visual review substituted for task and accessibility validation.
- Boundary: usability, accessibility, product truth and sustained-use quality outrank aesthetic optimization.

### Goal Gradient Effect
- Intent: meaningful multi-step or long-running flows should expose truthful current position, progress or remaining effort when this materially improves completion.
- Applies to: onboarding, setup, wizards, approvals, migration, provisioning, checkout, long-running tasks.
- Failure signals: misleading progress; unexplained long flows; decorative progress on trivial tasks.
- Boundary: a short task does not automatically need progress UI; decide from what the task needs and from truthful state, and truthful state outranks motivational presentation.

### Peak-End Rule
- Intent: critical moments and completion or end states should give a clear outcome, closure, next action and recovery proportional to impact.
- Applies to: destructive confirmation, payment results, provisioning, errors, recovery, success and completion, irreversible changes.
- Failure signals: ambiguous completion; missing next step or recovery; generic success or error after a high-impact action; decorative celebration replacing operational clarity.
- Boundary: an accurate ending, clear consequences and a working recovery path matter more than an emotional flourish.

### Resolving and realizing the laws
1. For material design scope, resolve each materially relevant law to one of: APPLIES; CONDITIONALLY APPLIES; NOT APPLICABLE (with rationale); UNKNOWN (requires resolution).
2. A disposition may be inherited from a still-valid approved shared pattern or foundation rule when the inheritance is deterministic and nothing material invalidates it. Routine reuse of a known-good pattern needs no ceremonial law-by-law restatement.
3. Realize the human-factor outcome of every law resolved as APPLIES, and of every law resolved as CONDITIONALLY APPLIES whenever its condition holds in the scope, in the controlled object that owns it (foundation, design-system baseline, experience architecture, structural or visual design, interaction or state behavior) at the minimum sufficient level for the scope. For each such law keep a trace of: the disposition; for CONDITIONALLY APPLIES, the condition and whether it holds; the realization or the inherited pattern or rule; and the evidence, meaning the decision, pattern or rule that satisfies it. A CONDITIONALLY APPLIES disposition recorded without its condition, or with its condition holding but no realization, is a missing realization.
4. Never apply a law as a numeric formula, pseudo-scientific threshold, ornament or reason to remove required capability. Laws never override safety, legal, security, privacy, accessibility or other mandatory constraints, verified product and workflow truth, or explicit authoritative business or technical constraints.
5. An applicable law failure, an unresolved material disposition, or a missing required realization or trace is a Design & Product UIUX conformance defect (REQUIRES REVISION) unless an approved exception covers it.

Law resolution happens inside the existing Profile, Foundation, design-system and experience-architecture objects; it does not create a separate artifact, QA object or lifecycle.

## Contextual constraint resolution

When principles conflict, resolve in this order of consideration: applicable safety, legal, security, accessibility and other mandatory constraints; verified user task and product or workflow truth; familiarity and predictability; cognitive efficiency; interaction efficiency, error and recovery consequences; and only then visual expression within the resolved constraints. This is not a fixed universal ranking: the authority over the disputed subject and the consequence decide. Higher mandatory requirements are never lowered or bypassed by a design rule, and accessibility, legal, safety, security and compliance constraints win over aesthetic optimization when they conflict.

## Usability heuristic assurance

Nielsen-style heuristics may be used as an assurance lens; this is an option, not an obligation. When they are used, they must be traced back to the controlling experience rules. Review, as applicable: visibility of system status; match with the user's real-world mental model; user control and freedom; consistency and standards; error prevention; recognition over recall; flexibility and efficiency; aesthetic restraint; error diagnosis and recovery; help and documentation. Heuristic review must never become a competing rulebook or justify deviating from current rules.

## Familiar before novel

Familiar, established platform, business-context and approved product patterns should be the default when they satisfy the task (a strong default). Never introduce unconventional navigation, interaction, layout, component behavior, visual metaphor or motion merely to look unique, modern, futuristic, premium or innovative.

Before accepting an unconventional solution, establish:
1. the user or task problem it solves;
2. why the familiar approved pattern is materially insufficient;
3. the expected material benefit;
4. discoverability;
5. predictability;
6. accessibility;
7. the sustained-use impact;
8. whether it is a cross-product improvement that must go through the improvement flow.

If the answers are materially insufficient, do not introduce the pattern.
