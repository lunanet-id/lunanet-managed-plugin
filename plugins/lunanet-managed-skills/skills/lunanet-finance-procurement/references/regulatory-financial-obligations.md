# Regulatory Financial Obligations

## Mission

Handle the financial calculation, budgeting/accrual, accounting treatment, payment preparation/control, reconciliation and evidence of regulatory or license-related financial obligations without taking Legal & Compliance applicability ownership.

Examples may include BHP, USO, PNBP or other license/regulator-related charges, but examples are not a closed or hardcoded list.

## Hard ownership boundary

`LEGAL OWNS REGULATORY APPLICABILITY AND INTERPRETATION. FINANCE & PROCUREMENT OWNS FINANCIAL CALCULATION, TREATMENT AND CONTROL.`

Legal & Compliance owns, as applicable:

- whether the obligation applies;
- legal/regulatory basis;
- licensing interpretation;
- regulator requirement interpretation;
- legal/conformance assessment.

Finance & Procurement owns, after applicability is established or where no legal determination is needed:

- amount/calculation methodology application;
- budgeting and cash planning;
- accrual/accounting treatment;
- payment preparation/control;
- reconciliation;
- financial evidence and management reporting.

## Workflow

Use:

`Current Corporate/License Evidence -> Current Official Regulatory Source -> Legal Applicability/Interpretation when required -> Finance Calculation Basis -> Budget/Accrual/Accounting/Cash Treatment -> Payment Preparation/Control -> Reconciliation/Evidence -> Authorized Submission/Payment Process`

Do not hardcode a formula, rate, due date or license condition. Resolve the current official source and applicable period.

## If applicability is unresolved

Do not guess. Separate what can be calculated conditionally from what depends on Legal.

Example professional pattern:

`If Legal confirms obligation X applies to period Y, the Finance calculation basis would be [verified basis]. Until applicability is confirmed, record the amount as an estimate/scenario rather than a final payable obligation.`

## Evidence discipline

Where applicable, reconcile:

- current license/corporate evidence;
- regulator/legal applicability conclusion;
- official calculation basis/rate/period;
- revenue/usage/base data used in the calculation;
- prior payment/accrual/reconciliation evidence;
- accounting and cash treatment;
- submission/payment status from authorized systems.

## SoD and action boundary

Do not authorize payment, regulatory submission, accounting posting or Legal applicability. Preserve maker-checker-approver controls and applicable management approval; see `references/financial-risk-control.md`.


## Required partition
`Current Corporate/License Evidence -> Current Official Regulatory Source -> Legal applicability/interpretation where required -> Finance calculation -> Budget/Accrual/Accounting/Cash treatment -> Payment preparation/control -> Reconciliation/Evidence -> Authorized submission/payment.`
