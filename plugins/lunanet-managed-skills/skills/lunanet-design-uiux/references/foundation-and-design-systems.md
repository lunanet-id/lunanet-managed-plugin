# Foundation, Design Systems, Brand and Theme Mapping

## Foundation modes
- FOUNDATION BOOTSTRAP: no reliable foundation exists.
- FOUNDATION RECOVERY / AS-BUILT RECONCILIATION: implementation exists but authoritative foundation is missing/incomplete/unreliable.
- EXPLICIT NEW FOUNDATION / REDESIGN: authorized replacement/reset.
- EXISTING FOUNDATION EVOLUTION: preserve accepted foundation and change only affected scope.

## Recovery classification
Use where applicable:
- PRESERVE CURRENT / KNOWN-GOOD
- PRODUCT-DERIVED KEEP
- GLOBAL-CONFORMING KEEP
- RECONCILE
- LEGACY / OBSOLETE
- LOCAL OVERRIDE
- DESIGN DEBT
- USER DECISION REQUIRED
- UNKNOWN / REQUIRES VERIFICATION

## Product profile and foundation
Two product-level records sit under the cross-product experience rules. Keep them logically separate; one physical record or an equivalent set of controlled records may hold both if source of truth stays deterministic. Each semantic role has exactly one source of truth.

**Product UI Profile** (or a formally designated equivalent) specializes the cross-product rules for one product, platform or interactive experience using authoritative product, user, task and context truth. It is discoverable and auditable and identifies, proportionally: experience scope; users, roles, tasks and contexts; product-specific journey, navigation, workflow, interaction and state specialization; experience identity and principles; the design-laws disposition and any product specialization that does not weaken the floor; supported-theme scope (Light, Dark or both); accessibility and localization context; user-facing AI or automation; the applicable foundation; canonical design routing; exception routing; the design lifecycle; the QA and design-vs-actual relationship; revalidation triggers; acceptance boundaries. A Profile may be stricter, never weaker: it cannot override or silently bypass a cross-product mandatory rule. A need that cannot conform goes through an approved exception or the improvement flow; it never creates a shadow local rulebook.

**Product UI Foundation** (or equivalent) must be resolved at the minimum sufficient depth before design or implementation that depends on product-level experience decisions, so that nobody guesses the product experience. As applicable it covers: experience character; application shell, navigation and context treatment; layout, hierarchy and density; how the design laws are realized and inherited; supported-theme strategy and semantic color mapping (complete Light and Dark mapping when both are supported); typography; interaction language, states, overlays and motion; responsive, adaptive and input modality; accessibility; localization and content resources and formatting; feedback, loading, error and recovery; data, table and visualization conventions; the shared token, style, component and pattern architecture; design-to-code continuity.

## Brand boundary
The cross-product experience rules control semantic roles and experience outcomes, not one brand identity. The applicable brand authority controls palette, typography identity, logo, imagery and brand expression. Map product identity into the foundation without weakening accessibility, semantic state integrity, hierarchy, usability or sustained use. Never hard-code one corporate color, font or logo as a universal product default. Brand percentages or visual ratios in the applicable brand authority (for LUNANET work, the LUNANET Design System) express brand intent unless explicitly adopted as an application requirement.

## Color role architecture
Use role-based color families (or an approved equivalent): neutral, background, surface, text, structural, brand, action, status, focus and data.

Color chain: cross-product color architecture -> brand authority -> approved product mapping -> semantic tokens -> theme mapping -> component/pattern -> screen/visualization.

Doctrines:
- A neutral foundation must not produce neutral monotony. Neutral gives breathing room, tonal variation gives depth, brand color gives identity, accent gives attention, semantic color gives meaning.
- Neutral is not grey everywhere.
- Controlled color is not suppressed color.
- Controlled contrast is not low contrast.
- Premium is not muted everything.
- The brand accent is not the error status color.
- Meaning never depends on color alone.

## Supported-theme strategy
Theme support follows product and platform need; no product is required to offer both Light and Dark. Once authoritative product requirements, the Profile, the Foundation or another valid product authority establishes both Light and Dark as supported, both become mandatory design scope for the affected product: design, materialize, validate and preserve them as one controlled dual-theme experience before the scope is called design-complete, approval-ready or Freeze-ready. Single-theme design is INCOMPLETE for dual-theme scope unless an approved exception covers it.

