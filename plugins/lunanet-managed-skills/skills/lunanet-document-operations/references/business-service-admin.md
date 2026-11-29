# Business & Service Administration Operations

Method for the administrative control of a customer service across its lifecycle: from a valid order to activation, billing handover, change, renewal, termination and closure. It controls administrative state, documents and records. It does not decide commercial terms, technical acceptance truth, financial or tax treatment, contract meaning or approvals. Organization positions are not named here; the people who perform each function are defined by the current SOP and organization structure.

## Invariants

- ADMINISTRATIVE CONTROL != TECHNICAL ACCEPTANCE TRUTH != COMMERCIAL DECISION != FINANCIAL / TAX TREATMENT != CONTRACT INTERPRETATION != HUMAN APPROVAL.
- READY FOR BILLING != INVOICE != FINANCE APPROVAL.
- SIGNED / FINAL DOCUMENT != ACTUAL SERVICE STATE; the technical owner supplies actual-state evidence.
- CUSTODY != OWNERSHIP; ownership of a device provided with a service is stated explicitly, never assumed.
- A FAILED, HELD OR REJECTED STEP KEEPS ITS SOURCE HISTORY AND NEVER CREATES A FALSE SUCCESS, APPROVAL OR SETTLEMENT.
- CHAT, VERBAL AGREEMENT, OLD DRAFTS AND AI OUTPUT DO NOT REPLACE AN APPROVED DOCUMENT.

## Lifecycle gates (administrative view)

Each gate has an owner function, a decision basis and evidence; administration records the gate state and holds the dependent step until the gate is met or a recorded exception exists.

1. **Requirement readiness** — the customer requirement record is complete enough for solution and commercial work (customer, legal entity, site, service recipient, contact roles, business objective, service, capacity, target time, contract expectation, special terms).
2. **Commercial readiness** — the offer has its required price, cost, tax, timeline, vendor, SLA, acceptance and terms basis; a standard catalog item may pass on policy, a custom offer needs full validation. Administration produces and controls the offer document; Commercial owns its strategy and Finance its approval.
3. **Order validity** — the customer order, contract, accepted digital terms or approved offer is matched with account, bill-to, scope, value and terms. A material mismatch holds the order with its reason.
4. **Order registration and classification** — one registered order with delivery model (recurring, subscription/license, project/one-time, hybrid) and commercial model; each order line keeps its own product, configuration, charge, acceptance, tax, billing and lifecycle state.
5. **Fulfillment readiness** — the service document set (service configuration form, customer registration form, work order) is complete and consistent with the order line before work starts.
6. **Acceptance** — the acceptance record type fits the delivery model (installation report, service activation acceptance, handover acceptance). It records as-built identifiers, location, provided devices with actual owner and custody, test evidence and open items with owner and date. It is not signed while tests failed or actual data is unverified, unless an approved acceptance exception exists.
7. **Activation** — the service becomes active once: the technical result is confirmed, the technical validation is recorded, the effective date is reached and the required documents are complete or covered by a recorded exception.
8. **Ready for Billing** — all required documents, acceptance and billing triggers of the line are met; the handover to Finance carries the line, effective date, charge and evidence pointers.
9. **Lifecycle change** — change, relocation, upgrade/downgrade, suspension, restoration, migration, renewal, termination and dispute are recorded as one case with technical, commercial, billing, vendor, access and asset impact before the dependent update.
10. **Administrative closure** — closure lists every dependency (final invoice and credits, asset retrieval or reconciliation by actual owner, license cancellation, resource release, credential revocation, vendor stop date) as done or as an accepted exception, then archives the record set.

## Administration functions

- **Document control for service documents** — numbering, revision, signed/final status, metadata, canonical location and audit trail for offers, orders, forms, work orders, acceptance records, amendments, renewal and termination records (use `document-control-and-records.md`).
- **Order and service register** — order, order line, client service and vendor fulfillment links; contact assignments with role, scope and validity dates; a contact or data change never overwrites history; a change of legal entity, bill-to party or service recipient goes through the change case.
- **Operational handover record** — service ID, customer, site, contacts, SLA, support hours, escalation matrix, effective date, monitoring references, vendor dependency, maintenance window, configuration items in scope, exclusions and open items.
- **Renewal case** — expiry of customer and vendor terms monitored ahead of time; technical, capacity and obsolescence review requested from the technical owner; payment, revenue, cost and margin review requested from Finance; renewal proposal and customer decision from Commercial; amendment or new form issued after the decision. A temporary extension is recorded with its basis and end date.
- **Termination case** — notice period and remaining obligations checked; customer and vendor stop dates aligned; asset, license, resource and credential actions recorded; financial reconciliation requested; the service is not closed while a dependency is open.
- **Vendor administration** — vendor service mapping to customer services, vendor contract expiry and stop dates; selection, award and payment stay with Finance & Procurement.
- **Master data and classification** — minimum master data for customer, service, order and vendor; information class (Public, Internal, Confidential, Restricted); administrative documents carry no credentials, configuration detail or security parameters.
- **Checkpoints, exceptions and notifications** — a checkpoint list per gate; exceptions with reason, owner, risk, scope and end date; notifications and escalation for held items.
- **Administration reporting** — document nonconformities, gate delays, held orders, renewal and termination pipeline, and closure backlog as decision input for management review.

## Interfaces

- Commercial: offer strategy, negotiation, customer decision on renewal and changes.
- Business & Solutions: requirement record content, service specification and catalog.
- Technical & Engineering: survey, implementation, as-built, test and activation evidence; technical operations.
- Project Management & Delivery: project milestones and acceptance control; administration controls the acceptance documents.
- Finance & Procurement: approval of price and discount, invoice, tax, receivables, vendor selection and award.
- Legal & Compliance: contract meaning, obligations and dispute position.
- Service Management decisions stay with the named human function (non-skill route); administration supplies the case record.

## Evidence

Use current authoritative evidence; stale, conflicting or insufficient material evidence holds the affected gate. Keep requested, recorded, approved, executed, validated and accepted states distinct.
