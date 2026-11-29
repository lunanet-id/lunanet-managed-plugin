# Information, Navigation and Context Architecture

## Information architecture
Organize information by user mental model, task frequency/criticality, product semantics and permission context—not by backend object structure alone.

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

## Context architecture
Make consequential context explicit: tenant, customer, site, project, environment, selected object, timeframe, timezone, unit/currency, filter scope, stale/live state, user role and data provenance as applicable.

Prevent silent context switches. High-impact operations should surface the affected object/scope before commit.

## Information scent and density
Users should predict destination/action from labels and hierarchy. Prefer progressive disclosure over dumping all data. Dense operational interfaces may legitimately use high information density if hierarchy, scanning, state differentiation and accessibility remain strong.