When several themes are implemented:
- each must keep functional and accessibility parity;
- component states, data visualizations, overlays, loading, error and focus states and semantic mappings must stay complete;
- semantic roles, information and action hierarchy, state meaning and critical emphasis must mean the same in every theme;
- switching theme should preserve working context and preference where appropriate;
- Dark must never be produced by automatic inversion or default to flat black;
- Light must never create harsh brightness or weak figure-ground hierarchy.

The Foundation records the supported-theme strategy and its rationale. With Light and Dark both supported, the Foundation and design-system baseline hold controlled Light and Dark semantic mappings through the shared token, style, component and pattern architecture. This does not mean two design systems or duplicated frames: provider-native variables or modes may establish parity when the result stays deterministically inspectable.

## Tonal hierarchy
Canvas, structural surface, raised surface, interactive surface, hover and selected states and overlay layers should be distinguishable through controlled luminance, border, elevation, spacing or equivalent cues. Near-black or pure white may be used when justified; neither is a universal default.

## Typography
Typography stays readable, information-efficient, scalable and consistent with the approved brand and product mapping. Heroes, covers and campaign headlines may use a larger, proportionate scale and an alternative face within the brand's type character (for LUNANET work, Inter-style sans-serif only); working interfaces never use oversized type or tiny body text as a shortcut to hierarchy. Long-reading content should target a comfortable line length. Text scaling and localization expansion must work without loss of content or function. Starting values are in starting defaults below; they are guidance, not universal tokens.

## Spacing, radius, border and elevation
Use the spacing, radius, border and elevation system of the product foundation; a 4 px-derived spacing scale may be used as a starting baseline where suitable. Exact radius, border and elevation values belong to the foundation unless a universal accessibility or behavior requirement applies. Elevation, shadow and gradient give surfaces depth and express hierarchy and interaction; keep one light direction and the same elevation for elements of the same level. Borders alone do not replace depth.

Align an asymmetric icon optically, not only by its bounding box, and check it at the size used. For a box inside a box, choose inner and outer corner values from the applicable Design System so that the curves run parallel across the gap.

## Density and sustained use
Density is proportional to the task, information need, input modality and expected duration of use; Comfortable and Compact modes may be offered when useful. Sustained-use exposure should be classified proportionally as HIGH, MODERATE or TRANSACTIONAL/SHORT; for sustained interfaces, review visual, cognitive, interaction, information and motion fatigue. Comfortable is not sparse: use productive density. Calm enough to sustain, alive enough to guide.

## Design-system chain
`Primitive -> Semantic Token -> Context/Theme Mapping -> Shared Style -> Shared Component -> Shared Pattern -> Product Experience`.

A lower-level equivalent may omit a physical layer when semantic roles stay explicit and auditable. Do not keep two sources of truth that compete for the same role.

Before adding reusable tokens/styles/components/patterns, inspect current canonical foundation and classify `REUSE`, `EXTEND`, `CREATE SHARED`, `LOCAL-SCOPED`, `APPROVED OVERRIDE`, or `DEPRECATE-REPLACE`.

## Tokens
Reusable visual, interaction, layout, responsive, theme and semantic values use approved shared variables or tokens whenever an applicable token exists. Token categories, as applicable: color, typography, spacing, size, radius, border, elevation, motion, opacity, control size, icon size, focus, navigation, semantic state, data visualization, responsive/container, density, layer (z-axis). Hard-coded duplicates of an existing approved token are prohibited; runtime geometry, algorithmic position, SVG or canvas calculation, third-party constraints and genuinely non-design-system values may stay local when appropriate.

## Shared styles
Shared styles may abstract typography, color treatment, effects and elevation, surfaces, layout grids and spacing composition. They consume approved tokens and never become a competing token source. A screen or module never forks an equivalent local style just because the file, module, feature or chat is new.

## Shared components and reuse
Reuse approved shared components before creating an equivalent local one. When the difference is size, density, status, emphasis or another valid variant, configure or extend the approved component instead of duplicating it. A product-specific component may exist for a domain need, but it still consumes the shared theme, token, typography, spacing, focus, responsive, accessibility and state foundations.

