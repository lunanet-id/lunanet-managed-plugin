# Telecom Operator Obligations & Personal-Data Readiness

Legal methods for an Internet access, hosting and digital-services provider. Always resolve the current law, regulation, license conditions and regulator guidance for the jurisdiction and period; this method gives the structure, not the content of any regulation.

## Invariants

- LICENSED SERVICE != EVERY SALE CHANNEL AUTHORIZED.
- PARTNER AGREEMENT SIGNED != PARTNER CONDUCT COMPLIANT.
- REGULATION ENACTED != REGULATION IN FORCE (check effective date and transition period).
- CONTROLLER ROLE != PROCESSOR ROLE (classify per processing activity).

## 1. Operator obligation map

- Build and keep current an obligation map per license and service: authorized services and areas, quality-of-service commitments, reporting (subscribers, revenue, network, incidents), regulatory charges (with Finance), numbering/address resource conditions, lawful-access and data-retention requirements, mandatory content filtering, consumer protection and complaint handling.
- Use the same legal completeness register in §3. Check current and legacy license coverage, service class, territory, licensing and renewal route, periodic reports, fees and supporting records against the actual service and license. For each applicable duty record the trigger, responsible function, conformance evidence and review date.
- Advise the decision owner on the strongest route and help produce the required materials. For gaps, record the prerequisite, consequences, mitigation, and completion owner and timing. If the decision owner proceeds, record the decision and risk and continue the supporting and corrective work.
- Monitor announced reviews and drafts. Assess changes and transition terms for the actual service and technology before the relevant deadline.

## 2. Partner and resale compliance

