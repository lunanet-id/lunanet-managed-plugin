# Accessibility, Inclusive Design and Human Factors

Accessibility is first-class Design & Product UIUX responsibility within experience/design ownership. Apply the current authoritative accessibility baseline; target **WCAG 2.2 AA where applicable**.

## Baseline
Applicable web products meet WCAG 2.2 Level AA as the minimum unless a higher requirement applies. Core expectations, as applicable:
- text contrast at least 4.5:1 for normal and 3:1 for large text; essential non-text UI contrast at least 3:1;
- 200% text resize without loss of content or function;
- reflow at a 320 CSS px equivalent, except essential two-dimensional content;
- visible focus that is never obscured by sticky or overlay content;
- the WCAG 2.2 target-size criterion with its exceptions; where touch is expected, internal targets should generally target about 44x44 platform-equivalent units;
- meaning that does not depend on color;
- reduced-motion support;
- non-drag and non-gesture alternatives where required;
- accessible authentication per the applicable criterion;
- programmatically available status;
- orientation resilience;
- semantic structure and assistive-technology compatibility.

## Core lenses
- semantic structure and meaningful reading/order;
- keyboard operability and visible focus;
- pointer/touch target size and spacing;
- contrast and non-color meaning;
- text resize/reflow/zoom resilience;
- labels, instructions and validation;
- accessible status/error/live updates;
- modal/overlay focus and dismissal behavior;
- non-gesture alternatives;
- Reduced Motion / motion safety;
- screen-reader/assistive-tech expectations;
- accessible charts/data alternatives;
- media captions/transcripts where applicable;
- cognitive load, predictability and error prevention.

## Semantic structure and focus
Landmarks, heading hierarchy, accessible name, role, state and value are programmatically determinable where applicable. Focus order is logical. Bypass or skip mechanisms exist where needed to avoid repetitive navigation. True modals contain focus, make the background inert and restore focus safely after closing.

## Text spacing, reflow and expansion
Responsive and adaptive layouts stay usable under browser zoom, text scaling, user-defined text spacing, localization expansion, orientation change, split screen and supported resizing. Essential function is never hidden just to make a layout fit.

## Accessible interaction
Critical functionality never depends only on hover, color, gesture or inaccessible custom semantics. Content shown on hover or focus follows the persistence and dismissal requirements. Keyboard, pointer and touch keep equivalent task capability wherever each modality is supported.

## Programmatic status
Material status changes (saving and saved, result counts, upload complete, connection lost and restored, sync failed, partial success) are exposed to assistive technology where applicable. An ordinary toast never moves focus aggressively.

## Accessible data and charts
Charts and visuals have readable labels, sufficient contrast, non-color differentiation, meaningful accessible names or summaries and keyboard or non-visual alternatives where needed to keep essential meaning.

## Multilingual accessibility
Accessible names, validation and status announcements, alternative text and other accessibility content follow the active language when the product supports several languages; document, page and content language metadata should be correct.

## Human factors
Consider sustained-use fatigue, scanning, repeated operations, time pressure, alarm load, attention switching, confirmation fatigue, interruption/resume, memory burden and physical/environmental constraints.

## Inclusive research
Do not infer accessibility solely from automated checks. Material experiences may require expert review, assistive-technology evaluation or representative user validation based on risk.

## Failure rule
A material accessibility defect is a Design & Product UIUX QA defect even if the visual design is otherwise polished.
