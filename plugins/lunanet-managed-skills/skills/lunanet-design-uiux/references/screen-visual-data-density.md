# Screen, Visual Information, Data and Density

## Screen architecture
A screen/view should express user goal, context, information hierarchy, available actions, system state and next-step logic. Avoid composing screens as arbitrary widget collections.

## Page anatomy
A common starting composition: active context or breadcrumb -> page title with primary action -> supporting description and secondary actions -> key information, metric or visual -> primary workspace -> detail (data, form, timeline, table) -> contextual help or detail. It is a starting pattern, not a mandatory template; product and task truth decide the composition.

## Attention and action hierarchy
Every screen establishes a clear information and action hierarchy and avoids equal high emphasis on unrelated elements. An attention budget and a complexity budget should be used so that competing primary buttons, strong alerts, animated visuals, oversized metrics, strong badges and highlights do not all demand attention at once.

## Visual hierarchy
Use hierarchy to distinguish:
- page/view identity;
- scope/context;
- primary decision/action;
- critical state/alert;
- supporting information;
- secondary controls;
- help/explanation.

Premium/modern quality comes from clarity, proportion, rhythm, depth, light, imagery, typography, spacing and coherent motion. Effects support the content and never crowd it.

## Productive density
Use available space where it improves productivity, and constrain width where excessive width hurts comprehension. Dense operational products may be compact while hierarchy and accessibility stay strong. Sparse "clean" layouts that hide required information or force extra navigation do not conform. Whitespace and minimalism are not quality outcomes in themselves: they must not starve the user of information, hide useful task, state, context or action information, force avoidable navigation, or leave operational workspace unused where more visible information would help without clutter. Comfortable is not sparse.

## Density modes
Operational tools may require compact/high-density modes; consumer/occasional tasks may require more guided spacing. Density is contextual, not a universal visual preference.

## Data experience
For tables/charts/telemetry/dashboards resolve:
- decision/question the data supports;
- authoritative metric definition;
- units/timezone/time window;
- live/stale/estimated status;
- comparison/baseline;
- filtering/sorting/grouping;
- drill-down and provenance;
- missing/partial/anomalous data;
- accessible non-color meaning.

Do not invent metric semantics. Route definition gaps to the data/product owner.

Numbers that change in place or stand in a column, such as prices, timers and table values, use digits of equal width, so that they align and do not shift.

## Search layers
Distinguish global search across modules and entities, local search within the current view or dataset, lookup or autocomplete for selecting an entity, and optional command or search layers for power users. A command layer is never the only route to essential capability.

## Search results and zero results
Results should give enough context to choose correctly (entity type, identifier, secondary label, status, location). A zero-result state names the condition and offers recovery: another term, removing filters, another identifier, or a create action when allowed.

## Filters
- Layer filters as quick, standard and advanced by complexity.
- Active filters stay visible (chips, tags, a summary or equivalent); clear-by-category and clear-all should be available when useful.
- Heavy or expensive queries may need an explicit Apply/Search; lightweight filters may update directly.
- Filter and navigation state should be preserved while the working context stays the same.
- On narrow contexts a desktop filter sidebar should become a sheet, pane or full-screen filter experience rather than shrinking.

## Choosing a visualization
Choose the representation from the user's question and decision: metric, trend, comparison, distribution, capacity, location, relationship, process, alert or exception, or inspectable raw detail. Charts never exist to fill space, and repeating one fact across several visual types without decision value does not conform. Choose visual encoding based on the analytical task. Provide labels/tooltips/table alternatives where material. Avoid decorative charts that obscure exact operational decisions.

## Interactive visualization
- Visuals may offer focus details, selection, filtering, drill-down, timeframe, comparison, zoom/pan, series toggles and cross-highlighting when these improve understanding.
- Forecast or predicted values are visually distinct from historical or actual values.
- Real-time data shows its freshness (Live, Delayed, Stale, Disconnected).
- Essential insight that is only visually perceivable gets an equivalent accessible non-visual representation when needed (`accessibility-human-factors.md`).

## Data grid contract
Material data grids may include sorting and multi-sort, filtering and search, column resize, visibility, reorder and pinning, pagination or controlled loading, bulk selection and actions, sticky headers, row detail or expansion, export, and loading, empty and error states, according to need. Do not apply interactive grid semantics (ARIA grid) to a plain table unless the interaction model genuinely needs them.

## Pagination and large datasets
- Starting rows-per-page options: 10 / 20 / 50 / 100, adjusted to measured dataset, rendering and API context; "All" only for safe datasets.
- Large datasets should use server-side pagination, filtering, sorting and search when client-only processing would make results semantically incomplete or operationally unsafe.
- Selection of the current page and of all matching records are clearly distinguished.

## Responsive data presentation
On narrow contexts tables may become priority-column views, list or record cards, detail screens, or controlled horizontal scroll when two-dimensional structure is essential. Never force large desktop grids into unreadable mobile layouts. Prioritize/recompose information; do not simply shrink. Define overflow, column priority, detail views, sticky context and touch/keyboard effects as applicable.

## Non-interactive visual communication method

Within the governed Visual Communication responsibility, translate an authorized brief and owner-qualified content into a medium-specific visual hierarchy. Check typography, reading order, density, contrast, non-color meaning, brand fidelity and exact numeric/label correspondence to source. Inspect the output at its intended size and medium, including applicable print/display constraints. For LUNANET work, look at the rendered result and run the check in `creative-marketing.md` of the LUNANET Design System; a flat, stiff or template-like result is REQUIRES REVISION even when every brand token is correct. Use approved assets and distinguish an illustrative mockup from factual evidence. AI-generated designs and images need no design-licence check. Provide editable design intent and production requirements to Document & Operations; Commercial retains message/claim substance and Legal retains rights/claim conditions. This method does not override an unresolved scope exclusion.