- Distinguish authorized cooperation (sale under the provider's license, provider resources, agreed products, reported subscribers and revenue) from unauthorized resale.
- Agreement terms: scope and area, products, use of provider address/numbering resources, reporting and audit rights, quality obligations, revenue recognition by the provider, termination for breach.
- Review partner conduct evidence from Document & Operations and Engineering; classify findings; recommend remediation (correction, re-contracting, suspension, termination) for the accountable decision.

## 3. Personal-data protection readiness

- Classify roles per processing activity: controller for own subscribers and employees; processor (or joint) for data hosted or processed for customers; sub-processors and transfers.
- Program elements: records of processing, lawful basis per purpose, notices and consent requirements (handed to Design & Product UIUX), data-subject rights procedure and deadlines, impact assessments for high-risk processing (including profiling, automated decisions and AI), security measures (with Engineering), breach assessment and notification procedure, processor and transfer contracts, data protection officer requirement, retention and deletion.
- Map duties during development, completeness required before first use, and ongoing duties in operation. Track gaps, owners, due dates and evidence by phase against the applicable rules and effective dates.
- Required telecom collection proceeds for the verified purpose and mandatory fields. Advise on access control, encryption, confidentiality, retention and disposal, breach prevention and incident response including notification, and processor contracts. Verify implementation evidence with Engineering and keep other purposes separately justified.

### Basis and legal completeness package

Start with the supported facts about the service or employment relationship. Split the activity by purpose, person, necessary fields, recipients and controller/processor role. Verify the grounds for processing under the applicable personal-data law at each use. Record the facts supporting the strongest applicable ground, alternatives rejected, missing proof and the consequence for that purpose. A license, employment relationship or consent form alone cannot establish every use.

Return one package per activity in the same Project legal completeness register. Include applicable (A) permits, registrations, appointment and reporting routes and (B) records for the program elements above, service or employment terms and internal instructions. Classify each as statutory, license/contract condition or recommended evidence. Evaluate triggers before calling an item mandatory.

| Rule ID | Purpose and item | Type and applicability trigger | Official source, provision, effective date, checked date, VERIFIED/UNVERIFIED | Evidence pointer, revision and ADA/BELUM/UNKNOWN | Production owner | Decision owner | Before which operation or deferred until which event |
| --- | --- | --- | --- | --- | --- | --- | --- |

Keep the Rule ID stable when the source or evidence is updated for the same rule purpose and record class. Legal supplies interpretation, completeness route and residual risk. Document & Operations controls records and links evidence. Record its actual technical or business owner. Explain when the rule requires an item and when it allows deferral. The decision owner for the route or role decides and owns the recorded risk.

### Employee and product biometrics

Support employee use and development for customers or product innovation through the same completeness package. Treat employee biometrics as specific personal data. Assess attendance, access control and security separately. Record the basis, necessity, less intrusive alternatives and an equivalent non-biometric route, including if matching fails. Include the DPIA, notices and rights, template safeguards (raw images only where necessity is demonstrated, encryption and least-privilege access), retention and destruction at offboarding, HR vendor processor terms and incident response. Verify any duty to use biometrics against the applicable instrument. Market practice supplies no lawful basis.

For customer and product biometrics, a platform is a service model. For each purpose and data flow, classify each party as a controller, joint controller or processor based on who determines the purpose and means and who acts on instructions. Classify client purposes and internal purposes separately even on the same platform. Use those roles to assign owners for the DPIA, data-subject rights, contracts and incident response for each purpose. During development use non-identifying synthetic data or lawfully processed test data with test controls. Before go-live assemble the DPIA, notices, rights procedures, contracts and evidence of template safeguards. In operation apply rights, incident response, retention and destruction. Give the decision owner the strongest supported route and residual exposure.

### Map collection, retention and disclosure

Extend the same legal completeness register. For individual subscribers, corporate subscribers and employees, record one rule per purpose and record class. Separate company identifiers from personal data about representatives. For each field, verify the duty or necessity, provision, effective date, amendments, service or employment trigger, minimum term and clock start. Record the verified processing ground per purpose under the applicable personal-data law. Distinguish mandatory fields from proposed evidence. An obligation to retain existing records does not expand collection.

If a verified instrument sets no minimum term or clock start for the record, record the absence explicitly. Return a justified period and starting event per purpose and record class using the verified duties and purpose, with review/disposal triggers and required approval. Mark evidence gaps UNVERIFIED and name the verification owner. Do not invent an interval or starting event and represent it as legally required.

For customer or employee investigations, distinguish the routine retention schedule, case preservation and the disclosure decision. In the same register record the preservation purpose and basis, record classes and date range, authorized access, integrity and chain of custody, owner, review point and return to scheduled destruction when the preservation basis ends. Test the lawful basis and confidentiality limits separately before disclosure.

Record each event as `Event ID → Rule ID(s)` in the same register, for example `EVT-001 → TEL-CONF, PDP-BASIS`. Link the decision, fields withheld or released, authorized recipient, dispatch and receipt by restricted evidence pointer.

**Incoming request from an authority.** Verify the requester and legal power, valid instrument and case, applicable statutory confidentiality exception, scope, period, deadline and authorized channel. Assess enforcement, regulatory and court requests separately. Narrow an excessive request. Advise release only to the authorized recipient within a verified lawful request. Explain the route to cure an invalid request and keep unrelated work moving.

**Company-initiated claim or complaint.** Start from the incident and necessary existing evidence without requiring an incoming request. Test external disclosure separately for lawful grounds, telecom and other confidentiality restrictions, necessity/minimization, authorized party and channel, and required approvals. Verify whether a procedural request from the competent authority, legally sufficient customer permission, or redacted evidence can support the specific case. Do not disclose without grounds. Advise on completing lawful evidence, representation, preservation, and review/disposal while other work continues. Never infer authority from a service analogy.

### Verify current official sources

Find official primary text at each engagement. Check identity and number, operative provisions and annexes, authority, effective status, amendments, repeal and transition. Verify the source, dates, designation and mandate before using a regulator's reporting channel. Update the rules map in the Project records with the source link, provision, period, check date and supersession evidence. Recheck on regulatory, service, technology or purpose changes. Mark unresolved findings UNVERIFIED, identify needed evidence and keep independent advice moving.

## 4. Electronic-system and child-protection obligations

- For each electronic-system function the company operates or builds for clients, assess lawful use and operation, reliability, security, integrity, access and electronic-evidence needs. Link each obligation category, trigger, evidence, integrity requirement and authorized channel to its Rule ID in the same completeness register. Engineering verifies and evidences the controls. Document & Operations controls the records and access.
- For each system the company operates or builds for clients, establish the regulated party and whether the system triggers private registration, content and access duties, or child-protection risk classification and measures. Check the operator's route and timing for registration, updates and evidence. Allocate obligations between the company and its clients in contracts.
- Test digital-platform and news obligations against the service's actual functions, commercial model and jurisdictional triggers. Distinguish connectivity, infrastructure hosting and operation of the platform. If triggered, specify relevant platform policies, reporting, publisher arrangements and evidence.
- For digital taxes, test the legal triggers for registration, periodic returns and VAT, including applicable domestic and cross-border electronic-commerce roles. Legal owns the applicability and regulatory interpretation. Finance owns treatment, calculations, reconciliation and reporting preparation. Use the same register for required documents, evidence owners and dates.
- Give the decision owner the strongest route and supporting documents from the same completeness package. For missing registrations or records, explain consequences, mitigations and the completion route. Record the decision owner's decision and risk and continue the required support within the advisory role.

## 5. Public claims

- Review service claims (speed, availability, facility tier, superlatives) for evidence and accurate scope before publication, with Commercial.
