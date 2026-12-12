# Responsive, Adaptive, Input and Specialized Modes

## Responsive/adaptive model
Design for capability and context, not device labels alone. Consider:
- viewport/container size;
- orientation;
- touch/pointer/keyboard/remote/controller/voice input;
- device performance/capability;
- environment and viewing distance;
- connection quality/offline behavior;
- density and sustained-use needs;
- accessibility preferences.

## Recomposition
Responsive design recomposes the interface; it does not scale the same layout down proportionally. Responsive behavior may change layout, navigation, density, hierarchy, grouping, disclosure and interaction pattern while preserving essential capability and user meaning, considering available and container space, content priority, input modality, orientation, accessibility state and device capability. Essential capability stays available in every supported context unless an approved alternative route exists. Do not merely scale or stack everything.

## Viewport classes
Starting classes in CSS pixels: Compact 320–389; Mobile 390–767; Medium 768–1023; Expanded 1024–1279; Large 1280–1535; Extra Large 1536 and up. They are starting references, not device detection: breakpoints should be content-driven first and device-informed second, and products may add content-driven breakpoints when justified. Use content/task stress points and the current product foundation, and document materially different states and transitions.

Typical adaptation per class:
- Compact: strong prioritization, single column where suitable, compact navigation or drawer, touch-first where applicable, priority data, full-screen interaction for complex tasks, no unintended page-level horizontal overflow.
- Mobile: single column by default, drawer or optional bottom navigation, record list/detail or priority columns, simplified primary visuals, bottom sheet or full-screen dialog by task.
- Medium: one- or two-column compositions, rail or drawer, adaptive density, fewer columns or a detail pane, mixed input where supported.
- Expanded: multi-column workspace where useful, collapsed or expanded navigation by space, fuller tables and visuals, one- or two-column forms.
- Large: full operational workspace, expandable navigation, full data grid where appropriate, stronger keyboard and pointer productivity.
- Extra Large: extended or multi-pane workspace when productive; never enlarge every element just because space exists.
Across all classes, content priority, semantics, accessibility, localization, working-state preservation, feedback and essential capability stay consistent; container-aware components may adapt independently of the viewport class when the actual needs of their container differ.

## Fluid and container-aware layout
Main layouts should use fluid or relative sizing where appropriate; reusable components should adapt to their real container space when that materially helps. Fixed-width main layouts should be avoided unless the product context needs them.

## Responsive forms, tables and charts
- Multi-column forms may become single-column on narrow contexts, keeping logical order, validation, drafts and grouping.
- Data tables adapt on purpose: priority columns, fewer columns, list or record cards, detail panes, or controlled horizontal scroll for genuinely two-dimensional data. Content that overflows the page horizontally without being designed to is a defect, whether the overflow scrolls sideways, is clipped or is hidden.
- Charts adapt legend, labels, axes, annotation, density, zoom/pan and level of detail rather than shrinking.

## Orientation, resize and window changes
Supported products stay usable through orientation change, browser or window resize, split screen, multi-window, fold/unfold and dynamic viewport changes; never assume permanent full-screen use. An adaptive change never silently resets meaningful working state (form drafts, filters, selected record, pagination, tab, modal context, scroll, workflow progress) unless product truth requires it.

## Input modes
Distinguish touch, pointer, keyboard, pen, remote/D-pad and mixed input; never infer the input method from the device label alone. Provide focus/hover/pressed/selected/disabled and modality-specific feedback as applicable. Essential capability stays reachable through the supported modalities appropriate to it: hover is never the only path to essential information or action, and a gesture may accelerate work but needs a non-gesture alternative when the action is essential and an alternative is applicable. Essential functions must not rely on precision pointing.

## Safe area and dynamic viewport
Layouts account for notches and rounded displays, home indicators, browser chrome, on-screen keyboards, dynamic viewport height and foldable safe regions. Essential actions are never clipped or hidden behind system UI.

## Specialized modes
Kiosk, wallboard, network operations display, command center, large-distance and embedded modes may change density, refresh cadence, distance readability, available interaction and multi-pane treatment. They must be explicitly supported by product or foundation authority and are never inferred from screen width alone.

Other examples when applicable:
- compact operations/NOC/admin mode;
- glove/field/industrial mode;
- low-connectivity/offline mode;
- spatial/XR mode;
- reduced-motion mode;
- high-contrast/accessibility adaptations.

Specialized modes require actual product/environment justification, not novelty.
