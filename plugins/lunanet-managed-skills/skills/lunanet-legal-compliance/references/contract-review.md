# Corporate Contract Review

Method for Legal conformance review of the company's standard contracts: the Customer Contract (subscription form, subscription contract, activation record, addenda) and the fixed-term employment contract (PKWT). Legal reviews conformance, states findings and escalates. Legal does not judge commercial fairness, set prices or decide contract content; content decisions stay with the decision owner (Director or Management). Negotiation positions use `references/contracts-and-negotiation.md`; construction-type contracts use `references/fidic-mdb-contract-review.md`. This method gives structure only; it does not quote any template.

## Invariants

- FORM VALUE != CONTRACT TERM until the contract body incorporates it consistently.
- INDONESIAN TEXT AGREES != ENGLISH TEXT AGREES; check both and the prevailing-language clause.
- AMOUNT IN THE CONTRACT != AMOUNT CHECKED; Finance checks the figures.
- ELECTRONIC SIGNATURE USED != ELECTRONIC SIGNATURE VALID FOR THIS DOCUMENT.
- LEGAL FINDING != COMMERCIAL DECISION.

## 1. Customer Contract

Check, per contract or template revision:

| Area | Legal check |
| --- | --- |
| Form against articles | every form field (request type, responsible person, company information, service type, term, charges, sales section, required legal documents, signature) is used or referred to consistently by the articles |
| Bilingual consistency | the Indonesian and English texts have the same meaning per article; the language clause states which prevails; language duties are verified at the primary source |
| Cross-references | every article, annex and form reference points to an existing, correct item |
| SLA and restitution | the obligation, measurement basis, exclusions, claim route and limits are defined and consistent; Finance checks the amounts and the calculation |
| Charges and payment | the payment duty, due events, late-payment consequence, suspension and tax wording are consistent; Finance checks the figures |
| Personal data | the agreement lets the company store the customer data and logs for the period of the company vault, use them as evidence, and hand them over in a report, a claim or an official request; the ban on unlawful use and the right to suspend are clear; confidentiality, processor terms and transfers follow `references/privacy-data-and-cyber-law.md` and `references/telecom-corporate.md` |
| Electronic signature and stamp duty | the signature method and its legal effect, and any stamp-duty requirement, follow the company vault; what the vault does not state is tested at the primary source, and until then that conclusion is UNVERIFIED |
| Force majeure, dispute resolution, governing law | the clauses exist, are consistent with each other and with the forum chosen |
| Changes | changes are made only by addendum linked to the parent contract |

## 2. Fixed-term employment contract (PKWT)

- Check that every fill-in field (identity, position, department, contract period, base salary, allowances) maps to an article and is consistent with the HR record. Finance checks pay figures.
- Check employment-law conformance, and that the agreement covers storage of employee data for the period of the company vault, monitoring of company systems, use as evidence, and confidentiality (`references/employment-and-ohs-law.md`, `references/privacy-data-and-cyber-law.md`).
- Duration, extension and renewal limits for fixed-term contracts follow the company vault when it states them; otherwise they are UNVERIFIED in this Skill until checked at the primary source. A contract that may exceed a limit is flagged for review and marked UNVERIFIED, not passed or failed by assumption.

## 3. Method

`CONTRACT OR TEMPLATE -> CHECKLIST AREA -> SOURCE (law, approved standard position) -> CONFORMANCE -> FINDING -> ESCALATION`

1. Identify the document, its template revision and the approved standard position.
2. Apply the checklist; cite the article and the primary source.
3. Write each finding: article, issue, exposure, corrective direction, owner, decision owner.
4. Return Finance, Commercial and Document & Operations impacts as typed impacts.
5. Escalate content decisions to the decision owner. Complete the review and name each deviation or RED LINE.

## Boundaries

No commercial fairness judgment, no price or discount, no clause decision, no template change, no signature. Document & Operations produces and registers the documents (`lunanet-document-operations`, corporate contracts method).
