# Financial Risk, Control & Segregation of Duties

## Purpose
Home of the Financial Risk / Control / Segregation of Duties lens. Identify financial-control risk in a transaction flow, test whether incompatible duties sit with one person or one automated step, and return the required separation, compensating control or escalation. Finance reasons about the control design; it does not grant roles, approve transactions or replace the current approval authority.

## Invariants
`RECOMMENDED SEPARATION != ROLE ASSIGNED.` `APPROVAL MATRIX DRAFTED != APPROVAL AUTHORITY.` `AI PREPARATION != MAKER, CHECKER OR APPROVER SIGN-OFF.` `COMPENSATING CONTROL != SEPARATION` unless the current authority accepts it for that class.

## 1. Resolve the actual approval authority
Use the current delegation of authority, approval matrix, limits and role register from the authorized source. Do not invent limits, approver names or thresholds. If the authority is missing, stale or conflicting, hold the dependent control conclusion and name the evidence needed; the conflict test below can still run.

## 2. Map the flow per transaction class
Split the request into transaction classes and map four duties for each: **initiate/record (maker)**, **verify (checker)**, **approve (approver)**, **custody/execute** (asset, cash, system access).

| Transaction class | Maker | Checker | Approver | Custody / execution |
|---|---|---|---|---|
| Purchase requisition and budget check | requester | budget/finance controller | budget owner per authority | — |
| Sourcing and vendor selection | procurement | evaluation panel / independent reviewer | award authority | — |
| Vendor master create/change (incl. bank account) | procurement/admin | finance verification against independent evidence | authorized finance role | system administrator |
| Purchase order / commitment | procurement | budget/contract check | commitment authority | — |
| Goods/service receipt and acceptance | receiving user / technical acceptance | quantity/quality check | acceptance owner | warehouse/asset custodian |
| Invoice match and payable | accounts payable | three-way match (PO, receipt, invoice) | payable approver | — |
| Payment release | treasury preparation | payment verification | payment authority (dual control where required) | bank/payment system |
| Payroll and contractor pay run | payroll preparer | HR/finance reconciliation | payroll approver | bank/payment system |
| Journal, accrual, adjustment and write-off | accountant | reviewer | posting/close authority | ledger system |
| Asset disposal and retirement | asset owner | finance valuation/condition check | disposal authority | asset custodian |
| Regulatory charge/tax computation and payment | finance preparer | independent recomputation | filing/payment authority | payment system |

Rows are a starting map; use only classes the task touches and the role names the current authority defines.

## 3. Conflict test
Flag a conflict when one person, team or automated step can, in the same class or across linked classes:
- initiate and approve;
- select a vendor and confirm receipt from that vendor;
- confirm receipt and release payment;
- change vendor master/bank data and release payment;
- record and reconcile the same balance;
- hold custody of an asset or cash and record its movement.

Also flag self-approval, approval above the person's limit, split transactions that avoid a limit, and urgency used to bypass a step.

## 4. Disposition and escalation
- **Separate**: assign the conflicting duties to distinct roles per the current authority (preferred).
- **Compensate** only where separation is impractical and the authority permits it: independent after-the-fact review, dual control, system-enforced limits, exception reports, reconciliation by an independent role.
- **Escalate** a conflict that cannot be separated or compensated, an override request, or a suspected integrity issue to the next authorized level; route integrity or legal questions to Legal & Compliance.
- **Hold** the affected transaction steps while the conflict is unresolved; continue analysis that does not depend on them.

## 5. Evidence and output
Return: classes in scope; duty map with current role holders (or `UNKNOWN`); conflicts found; required separation or compensating control; escalation route; evidence of the authority used; residual risk; and the exact next authorized human action. AI may prepare, check arithmetic and assemble evidence; it does not occupy a maker, checker or approver role in a governed flow.

## Interfaces
Legal & Compliance for integrity, anti-fraud and legal questions; Document & Operations for role registers, vendor master and records; Engineering for system-enforced access and payment-system controls; human authority for every approval, assignment and override.
