# Corporate Contracts Production & Register

Method for producing customer contracts and fixed-term employment contracts (PKWT) from controlled templates, and for keeping their register. A template is a controlled artifact: Document & Operations fills its fields and never changes its text. Content of a contract, a template or any clause belongs to its owner and Legal. AI ceiling: READ ANALYZE DRAFT PROPOSE.

## Invariants

- TEMPLATE FILLED != TEMPLATE CHANGED; a text change is a new template revision approved by its owner.
- FIELD FILLED != FIELD VERIFIED; the value comes from the system of record.
- DOCUMENT PRODUCED != CONTRACT SIGNED != CONTRACT IN FORCE.
- DOCUMENTS PRESENT != DOCUMENTS LEGALLY SUFFICIENT; Document & Operations checks completeness, Legal assesses sufficiency.
- REMINDER SENT != RENEWAL DECIDED.

## Reuse, do not restate

- Customer order, offer and service documents: `references/business-service-admin.md`.
- Construction-type contract registers: `references/bid-package-control.md` §4.
- Identity, revision and archive: `references/document-control-and-records.md`.

## 1. Production from a controlled template

1. Select the current approved template revision; record its identity.
2. Fill the fields from the system of record: customer contract fields from the registered order and customer record; employment contract fields from the HR record. Record the source of each field.
3. Check field consistency (names, dates, amounts, references between the form and the contract body) and list mismatches as held items for the field owner. Do not correct substance.
4. Produce the native document, read back, and route for Legal review where required and for signature by the authorized signatory.
5. After signature, register and archive the signed version; drafts become superseded.

## 2. Contract register

Per contract: register number, type (customer subscription, addendum, activation record, employment fixed-term), parties by reference, template revision, start and end dates, renewal or extension state, signatory reference, Legal review reference, location of the signed original, related order or HR record.

- Number contracts by one register rule; a number is never reused.
- An addendum links to its parent contract.

## 3. Validity and renewal tracking

- Track end dates and send reminders to the owner function ahead of expiry. Reminder lead time is set by the owner function.
- Limits on fixed-term employment contracts (duration, extensions, renewals) follow the company vault when it states them; otherwise they are UNVERIFIED in this Skill until Legal verifies them at the primary source. The register flags a contract for Legal review; it does not decide eligibility for extension.

## 4. Completeness of customer legal documents

- Keep a checklist of the documents the approved contract requires from the customer, mark each as present, missing or expired, and name what is still needed. This is a completeness check, not a legal assessment.

## Boundaries

No contract content, no clause change, no template change, no commercial terms, no signature, no Legal interpretation, no HR or payroll decision. Retention, legal hold and disposal of contracts are decided by Legal.
