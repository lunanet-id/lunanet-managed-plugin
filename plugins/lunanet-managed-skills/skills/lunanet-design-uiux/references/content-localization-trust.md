# Content, Localization, Trust and Time Context

## UX writing
User-facing copy is clear, specific, concise, action-oriented, terminology-consistent, localizable and honest about consequences. Use action-specific labels instead of a generic "OK" or "Submit" when the action can be named. A placeholder is not a label. Internal jargon should not be exposed when user-oriented terminology exists.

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

## Localization resources
When the product supports localization, reusable user-facing strings come from a central localization or resource layer (or a controlled equivalent); hard-coded final strings in screens or components never become a competing content source. Resources should support interpolation, pluralization and locale-aware parameters. Translation content is data, not executable code, and is handled safely under technical authority.

## Language, locale, currency and timezone
- Language is the interface and content language; locale is the regional formatting rules; currency is the monetary context and precision; timezone is the context used to interpret and display time.
- Changing one never silently changes the others unless product truth explicitly couples them.
- Numeric storage, calculation and business logic must stay locale-neutral; parse and format at presentation and input boundaries: store canonically, format locally.
- Timestamp storage should be canonical and unambiguous (commonly UTC or equivalent), with display in the resolved user, business or entity timezone: store time canonically, display time contextually.
- Products operating across Indonesia should support the relevant IANA timezones (Asia/Jakarta, Asia/Makassar, Asia/Jayapura) when materially applicable.

Design for variable string length, pluralization, writing direction where applicable, locale-sensitive date/time/number/currency/unit formatting, culturally appropriate examples and terminology authority. Do not hardcode locale assumptions into reusable patterns.

## Time context
Expose timezone, time window, timestamp freshness, scheduled/effective time and relative-vs-absolute time when ambiguity changes decisions. For operational/async systems, distinguish event time, received time and current state where material.

## Data trust and provenance
Material data should expose source, period, timezone, last update, freshness, status and calculation context where needed to interpret it correctly. Estimated, predicted, partial or unverified data is never presented as actual or verified.

Published informational content shows its owner or author and last-reviewed date where they affect trust. Commercial decides which marketing and commercial content needs them; for other content, such as legal notices, service notices, product help and technical guides, the owner of that content decides. Design & Product UIUX owns the presentation; the date comes from the controlled record where one exists (Document & Operations).

## Permission, session and reauthentication
Permission-aware UI may hide irrelevant actions, show disabled-with-explanation where useful, or offer read-only and request-access patterns when appropriate. Distinguish session expiring, session expired, reauthentication required, permission changed and connection lost, and preserve high-value working state where safe. An authorization failure is never disguised as a generic network error.

## Device permission requests
Requests for camera, microphone, location, notifications, biometrics, photos or files and similar device permissions must give enough purpose and context when this materially improves the user's informed choice. Do not request a permission merely because the capability exists. A denied permission should explain the consequence and the way to recover where the platform allows. Security and privacy enforcement stays with the applicable authority.

## Trust
Trust is produced by truthful state, predictable consequences, explainable scope, recoverability and authority—not decorative badges. Avoid dark patterns, false urgency, hidden opt-outs, misleading success, fabricated certainty or ambiguous data provenance.

## Ownership
Design & Product UIUX owns presentation/content hierarchy and interaction wording only within authoritative product truth. Commercial claims, legal notices, policy meaning and technical facts require their proper owners.
