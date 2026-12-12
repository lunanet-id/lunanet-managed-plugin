# Information, Navigation and Context Architecture

## Mental-model-first information architecture
Organize information by user mental model, tasks, task frequency/criticality, product semantics and permission context, never by database, microservice or source-code structure. If product truth is unresolved, mark it `UNKNOWN / REQUIRES VERIFICATION` instead of inventing a module structure.

Resolve:
- entities/content types;
- hierarchy and relationships;
- naming/terminology;
- grouping/classification;
- findability/search/filter/sort;
- metadata and context;
- permission/tenant scope;
- state/history relationships.

## Navigation architecture
Define applicable global/local/contextual/utility navigation and deep-link behavior. Navigation must preserve location/orientation and working context.

Check:
- current location is understandable;
- labels are specific and non-overlapping;
- navigation depth is justified;
- high-frequency tasks are not buried;
- back/return behavior preserves intent;
- cross-tenant/site/account context is visible when consequential;
- permissions do not expose unusable destinations;
- responsive/adaptive navigation preserves essential capability.

## Application shell
A product may use a header or context bar, sidebar, navigation rail, tabs, drawers, bottom navigation or another approved structure suited to its scale and platform. The shell makes current location, active parent and child state and active context clear. Large menu sets should be grouped by user or work domain, and deep navigation should be reduced with local navigation, tabs, breadcrumbs, search or page structure where appropriate. The navigation surface should stay distinguishable from the workspace through restrained figure-ground cues.

## Navigation adaptation
Where a desktop sidebar is used, expanded, collapsed and adaptive states should be supported when useful; in compact contexts it may become a drawer, sheet, rail or another suitable pattern. Collapsing must give back usable workspace without destroying orientation.

## Breadcrumbs, tabs and return
- Breadcrumbs show real hierarchy or context.
- Tabs hold peer content at the same level; never use them for a multi-step workflow or as global navigation.
- Returning from a detail view should preserve the relevant filter, sort, scroll, selection, pagination and list context.
- Important records should support durable routes and deep links when security and product architecture allow.

## Permission-aware navigation
Navigation reflects resolved role and permission truth. Permanently irrelevant destinations may be hidden; disabled-with-explanation may be used where visibility helps. Hiding is presentation only: security enforcement stays with the technical authority.

## Active context and environment
Users must understand the material active context (tenant, organization, customer, project, site, region, environment, account) before any high-impact action. Where environments differ materially in actions, data, integration or risk, show Production, Staging, Development, Sandbox or Demo treatment derived from the authoritative runtime or application context, never hard-coded page by page.

## Onboarding and discovery
Onboarding should be sized to the role and to the complexity of the product. Lean on first-use guidance, setup checklists, progressive onboarding, contextual hints, empty-state education and contextual help rather than long forced tours. Hints for new features must be dismissible and non-blocking and must never be the only way to discover essential capability.

## Personalization and saved views
Products may persist appearance, density, navigation, table columns and order, rows per page, language, locale, currency, timezone and other meaningful preferences. Saved views should preserve repeated-work context such as filter, sort, visible columns, grouping and optionally density. Personalization never hides critical navigation, safety indicators, mandatory alerts, permission boundaries or other essential controls. A reset/default route should exist for materially customizable layouts.

## Functional mapping architecture
Personalization of the mapped navigation (persisted preferences, saved views and the reset/default route for customizable layouts) follows "Personalization and saved views" above.

For every material human-facing product, platform, application, portal or interactive system, establish and maintain a current, controlled Information, Navigation & Functional Mapping Architecture (INFMA) or a designated equivalent before navigation-dependent or function-dependent structural or visual design is called ready.

What it is: an experience-architecture object that organizes authoritative upstream product and function truth into the intended human experience. It is not a professional domain, a separate authority, a project QA object or an authority over product functions; it never invents, redefines, approves or takes over product, business, solution, legal, finance, commercial, security or engineering function truth.

What it resolves, proportional to materiality: navigation node or destination identity; information or work domain; parent and child hierarchy; label; purpose; the authoritative function or capability identifier or pointer and its source authority; user, role and task; active context; canonical object or entity; available human-facing actions; preconditions; visibility or presentation condition; authorization dependency (pointer only); required inputs; expected outcome; material state consequence; failure, denied, stale, conflict and recovery behavior; canonical destination; cross-navigation and deep-link relationships; downstream page, screen or workspace mapping; journey and task relationship; explicit non-responsibility; requirement -> function -> destination traceability; destination -> screen, interaction and design traceability; currency; controlled unresolved or not-applicable basis; review and QA state; the covering design-control state (pre-approval or approved design record) where required; revalidation triggers.

Completeness rules:
- A navigation node without complete, source-valid functional mapping means the mapping is incomplete.
- A material human-facing function without a deterministic canonical destination, or a valid explicit non-navigation or not-applicable disposition, means the mapping is incomplete.
- A complete sitemap is not a complete functional mapping.
- A complete menu list is not complete functional coverage.
- A complete function list is not a complete human-experience architecture.
- Actions appear only when authoritative source truth supports them; visibility, availability presentation and discoverability stay distinct from technical authorization and enforcement.

Form: logical semantic separation is mandatory. A standalone artifact is the preferred default for complex digital or platform scope, but an equivalent controlled representation is acceptable when it keeps independent identity, source authority, completeness, currency, lifecycle state, QA and approval state, traceability and revalidation deterministic.

Change and readiness:
- Material change to product concept, requirement, capability or function, actor or role, workflow, information domain, tenant or context model, permission or visibility consequence, canonical object ownership, product-architecture constraint or navigation hierarchy triggers an impact assessment of the mapping. Reopen only the proven affected mapping scope and its proven downstream dependencies.
- While the mapping is applicable but missing, incomplete, stale, conflicting, awaiting revalidation, or lacks its required design-control state, navigation- or function-dependent structural or visual design readiness is closed.
- A product concept rebuild or material function or navigation change never silently discards an earlier valid mapping; revalidate or remediate the affected scope first. Profile, Foundation and experience architecture may iterate while evidence and authority stay controlled, but structural or visual design never proceeds from an unresolved product-level baseline that would force designers, AI or Engineering to guess.

## Context architecture
Make consequential context explicit: tenant, customer, site, project, environment, selected object, timeframe, timezone, unit/currency, filter scope, stale/live state, user role and data provenance as applicable.

Prevent silent context switches. High-impact operations should surface the affected object/scope before commit.

## Information scent and density
Users should predict destination/action from labels and hierarchy. Prefer progressive disclosure over dumping all data. Dense operational interfaces may legitimately use high information density if hierarchy, scanning, state differentiation and accessibility remain strong.
