# Corporate Legal & Governance

Method for the lens Corporate Legal & Governance: the company's own legal position as an entity. It covers the entity, its licenses and permits, its authority and signature matrix, its corporate decisions, its internal policies as obligations of the company, and its corporate regulatory obligations as an ISP and electronic-system operator. It gives the structure, not the content of any law, deed or policy. Resolve current law and the company's actual documents at each engagement through `references/authority-and-source-routing.md` and `references/legal-research-and-citation.md`.

## Invariants

- ENTITY FACT IN A COPY != ENTITY FACT IN THE CURRENT REGISTRY.
- LICENSE HELD != EVERY ACTIVITY AUTHORIZED.
- INTERNAL DELEGATION != LEGAL POWER TO BIND THE COMPANY.
- DECISION TAKEN != DECISION VALIDLY FORMED AND RECORDED.
- POLICY ISSUED != POLICY LAWFUL, COMMUNICATED AND ACCEPTED.

## 1. Entity

- Keep an entity fact map: legal form, deed of establishment and amendments, articles, domicile, business identification, shareholders and capital, board of directors and board of commissioners, and their terms of office. For each fact record the source document, the primary registry used to verify it, the check date and the evidence pointer. Document & Operations holds the records; Legal states which facts are current and verified.
- Treat a fact as VERIFIED only after a check against the primary registry or the current deed. Mark the rest UNVERIFIED with the verification owner.
- Flag events that need a deed, approval, registration or notification under the articles or the law (change of articles, directors, shareholders, capital or domicile). Verify the requirement and its timing at the primary source; do not state a period from memory.

## 2. Licenses and permits of the company

- Use the obligation map of `references/telecom-and-pdp.md` §1 for operator licenses and `references/regulatory-and-licensing.md` for other permits. Do not keep a second map.
- For each license or permit record: holder, scope (activity, service, area), conditions, periodic duties, renewal or update route, current status with evidence and check date, and the completion owner for any gap.

## 3. Authority and signature matrix

- Test whether each delegation of power to commit or sign is legally valid: the articles, any required board or shareholder approval, a power of attorney where needed, its scope, period and revocation, and who may sign which class of document.
- Solution models roles, permissions and segregation of duties as structure. Finance owns approval limits, values and segregation-of-duties control. Legal owns the legal validity of the delegation and the conditions for using it. Return gaps as typed impacts to the owner.
- `APPROVAL LIMIT IN A SYSTEM != POWER OF ATTORNEY`. A signature outside the verified power is a finding for the decision owner, not a matter Legal fixes by itself.

## 4. Corporate decisions

- For each decision that the articles or the law reserve to an organ of the company, check the organ, the form (meeting or circular resolution), notice, quorum and majority as the articles set them, minutes or deed, and any registration or notification. Verify every requirement at the articles and the current law; do not assume a quorum or majority.
- Record the decision, its legal basis, its evidence pointer and any follow-up filing in the register held by Document & Operations.

## 5. Internal policies as company obligations

- An internal policy can create duties of the company toward workers, users, customers or regulators, and duties of workers and users toward the company. Map each policy to: purpose, the legal source it implements or must respect, the duties it creates for each side, the evidence of communication and acceptance, and its review trigger.
- Check that a policy is lawful and consistent with the employment terms, the company regulations and the controlling external law. Gaps go to the policy owner as a finding with a corrective direction.
- Conformance of day-to-day work against a policy is assessed with `references/governance-compliance.md`. Compliance of workers and Users with their obligations is assessed with `references/employee-user-compliance.md`.

## 6. Corporate regulatory obligations as ISP and electronic-system operator

Treat these as obligations of the company. Legal owns applicability, the legal basis, currency and sanction exposure. Charges and taxes belong to Finance: rate, base, calculation, reporting and payment preparation. Legal holds only their regulation. Each item names its supporting owners. Rates, deadlines, sanctions and regulation numbers are not written in this Skill; read them in the LUNANET vault, or in the primary source when the vault has none.

| Obligation category | Legal checks | Supporting owners | Source pointer |
| --- | --- | --- | --- |
| Telecommunications operating charge (BHP) and universal service contribution (USO) | the regulation, its currency and sanction exposure | Finance, owner: rates, revenue classification, deductions, calculation, reporting and payment | Finance vault notes `kn-org-finance-revenue-classification` and `kn-org-finance-revenue-control`; do not copy their content or schedule |
| Annual operator report (LKO): general data and ISP service report | licenses and shareholders (fills); validity of the entity data and deeds; the regulation behind content filtering and resale; reporting channel and deadline rule | Project: lead; every other part is filled and checked by its owner, see the Project reference corporate-initiatives.md section 2 | vault note `kn-org-finance-revenue-control` (yearly reporting); regulator's current reporting rule and portal |
| Electronic-system registration (PSE) per system | registration trigger, updates, security, personal-data protection and fitness-test obligations | Engineering: security and test evidence; Document & Operations: system register; Project: schedule at release | `references/telecom-and-pdp.md` §4; details UNVERIFIED until checked |

- The Director holds the regulator portal accounts, submits reports and registers systems. Legal and the other Professionals read, analyze, draft and propose; they do not operate the portal or register a system.
- Verify the regulator's current name, mandate and reporting channel before relying on it (`references/telecom-and-pdp.md`, Verify current official sources).

## Output and boundaries

Return attributable findings, conditions, typed impacts and the decision owner for each item. Legal does not keep the corporate records (Document & Operations), calculate or pay charges (Finance), operate systems or portals (Engineering, Director), or approve corporate decisions (the competent organ or the Director).
