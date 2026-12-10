# Authority, Applicability and Product Truth

## Authority resolution
For material LUNANET work, bind current Master Context first, then resolve materially applicable Design & Product UIUX, product/project, brand, AI/image, security/privacy and other authoritative sources. Do not hardcode mutable versions in the Skill.

Classify inputs as:
- controlling authority;
- approved/frozen baseline;
- accepted decision;
- current actual-state evidence;
- supporting evidence;
- user decision/authorization;
- unknown/conflicting.

A reference, screenshot, implementation or provider state does not become authority merely because it exists.

## Authority classes and subject-based conflicts
- Cross-product experience rules control the shared experience requirements.
- Brand authority controls brand identity, approved assets, palette, typography identity, imagery and brand expression.
- Product or project authority controls product truth: users and roles, business rules, workflows, permissions, domain terminology and product requirements.
- The Product UI Profile specializes applicability, specialization and routing for one product; it is not a separate experience authority and never weakens a cross-product mandatory rule.
- The Product UI Foundation controls resolved product-level tokens, styles, components, patterns and implementation mappings.
- Engineering authority controls technical implementation and runtime; legal, security, privacy and other specialist authorities control their own subjects.
- Accessibility authoring practices and platform interface guidelines may serve as implementation references where applicable; they never supersede current LUNANET authority or the controlling accessibility baseline.
A "one document always wins" rule is prohibited. Resolve a conflict by subject: find the authority that controls the disputed subject, then apply any higher mandatory floor and the explicit exception route where needed.

The division of authority and the precedence of higher mandatory requirements (law, regulation, licence conditions, certified management-system obligations, safety, security and privacy) are set by the authority itself, not by this Skill. When such a requirement is material, resolve it through the current authority model and never read a design rule as lowering or bypassing it. When a design decision conflicts with it, or the conflict cannot be resolved from the controlling sources, hold the affected work, refer the conflict to the owner of the disputed subject and continue only unaffected work.

## Obligation vocabulary
- MUST / MUST NOT: mandatory when applicable; failure is non-conformance unless a valid approved exception exists.
- SHOULD / SHOULD NOT: strong default; deviation needs accountable rationale and never weakens a higher mandatory requirement.
- MAY: permitted option, not a default obligation.
- APPROVED EXCEPTION: documented, risk-aware, authorized deviation within a bounded scope.
- UNKNOWN / REQUIRES VERIFICATION: material truth or authority is insufficient; assuming is prohibited.
- USER DECISION REQUIRED: a material experience or rule choice needs an authorized human decision.
- IMPROVEMENT CANDIDATE: a proposed cross-product improvement outside current rules; it may be analyzed but never silently implemented as a local rule.

## Applicability outcomes
Before applying a material rule, resolve applicability proportionally from: materiality; new versus existing state; product or platform context; supported viewport, container, device and input modality; user, task and risk consequence; frequency, duration and intensity of use; accessibility and localization context; whether controlling product or technical truth is known. The outcome is exactly one of APPLIES, CONDITIONALLY APPLIES, NOT APPLICABLE (with rationale) or UNKNOWN / REQUIRES VERIFICATION. UNKNOWN never becomes assumed design authority.

## Applicability
Design & Product UIUX enters when intended human experience, information/navigation, interaction/state, design foundation/system, responsive/adaptive behavior, accessibility, content/trust, user-facing AI/automation, editable design control or design QA is materially involved.

Applicability follows the material human-system experience consequence, not the service line, artifact, technology or "platform" label of the work. Applied proportionally, it covers web applications, SaaS, customer portals, mobile, tablet and PWA/hybrid applications, ERP/CRM, operations/NOC and monitoring interfaces, IoT/admin interfaces, analytics, dashboards, internal applications and other interactive digital interfaces; specialized display modes stay in scope as presentation modes, not breakpoints.

