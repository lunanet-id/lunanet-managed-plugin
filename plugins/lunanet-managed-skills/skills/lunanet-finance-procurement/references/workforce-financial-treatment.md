# Workforce Financial Treatment

## Purpose
Model workforce cost and apply its accounting, tax and social-security treatment, then reconcile it, for employees, contractors and partner-labelled workers. Finance owns the cost model and financial treatment. Legal & Compliance owns the classification of the working relationship; HR Management owns HR decisions and the HR system of record; payroll execution and payment are authorized human actions.

## Invariants
`CONTRACT LABEL != LEGAL CLASSIFICATION.` `PAYROLL CALCULATED != PAYROLL RECONCILED.` `PAYROLL PREPARED != PAYROLL APPROVED / PAID.` `ACCRUED != PAID.` `ESTIMATED WITHHOLDING != FILED LIABILITY.`

Do not embed tax rates, contribution rates, wage floors, caps or filing deadlines; resolve them from the current authority for the period. For social security (jaminan sosial), read the programs, contribution rates, caps and deadlines in the LUNANET vault first; use the official source where the vault has none.

## Method

### 1. Cost components
Build the cost per person or group and period from the HR and contract data the user gives: fixed pay, variable pay and allowances, overtime, benefits in cash and in kind, employer social-security and pension contributions, severance or long-service obligations where they accrue, contractor fees, reimbursements and agency or partner margins. State unit, period, headcount basis and source for each component.

### 2. Classification input from Legal
The treatment depends on the legal classification of the relationship (employee, fixed-term employee, independent contractor, partner/vendor personnel, outsourced labour). The contract name or label does not decide it; Legal determines the classification under the applicable law. When the facts suggest a mismatch (for example a "mitra" who works fixed hours under company supervision with company tools and fixed monthly pay), request the classification from Legal & Compliance and do not assume either outcome.

Until Legal decides, present the treatment **conditionally**, one branch per plausible classification, and show the financial difference between branches: withholding mechanism, employer contributions, benefit and severance accruals, VAT or invoice treatment of contractor fees, and exposure from a past misclassification (back contributions, withholding shortfall, penalties on a basis set by Legal) as a range or as `UNKNOWN` where the basis is missing.

### 3. Tax and social-security treatment
For each branch apply the current rules for the period: income-tax withholding on employees or on contractor fees, employer and employee contributions, deductibility, benefit-in-kind treatment and any invoice tax on contractor services. Use `references/tax.md` for the tax-treatment discipline. Label results `PRELIMINARY CALCULATION` or `SUBJECT TO CURRENT AUTHORITY VERIFICATION` when the rule, rate or classification is not yet confirmed.

### 4. Accrual and reporting
Recognize workforce cost in the period the service is rendered: accrue earned but unpaid pay, bonuses, leave, contributions and severance or long-service obligations per the current accounting authority; capitalize labour only where it is directly attributable to an asset under `references/accounting-and-reporting.md`. Allocate cost to cost centres, projects or business lines on a stated basis.

### 5. Reconciliation
Before a payroll period is treated as closed, reconcile:
- payroll register to the HR headcount and contract master (joiners, leavers, changes);
- gross-to-net in the register to the general-ledger postings by account and cost centre;
- net pay in the register to the actual bank transfers or payment-system records;
- withholding and contributions computed to the amounts declared and paid, by period;
- contractor invoices to contracts, timesheets or acceptance;
- accrual balances to subsequent payment.

Classify differences as timing, missing or duplicate item, rate or classification error, or evidence gap; quantify only from evidence and route each to its owner. A calculated payroll is not reconciled until these checks are done.

## Output
Workforce cost by component and period; treatment per classification branch; accrual and reconciliation status; exposure and uncertainty; typed impacts (LEGAL / COMPLIANCE IMPACT for classification, HR route for data or decision gaps); and the next authorized human action (payroll approval, payment, filing, posting).

## Exclusions and SoD
No legal classification, HR decision, payroll execution, payment, filing or posting. Payroll preparation, verification and approval are separate duties; see `references/financial-risk-control.md`.