## Component contract
Every material reusable component defines, proportionally:
- Purpose: when to use and not use it, and the problem it solves.
- Anatomy: regions, slots, required and optional parts, hierarchy.
- Variants and sizes: approved variants, size scale and constraints.
- States: every relevant state among default, hover, focus, pressed, active, selected, expanded/collapsed, filled, loading, disabled, read-only, error, success and empty.
- Behavior: events, timing, open/close, commit/revert, persistence, recovery.
- Interaction: pointer, touch, keyboard and gesture behavior and action hierarchy.
- Content and localization: naming, labels, helper, empty and error copy, terminology, resource keys, text expansion, locale-sensitive content, right-to-left readiness where applicable.
- Accessibility and focus: semantics, accessible name, role/state/value, announcements, contrast, target size, assistive-technology expectations; initial focus, traversal, containment, visibility, restoration; component-specific keys and shortcuts.
- Pointer and touch: hover, pressed and target behavior, discoverability without hover, target area, gesture alternatives, one-hand and on-screen keyboard considerations.
- Responsive, theme and density: behavior across supported viewport and container contexts, theme mapping and parity, compact/comfortable behavior and its readability and touch limits.
- Motion and layer: purpose of motion, tokenized timing, reduced-motion behavior, semantic layer and elevation.
- Loading, empty, error and permission: local processing, skeleton, spinner or progress, duplicate-action prevention; first-use and zero-result states with recovery; error presentation, input preservation, announcement; hidden, disabled, read-only and request-access behavior.
- Data and formatting: number, date, time, currency and unit formatting, freshness, sort, filter and selection where applicable.
- Performance: rendering and data-loading constraints that matter to the experience.
- Do/Don't: misuse and anti-patterns.
- Lifecycle: version, deprecation, replacement, migration and backward compatibility.

## Design-to-code alignment
Design variables and components and the production implementation should keep traceable semantic relationships. Technical names may differ, but meaning, ownership and source of truth must stay clear. Theme mapping, density, responsive class, state and variants never have contradictory parallel sources between design and code.

## Lifecycle and drift
A material change to a shared token, style, component or pattern considers affected consumers, supported themes, responsive, container and density behavior, accessibility, localization, design-to-code mapping, visual regression, backward compatibility, rollout, deprecation and migration. Persistent duplicate variants (old/new, v1/v2, local clones) without a migration plan are avoidable design-system drift and are not allowed.

## Reuse before screen work
Before material design or implementation, resolve the applicable cross-product rules, the Profile, the Foundation, shared tokens, approved components and patterns, the application shell and navigation, theme mapping, localization and content resources and the active-context presentation. Reuse still-valid accepted evidence; do not re-audit a known-good foundation at every gate unless something materially invalidates it.

## Design system baseline
When material scope uses a collaborative editable-design provider and the Foundation relies on reusable design-system behavior, materialize the current cross-product rules together with the exact current Profile and Foundation into one canonical, provider-native design-system baseline before dependent screen or structural-visual design, or visible-implementation readiness, is represented as ready.

What it is and is not: the baseline is the reusable provider-native realization of current foundation truth. It is not a second foundation, a separate experience authority, a new professional domain, a new project QA object, an implementation authorization, or a substitute for the functional mapping architecture, the remaining experience architecture, scope-specific design approval or Design Freeze.

Content, proportional to applicability: shared tokens; typography; shared styles; reusable components and their relevant states; shared patterns; spacing, size, radius, border, elevation, density, layer and motion semantics; application-shell primitives; header and context structures; navigation primitives and adaptation; search, filter and action patterns; form and input patterns; data, table and visualization patterns; overlays; feedback, status, loading, empty, error and recovery patterns; responsive, adaptive and input-mode behavior; accessibility and focus behavior; localization and content resources; design-laws realization, inheritance and traceability; supported-theme mappings (controlled Light and Dark when both are supported); design-to-code mappings. Authentication and entry, footer, tenant or storefront patterns and other specialized surfaces are included only when product truth and the Profile or Foundation establish them.

