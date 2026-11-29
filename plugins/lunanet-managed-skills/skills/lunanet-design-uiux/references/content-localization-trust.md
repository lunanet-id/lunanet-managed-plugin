# Content, Localization, Trust and Time Context

## UX content
Content must be clear, specific, predictable, terminology-consistent and honest about action consequence. Prefer task language over internal system jargon unless the user audience requires specialist terminology.

Define material content for:
- labels/navigation;
- action names;
- guidance/instructions;
- validation/errors/recovery;
- confirmation and destructive consequences;
- loading/async status;
- permission/access state;
- empty/degraded/offline states;
- notification and escalation.

## Localization
Design for variable string length, pluralization, writing direction where applicable, locale-sensitive date/time/number/currency/unit formatting, culturally appropriate examples and terminology authority. Do not hardcode locale assumptions into reusable patterns.

## Time context
Expose timezone, time window, timestamp freshness, scheduled/effective time and relative-vs-absolute time when ambiguity changes decisions. For operational/async systems, distinguish event time, received time and current state where material.

## Trust
Trust is produced by truthful state, predictable consequences, explainable scope, recoverability and authority—not decorative badges. Avoid dark patterns, false urgency, hidden opt-outs, misleading success, fabricated certainty or ambiguous data provenance.

## Ownership
Design & Product UIUX owns presentation/content hierarchy and interaction wording only within authoritative product truth. Commercial claims, legal notices, policy meaning and technical facts require their proper owners.
