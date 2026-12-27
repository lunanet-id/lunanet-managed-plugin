# Customer Self-Service, Service Status, Privacy & Consent Experience

Experience methods for subscriber/customer portals, support channels and the privacy-facing parts of digital products. Legal owns the obligations behind consent, data-subject rights and child protection; Engineering owns implementation and actual state; Commercial owns offer content.

## Invariants

- CONSENT CAPTURED != CONSENT VALID (specific, informed, withdrawable, recorded).
- STATUS SHOWN != STATUS TRUE (the source and freshness of status must be visible).
- REQUEST SUBMITTED != REQUEST RESOLVED.

## 1. Self-service customer experience

- Core tasks: see services and their state, see and pay invoices, see usage against plan or fair-usage limits, request changes, report a fault, follow a ticket, download documents.
- Each task: entry from every channel (web, mobile, chat/messaging), identity and account context, clear state, confirmation, and a recovery path to a human agent without repeating information.
- Usage and fair-usage: show the rule in plain language, the current position, what happens at the limit and when it resets; warn before enforcement.

## 2. Service status and incident communication

- Status surface per service and area: operational, degraded, outage, planned maintenance; time of last update and expected next update.
- Personalization: show the customer's affected services first; notify through the customer's chosen channels; close the loop with a resolution message.
- Never show "resolved" before the operations source confirms it; show uncertainty honestly.

## 3. Privacy, consent and data-subject rights

- Consent is asked only for a purpose that Legal bases on consent; data that the company must store or the agreement needs gets a notice, not a consent step. Consent: separate purposes, no pre-ticked boxes, clear language, record what was shown and when, easy withdrawal with the same effort as giving consent; cookie/tracking consent with a real reject option.
- Data-subject requests: discoverable entry point, identity verification proportionate to risk, status tracking, response within the period set by Legal.
- Transparency: privacy notice reachable from every data-collection point; explain why each field is needed.

## 4. Child protection and age assurance in digital products

- When a product built or operated by the company may be used by children, apply Legal's classification of risk: age assurance proportionate to the risk, child-appropriate defaults (privacy, contact, content), parental involvement where required, and safe reporting mechanisms.
- Avoid dark patterns that push minors to share data or extend use.

## 5. Acceptance

- Task-based usability checks for the core tasks, accessibility at the current baseline, and verification that status, usage and consent screens show the source and time of the data.
