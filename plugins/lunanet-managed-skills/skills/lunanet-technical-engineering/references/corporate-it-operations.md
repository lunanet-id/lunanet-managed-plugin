# Corporate IT & Internal Systems Engineering

Engineering lens for the company's own internal systems: internal portal and login, administration settings, internal monitoring, logs and servers, and the technical evidence the company owes as an operator. Customer-facing services, customer projects and managed services stay with the other references. Capability and structure only: no company data values live here. AI stays within READ, ANALYZE, DRAFT and PROPOSE for operational work; any state change on an internal system needs the action authorization of its class.

## Invariants

- INTERNAL SYSTEM != CUSTOMER SERVICE; scope is decided per work object, not per tool.
- POLICY CONFIGURED != POLICY ENFORCED ON EVERY LOGIN PATH.
- LOG COLLECTED != LOG COMPLETE, TIME-SYNCHRONIZED, PROTECTED AND RETAINED.
- EVIDENCE ASSEMBLED != REPORT SUBMITTED != OBLIGATION MET.
- TECHNICAL CONTROL EVIDENCE != LEGAL CONFORMITY.
- FITNESS-TEST EVIDENCE PREPARED != FITNESS TEST PASSED.

## 1. Internal portal, login and My Work

Design & Product UIUX owns the experience; Business & Solutions owns requirements; Project owns delivery control. Engineering implements and proves:
- single sign-on, session and token lifecycle, multi-factor authentication and revocation per `references/cybersecurity-contract.md` (IAM lifecycle);
- role-scoped work views fed from the systems of record, with source-of-truth ownership, read-model freshness and failure behavior per `references/application-api-integration.md`;
- audit trail of login, privilege use and administrative change;
- visible implementation against the approved design per `references/uiux-implementation.md`.

Verify negative paths: unauthorized role, revoked account, expired session, stale cached permission.

## 2. Administration & Settings and password policy

- Hold settings as controlled configuration: identified owner, change record, audit trail, rollback reference.
- Implement credential and password policy parameters exactly as set by the approved policy owner; Engineering proposes technical options with basis and does not approve the policy.
- Enforce on every authentication path: interactive login, API and personal access tokens, service accounts, recovery and reset flows, legacy or local accounts.
- Verify lockout, reset, expiry and exception handling; record exceptions with owner and end date.
- Secret-safe evidence only: masked metadata, policy export, test results.

## 3. Internal monitoring, logs and servers

Internal NOC/NMS scope; Project coordinates delivery. Methods for service-network monitoring stay in `references/isp-network.md` section 4; platform depth in `references/specialist-systems-cloud-dc.md`; observability and recovery in `references/cloud-devops-reliability.md`.
- Inventory: internal servers, network devices, applications, owners, dependencies; inventory reconciled with monitoring.
- Monitoring and alerting mapped to internal services and their owners.
- Logs: defined sources, time synchronization, integrity protection (append-only or tamper-evident store), access control to logs, retention from the company vault (from Legal when the vault does not state it), a lock against automatic deletion for a case, tested retrieval and export with time and SHA-256.
- Servers: patch and hardening state, backup and tested restore, capacity trend.

## 4. Operator annual report: technical evidence assembly

Engineering fills these parts of the annual operator report (LKO, Laporan Jasa): service commitment and PoP, AS number and IP resources, devices and support systems, traffic and bandwidth, negative-content filtering, network media, and the network data behind the customer part. Project leads the report; the Director submits it in the portal. Method:
1. Take the field list from the current reporting form supplied through Project; do not reconstruct it from memory.
2. Map each technical field to its system of record: registry objects and routing tables, device inventory, monitoring and flow data, resolver filtering logs (`references/isp-network.md` sections 1 and 4).
3. Extract for the reporting period; record query or export identity, source, time and scope.
4. Reconcile across sources (registry vs announced prefixes, inventory vs monitoring); keep differences explicit.
5. Classify each field `VERIFIED`, `REQUIRES VERIFICATION`, `UNKNOWN` or `CONFLICTING`; hand the pack to Project and Document & Operations.

No values are estimated to fill a gap. Engineering never submits the report or operates the portal.

## 5. Electronic-system registration: security and fitness-test evidence

Per electronic system the company operates and registers: obligations for security, personal-data protection and fitness testing exist; their details and applicability follow the company vault when it states them; otherwise they are UNVERIFIED here and are resolved by Legal. The Director registers; Engineering never operates the registration portal. Engineering prepares:
- system record: components, hosting, interfaces, data flows, personal-data stores, owners;
- security control evidence per `references/cybersecurity-contract.md`: access control, encryption, logging, vulnerability scan and remediation, backup and restore test, incident path;
- fitness-test evidence pack built against the criteria Legal supplies; gaps returned as nonconformity facts, not conclusions.

## 6. Engineering support to peer-owned internal capabilities

Engineering returns implementation and evidence only; the owner keeps the decision.
- HR employee and organization data (Document & Operations): data model, integration, access control, migration per `references/data-database-and-migration.md`.
- Biometric attendance and self-service (Document & Operations, Legal): device and integration runtime, biometric data storage and access controls, technical input to the privacy impact assessment.
- Payroll, benefits and payments (Finance & Procurement): bank or payment file exchange, integrity, reconciliation evidence per `references/application-api-integration.md`.
- Finance/ERP (Finance & Procurement): integration, data migration, access and audit configuration.
- Roles, permissions, approval limits and segregation of duties (Business & Solutions): implement the approved role matrix, detect conflicting grants, provide access-review evidence.
- Non-employee access (Legal, Business & Solutions): scoped, time-bound accounts with sponsor, expiry and tested revocation.
- Customer contract activation record (Legal): technical activation data and service evidence from the service network per `references/isp-network.md`.

## 7. Plugin and MCP terms-of-use gate

Engineering does not design or change it; when asked, it returns technical gate evidence only.

## Exclusions and interfaces

Exclusions: policy content, HR authority, legal applicability or conformity conclusions, report submission, system registration, portal operation, company data values, customer-facing service scope.
Interfaces: UIX experience; SOL requirements and role matrix; PRJ coordination and deadlines; DOC registers and evidence packs; LEG obligations, criteria and retention basis; FIN payroll and ERP ownership. Ownership boundary per `references/ownership-boundary.md`; evidence states per `references/actual-state-and-evidence.md`.
