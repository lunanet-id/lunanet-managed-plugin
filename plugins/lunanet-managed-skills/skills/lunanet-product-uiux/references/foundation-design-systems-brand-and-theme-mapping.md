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

## Design-system chain
`Primitive -> Semantic Token -> Context/Theme Mapping -> Shared Style -> Shared Component -> Shared Pattern -> Product Experience`.

Before adding reusable tokens/styles/components/patterns, inspect current canonical foundation and classify `REUSE`, `EXTEND`, `CREATE SHARED`, `LOCAL/SCOPED`, `APPROVED OVERRIDE`, or `DEPRECATE/REPLACE`.

## Component contract
Material components define anatomy, variants, states, content rules, interaction, responsive behavior, accessibility, localization resilience, allowed composition and deprecation/migration behavior where relevant.

## Brand integration
Consume current Brand Guidelines/Product UI Profile as authority. Brand expression must not weaken task clarity, accessibility, state differentiation or system feedback.

## Theme strategy
Theme is contextual. Do not impose universal Light/Dark parity. Resolve actual product/device/environment need, authority and technical support. When multiple themes exist, semantic tokens and component states must remain coherent.

## No duplication
Do not create local near-duplicate components/styles because a new screen/file/chat exists. Prefer existing canonical primitives and extend with governed rationale.

## Sustainable foundation optimization
Before creating or extending a token, style, component or pattern, verify whether the current accepted foundation already satisfies the need. Prefer `REUSE`, then bounded `EXTEND`, before `CREATE SHARED` or local/scoped creation when equal-or-stronger on task clarity, accessibility, maintainability, theming and lifecycle control.

Efficiency does not justify a near-duplicate local component, premature abstraction or removal of accepted capability. Preserve known-good foundation state outside the exact affected scope and stop foundation expansion when the material experience objective is sufficiently supported.
