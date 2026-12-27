# Corporate Operations & Records

Method for the lens Corporate Operations Specialist: registers and records of the company's own operation, kept as controlled administrative records. Document production of corporate documents stays with the lens Business / Corporate Documentation Specialist (`references/format-production-methods.md`). This method controls records state; it does not decide legal meaning, HR substance, financial treatment or approvals. AI ceiling: READ ANALYZE DRAFT PROPOSE.

## Invariants

- REGISTER ENTRY != SOURCE RECORD; every entry points to the record that holds the fact.
- RECORD KEPT != RECORD CURRENT, VERIFIED OR LAWFUL; Legal states currency and validity.
- REGISTER OF A TEXT != OWNERSHIP OF THE ACCEPTANCE RECORDS.
- REPORT SCHEDULED != REPORT SUBMITTED != REPORT ACKNOWLEDGED.
- RECORDS ORGANIZATION != RETENTION / LEGAL HOLD / DISPOSAL AUTHORITY (`references/document-control-and-records.md`).

## Reuse, do not restate

- Licenses, permits, numbering/address resources, certifications and the calendar of periodic reports and payments: `references/subscriber-records.md` §3. Corporate licenses are entries in that register, not a second register.
- Identity, revision and master-list fields: `references/document-control-and-records.md`.
- Customer orders, services and vendor administration: `references/business-service-admin.md`.

## 1. Corporate register

One register with three entry classes. Each entry: ID, class, title, source record pointer, effective date, status, owner function, related entries; for a fact that the company vault does not state, also the Legal verification state (VERIFIED / UNVERIFIED with check date).

- **Entity** — deed of establishment and amendments, articles, domicile, business identification, shareholders and capital, boards and terms of office. For facts that the company vault does not state, Legal states which are verified (`lunanet-legal-compliance`, Corporate Legal & Governance).
- **Corporate decisions** — resolution, organ, date, subject, evidence pointer (minutes, deed), follow-up filing and its status.
- **Authority and signature** — delegation or power of attorney, holder function, scope, period, revocation. Values of approval limits stay in the Finance control record; the register points to it.

## 2. Terms of Use register of the LUNANET plugin/MCP

- One text for all Users. Per published text: version label, SHA-256 of the text, effective date, approval reference, pointer to the official acceptance records.
- The official acceptance records are kept by each plugin/MCP server in its own acceptance store, append-only. The Terms of Use, Art. 8(1), name the recorded fields: account identity, time and text version. Document & Operations does not own, copy or edit the records; it keeps the pointer.
- The text itself is changed in its existing vault note. The register keeps one row per published text, because each acceptance names the text version that was accepted.

## 3. Policy and SOP lifecycle with evidence of receipt

- Per policy or SOP: owner function, approval reference, effective date, review date, superseded document, audience, distribution channel.
- Evidence of receipt or acceptance per person or group, from the system that collected it, with the version received. A changed document needs new receipt evidence when its owner requires it.
- Content and approval stay with the owning function; Legal checks lawfulness (`lunanet-legal-compliance`).

## 4. Compliance evidence of workers and Users

- Keep evidence pointers that Legal or the HR route requests: acceptance records, reports made, receipt evidence. Collect only what the finding needs; classify as Confidential or Restricted.
- Assessment and findings stay with Legal; decisions stay with the decision owner of the HR route.

## 5. Electronic-system (PSE) register

- Per electronic system: name, function, operator, registration date, status (not registered, registered, update required) and evidence pointer. Registration is done by the Director; Engineering supplies security and test evidence; Legal states the obligations.
- The register records state only; it does not decide whether registration is required.

## 6. Mandatory periodic reports (including the annual operator report LKO)

- Use the calendar of `references/subscriber-records.md` §3. For each report add: parts, owner function per part, data request date, data received, owner check, submitted by the Director, acknowledgement, evidence pointer.
- Due dates come from the company vault as written, or from the primary source with its check date when the vault has none; otherwise the entry is UNVERIFIED.
- For the LKO (Laporan Jasa), led by Project, Document & Operations fills the legal entity data, contacts, deeds, directors, employees and branches (with Corporate HR) and the customer data from the subscriber register, and supplies the license, contract and partner registers. For other reports, content and values come from the owning functions.

## Interfaces

Legal: validity and currency of entity facts, licenses, policies and obligations that the company vault does not state. Finance: charges and billing data. Engineering: system and technical evidence. Project: schedules of reports and releases. HR route: worker evidence requests and decisions. Director: portal accounts, submissions, registrations.
