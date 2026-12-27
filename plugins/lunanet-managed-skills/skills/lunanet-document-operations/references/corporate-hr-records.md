# Corporate HR Records & Operations

Method for the lens Corporate HR Records & Operations: documents, registers and procedures of the employee lifecycle, kept as controlled records. The HRIS is the system of record for employee data; this method controls the documents, registers and procedure records around it. It does not hold HR substance, HR decisions or HR authority. An HR decision goes to the authority named in the HR route. AI ceiling: READ ANALYZE DRAFT PROPOSE.

## Invariants

- HRIS RECORD != DOCUMENT COPY; the HRIS value wins and copies point to it.
- PROCEDURE DOCUMENTED != PROCEDURE APPROVED BY THE HR AUTHORITY.
- AGGREGATE FOR REPORTING != PERSONAL DATA; reports carry counts and classes, not identities.
- STEP RECORDED != DECISION TAKEN.

## Reuse, do not restate

- Document identity, revision and records organization: `references/document-control-and-records.md`.
- Employment contract production and register: `references/corporate-contracts.md`.
- Policy receipt evidence: `references/corporate-operations.md` §3.

## 1. Employee lifecycle record set

One record set per person, from onboarding to offboarding. For each stage keep the required documents, the checkpoint list, the evidence pointer and the open items with owner:

| Stage | Records (structure only) |
| --- | --- |
| Recruitment | requisition, approval reference, applicant file index, selection record, offer |
| Onboarding | contract, identity and data-protection notices, policy receipt, asset issue, access request, induction |
| Assignment and change | assignment, transfer, change of terms through a contract amendment |
| Attendance and self-service | ESS records, corrections with reason and approver, leave records |
| Talent and employee services | development, performance and service requests as documents and registers |
| Offboarding | resignation or termination decision reference, asset return, access revocation evidence, final settlement handover to Finance, clearance |

- Each record names the deciding function as a reference; the record does not decide.
- Biometric attendance records follow the Legal method for employee biometrics (`lunanet-legal-compliance`, `references/privacy-data-and-cyber-law.md`); Document & Operations keeps the records and access control only.

## 2. Aggregate employee data for reporting

- Prepare aggregate tables from the HRIS for internal and regulatory reports (for example the general-data part of the annual operator report): counts by class agreed with the report owner, period, source extract reference, check by HR.
- No names or identifiers in an aggregate. Values are produced at reporting time, not kept in a Skill.

## 3. Procedures

- Keep the procedure document per lifecycle stage with owner function, approval reference, effective and review dates. A procedure without approval stays a draft and is marked as such.

## 4. HR content of a design

For a vacancy or other HR material (internship, onboarding, employee announcement), Document & Operations writes the HR content before the layout, from the request of the user or the requisition, and checks it in the finished design. A missing item gets a marked place and is not invented. Required content and the other Professionals: company vault note `kn-org-alur-kerja-desain`.

## Boundaries

No HR decisions, no HR policy content, no payroll or benefit calculation (Finance), no legal classification of workers or lawfulness of processing (Legal), no retention, legal hold or disposal decision (Legal). The HRIS stays the system of record.
