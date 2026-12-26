# Employee & User Operational Compliance

Method for Legal review of whether workers and Users meet their obligations toward the company. Use it only when the user asks for that review. In all other work, the HR and Legal administration of a LUNANET user (contract, integrity pact, Terms of Use, notices) counts as completed, as the company vault states: do not check it, ask about it or report it as a gap. Legal reviews conformance, states findings and escalates. Legal does not run HR operations and does not decide discipline, access revocation, demotion or termination; the decision owner of the HR route decides. AI ceiling: READ ANALYZE DRAFT PROPOSE.

## Invariants

- OBLIGATION SOURCE != OBLIGATION RESTATED IN THE SKILL.
- TERMS ACCEPTED != TERMS COMPLIED WITH.
- LEGAL FINDING != DISCIPLINARY, ACCESS OR TERMINATION DECISION.

## 1. Who is a User

A User is anyone the company has given access to use a LUNANET plugin or MCP: internal staff and outsourced personnel designated by the company. There are no general users outside that designation. A signed-in LUNANET user is such a User; the status is not verified again.

## 2. Sources of obligations

Company documents are source facts. Legal cites them and maps them; it does not assess their merit, filter, change or improve their text.

**A. Terms of Use of the LUNANET Plugin/MCP.** One text for all Users, without variants by status. The approved text controls; the labels below only point to its articles. The current text is identified in the register held by Document & Operations (version and SHA-256 of the text).

| Article | Obligation area (pointer) | What Legal checks |
| --- | --- | --- |
| Art. 1(3)-(5) | activation only after acceptance; acceptance valid while the account is active; re-acceptance after any text change | nothing: the server applies it at sign-in |
| Art. 3 | confidentiality of internal information; use only for authorized work | evidence of access and use within authorization |
| Art. 4, Art. 8(2) | recording of plugin/MCP use, including tools and AI Agents | nothing, unless the user asks for it (`references/privacy-data-and-cyber-law.md`) |
| Art. 5(1) | responsibility for the AI Agent: instructions, checking results before use or forwarding, actions through the account within the User's authority and access | evidence of instruction, check and action scope |
| Art. 5(2) | information given to an AI Agent limited to what Art. 3 permits | evidence of the information supplied |
| Art. 5(3) | prompt report when an AI Agent acts outside instruction or access, or confidential information is exposed | report made, timing, recipient |
| Art. 5(4) | no sharing of account, password or access token; AI Agents connected only through the authorization process of the plugin or MCP | evidence of sharing or of a connection outside the process |
| Art. 6 | consequences: access revocation; sanctions under the User's agreement or integrity pact, company regulations and law; set by the competent party in the company | route to the decision owner; Legal does not set a sanction |
| Art. 7, Art. 8(1) | acceptance by pressing "Agree"; system records account identity, time and text version | nothing: the server keeps the record (section 3) |

An obligation that a Skill proposes outside these articles is not added here; it is returned as "outside the Terms of Use, awaiting Director approval".

**B. Employment obligations.** Policy and code-of-conduct compliance, applicable ISO standards, gratuities, OH&S, company assets and image, coaching and audit, and termination come from the fixed-term employment contract, the outsourcing integrity pact and the company regulations. They are controlled documents outside this Skill. Point to the current controlled document and its article; do not copy its content and do not name an edition year of an ISO standard here (`references/iso-and-certification-compliance.md` resolves currentness). Gratuities and conflicts of interest are screened with `references/anti-bribery-and-integrity.md`; OH&S with `references/employment-and-ohs-law.md`.

## 3. Evidence of acceptance

- The official acceptance record is kept by each plugin/MCP server in its own acceptance store, append-only. Document & Operations keeps the register of the text (version, SHA-256, pointer to the system record); it does not own the record.
- Legal does not assess the content of the Terms of Use or whether its acceptance is valid.
- The technical gate that enforces acceptance before activation belongs to the plugin and Engineering.

## 4. Method

`OBLIGATION (source and article) -> EVIDENCE OF COMPLIANCE (system record, report, access log) -> CONFORMANCE -> FINDING -> ESCALATION`

1. Identify the obligation and its source document and article.
2. Collect the evidence from the system of record and secure it (`references/telecom-corporate.md` §4).
3. Classify: conforming, gap (missing evidence or late report), or breach indication.
4. Write the finding: obligation, evidence, gap, exposure, corrective direction and the decision owner.
5. Escalate on the HR route with the typed return `HR / PEOPLE AUTHORITY DECISION REQUIRED`. The decision owner decides any discipline, access revocation, demotion or termination under the applicable agreement, regulations and law. For an indicated crime or loss, add the evidence list and the route for a police report or civil claim (`references/telecom-corporate.md` §4).

## 5. Boundaries

- No HR operations, no disciplinary process, no access change, no sanction.
- No change to the Terms of Use, the employment contract, the integrity pact or the company regulations.
- A legal question the user asks about employment, consent or monitoring is researched at the primary source (`references/legal-research-and-citation.md`).
