# Forms, Input, Workflow, Files, Date/Time and Sensitive Values

Apply when a material experience collects, edits, validates, uploads, exports or reveals user input.

## Choosing input controls
Choose a control by meaning, not visual preference: radio buttons for mutually exclusive visible choices; checkboxes for multiple selection; a toggle for an immediate binary on/off; searchable select or autocomplete for large option sets; context-appropriate controls for specialized values. The choice reflects product truth and platform semantics.

## Labels, placeholders and helper content
- Material fields should have a persistent label. A placeholder is never the only important label and should be used for examples or format guidance.
- Labels and helper content use controlled product terminology and the localization resources.

## Field utilities
- Text and search filters may offer Clear only when a value exists, and should keep focus after clearing.
- Password fields should support Show/Hide without clearing the value and should support paste, autofill and password managers unless security authority legitimately restricts them.
- Trailing actions (calendar, copy, dropdown, clear, reveal) stay consistent across fields and do not create clutter.

## Validation
- Every validation message says where the problem is, what is wrong and how to fix it.
- Place the message near the affected field where useful; never rely on color alone.
- User input should be preserved after a validation failure. Long forms may add an error summary with focus routing when it materially improves recovery.
- Remove an error message as soon as the input becomes valid; do not wait for the next submit.
- Accept reasonable variations in format, such as spaces or hyphens in a phone or account number, and let the system normalize them. Reject only what cannot be interpreted safely, and show the stored value when normalization could change its meaning.

## Multi-step and high-impact workflows
Material high-impact workflows should provide, when appropriate, a truthful sequence such as Configure -> Review Change -> Confirm -> Execute -> Result/Recovery. The review step should show the meaningful delta (before and after) rather than merely repeat the form. Both are strong defaults: a deviation needs an accountable rationale.

## Autosave, unsaved work and re-entry
- Keep the save states apart in what the user sees: Saving, Saved, Save Failed and Unsaved.
- Warn about unsaved changes only when material unsaved work actually exists.
- Do not silently lose meaningful unsaved work on browser back, route change, context switch, modal close, session expiry, reauthentication, resize, orientation change or app resume when preserving it is technically safe.

## Avoiding repeated input
Do not ask users to re-enter information already given in the same process when the system can safely reuse it. Re-entry may be required only when it is essential for security or verification, or because the earlier information is no longer valid.

## Files, upload, attachment, download and export
- Essential upload always has a non-drag alternative. Explain supported types, relevant limits, validation and the reason for a failure.
- Multi-file operations distinguish full success, partial success and per-file failure. Where supported, Cancel and Retry should avoid losing files that already succeeded.
- Long-running export follows the background-work lifecycle in `interaction-state-recovery.md`.

## Date, time and range input
- Distinguish date-only values from timestamps.
- Date, time and range input follow the active locale and the correct timezone context whenever the meaning of time is affected.
- Where timezone changes meaning, show the context explicitly (my timezone, site or entity timezone, organization timezone or another named context). Hidden timezone conversion is prohibited.

## Clipboard, copy, reveal and sensitive values
- Copy may give brief acknowledgement when the outcome is otherwise unclear.
- Sensitive values are masked by default unless security or product authority permits reveal; reveal, copy, timeout and re-mask behavior follow the sensitivity and the security authority.
- Credentials and secrets are never copied automatically and never leak through error or notification content.

## Responsive forms
Multi-column forms may become single-column in narrow contexts while preserving logical order, validation, drafts and grouping (see `responsive-adaptive-input.md`).