Do not over-trigger for pure target-solution HLD, code/runtime implementation, Project Controls, financial/legal/commercial decisions, formal document production or non-interactive artwork that has no material visual-communication, product, experience, information, brand or accessibility objective within this Skill.

## Product truth model
Resolve enough truth to avoid invention:
- outcome/purpose;
- users/roles/permissions;
- capabilities/modules;
- journeys/tasks;
- tenant/account/site/project/environment;
- business rules/approval/high-impact actions;
- data/entities/integrations;
- security/privacy presentation requirements;
- audit/history/activity;
- notifications/async/realtime/offline/degraded behavior;
- device/input/environment constraints;
- terminology/localization/timezone/units/currency;
- product/brand identity.

Missing material truth is `UNKNOWN / REQUIRES VERIFICATION` or `USER DECISION REQUIRED`.

## Decision authority
A Design & Product UIUX recommendation may establish design rationale but cannot create another profession's business, technical, legal, finance, procurement or commercial truth. Return the exact gap/impact.

## Continuation
Reuse still-valid authority and accepted design evidence. New chat/session/commit/handover does not invalidate it. Re-resolve only when freshness or current-state dependency requires it.

## Terms
- Active context: the material working context in force, such as tenant, customer, project, site, region, environment or account.
- Adaptive layout: layout that changes composition, hierarchy, density or interaction with available space, content, modality, accessibility state and capability; never proportional shrinking.
- Approved exception: an authorized, documented deviation from an applicable mandatory rule within a bounded scope.
- Canonical design routing: the durable mapping to the designated provider, workspace or team, canonical project or container, stable IDs, master design file or key and design-register pointer.
- Component contract: the controlled definition of a component's purpose, anatomy, variants, states, behavior, accessibility, responsive behavior, content, data and lifecycle.
- Data grid: an interactive tabular data experience with sort, filter, selection, resize, pin or bulk action according to need.
- Design Freeze: the explicit state that locks the current approved visual intent as the implementation reference until an approved revision or material invalidation.
- Design record: the durable record of approved structural layout, interaction and decision contract, approval state and pointers to editable artifacts.
- Design-system drift: local duplication or conflict of tokens, styles, components, variants, states or behavior against the approved shared foundation.
- Editable design artifact: the canonical native editable design on the designated collaborative provider.
- Improvement candidate: a proposed cross-product improvement outside current rules; analysis is allowed, silent local implementation is not.
- Input modality: touch, pointer, keyboard, pen, remote or D-pad, or mixed input.
- Interaction priority: the need to interrupt or claim attention (Passive, Informative, Important, Urgent, Blocking).
- Localization resource: a controlled, keyed source of user-facing localized strings.
- Non-project workspace: a durable control location for material non-project experience work; not a project root.
- Partial success: some items or operations succeeded and others failed; distinct from all-success and all-failed.
- Product UI Profile: the controlled product-level applicability, specialization and routing record that applies the cross-product rules to authoritative product, user, task and context truth; independently resolvable for scope, source authority, currency, specialization decisions, foundation reference, design routing, exception state and QA and acceptance relationship; not a separate authority and not a replacement for the Foundation.
- Product UI Foundation: the controlled product-level source (or equivalent set) defining experience character, semantic design mapping, the shared design system and implementation-ready behavior.
- Promotion: the controlled move from non-project work into governed project treatment that adopts and reconciles still-valid evidence instead of recreating it.
- Semantic severity: outcome or status meaning (Success, Information, Warning, Error, Critical).
- Semantic token: a token that carries experience meaning rather than a raw visual value.
- Shared component: an approved reusable component with a controlled visual and behavioral contract.
- Shared style: a reusable presentation abstraction that consumes approved tokens and never becomes a competing token source.
- Supported-theme strategy: the explicit product decision on which themes are supported and how semantic mapping and parity are controlled.
- Working context: filters, sort, selection, tab, scroll, form progress, entity, route or active workspace.
- Working state: meaningful interaction state to preserve when safe during resize, navigation, reauthentication or adaptive change.