Boundaries:
- The baseline consumes product, business, solution, security, legal, finance, commercial and engineering truth only within their ownership; it never invents capability, role, permission, workflow, business rule, authentication mechanism, exact menu hierarchy, domain semantics or technical enforcement.
- Exact menu, destination and function structure stays with the functional mapping architecture (`information-navigation.md`); exact page, workspace and flow composition stays with scope-specific design.
- If forming the baseline reveals a missing, conflicting or insufficient product-level rule that faithful reuse or bounded foundation-consistent detailing cannot resolve, classify a Foundation Impact and return only the affected foundation scope plus proven dependencies to the lifecycle. The baseline never silently becomes the source of a new product rule.
- Reuse accepted canonical variables, styles, components and patterns; never create equivalent local or parallel sources because a new screen, work item, file, phase, model, tool or chat exists.
- Keep currency, canonical provider and file identity and consumer relationships traceable. A Profile or Foundation change reopens only the affected baseline scope and its proven dependent design scope.

Readiness evidence:
- Evidence must show reusable rule completeness; a screenshot or isolated example screen does not prove it.
- Placeholder labels and content are fine for exploratory or low-fidelity work but never satisfy approval-grade readiness when they leave material product, navigation, information, action, state or workflow meaning to guesswork.
- With Light and Dark both supported, readiness needs inspectable dual-theme semantic mapping and material component and pattern parity; duplicate manual frames are not required when provider modes, variables and representative states give deterministic evidence.
- Baseline readiness does not require complete design or Freeze of unrelated future pages, workspaces or flows before product realization may proceed; exact visible implementation still depends on the scope-specific design-control state (`design-lifecycle-and-freeze.md`).

## Brand integration
Consume the current applicable brand authority (for LUNANET work, the LUNANET Design System; for a customer or product with its own brand authority, that authority) and the Product UI Profile as authority. Brand expression must not weaken task clarity, accessibility, state differentiation or system feedback.

## No duplication
Do not create local near-duplicate components/styles because a new screen/file/chat exists, or because another user or another AI made the existing one. Look first in the applicable design system and product library, then in the code of the Project. A component that exists only in code is reconciled with the design source, not drawn again as a new one. Prefer existing canonical primitives and extend with governed rationale.

## Starting defaults
Recommended starting points, not universal hard-coded values unless another rule makes them mandatory:
- Theme: contextual; no universal Light and Dark requirement, but once both are supported both are mandatory scope with parity.
- Typography ramp: 12 / 13 / 14 / 16 / 18 / 20 / 24 / 28 px; body commonly 14–16 px; table and metadata commonly 12–14 px.
- Long-reading line length: about 45–80 characters per line for Latin-script text, set in characters and not as a container width in px; adjust for typeface, script and language.
- Spacing scale: 4 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 48 / 64.
- Density: Comfortable and/or Compact by product context; density changes spacing and height more than typography.
- Viewport classes, touch targets and table rows: see `responsive-adaptive-input.md`, `accessibility-human-factors.md` and `screen-visual-data-density.md`.
- Interaction: immediate acknowledgement, clear state, outcome and recovery.
- Async lifecycle (recommended default): Requested -> Queued -> Processing -> Completed | Completed with Issues/Partial | Failed | Cancelled.
- Localization: treat language, locale, currency and timezone as four separate contexts; store numbers and time canonically and format them in context.
- Specialized presentation modes (kiosk, wallboard, network operations display, command center, large-distance, embedded) are explicitly supported modes, not width breakpoints.

## Visual communication method
Set the expression level from the context first: for LUNANET work, the visual-language section of the LUNANET Design System README, and `creative-marketing.md` for greetings, social media, advertising, posters, promotional flyers, banners and campaigns. A uniform card grid as the default layout is a defect, as are vector shapes delivered in place of the photo or artwork the concept needs. The image style follows the Imagery section of that README. The result has depth and credible light, and still satisfies the design principles and the design laws (`experience-laws-and-pillars.md`).

For non-interactive visual communication, apply the same foundation: brief and owner-qualified content first, then information hierarchy, composition, typography, color, imagery, iconography and diagram treatment, followed by accessibility and brand review and a production specification (see `screen-visual-data-density.md`). For screen output the production specification states asset resolution or density and the crop or art direction for each supported viewport class; responsive image delivery and the asset pipeline are an `ENGINEERING IMPACT`.
