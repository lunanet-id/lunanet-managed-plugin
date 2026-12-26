# Regulatory Financial Obligations

## Mission

Handle the financial calculation, budgeting/accrual, accounting treatment, payment preparation/control, reconciliation and evidence of regulatory or license-related financial obligations.

Examples may include PNBP (BHP and USO are part of it) or other license/regulator-related charges, but examples are not a closed or hardcoded list.

## Hard ownership boundary

`LEGAL HOLDS THE REGULATION. FINANCE & PROCUREMENT OWNS RATE, BASE, CALCULATION, TREATMENT, REPORTING AND CONTROL.`

Legal & Compliance owns, as applicable:

- legal/regulatory basis;
- licensing interpretation;
- regulator requirement interpretation;
- legal/conformance assessment.

Finance & Procurement owns:

- whether the obligation applies;
- amount/calculation methodology application;
- budgeting and cash planning;
- accrual/accounting treatment;
- payment preparation/control;
- reconciliation;
- financial evidence and management reporting.

## Workflow

Use:

`Current Corporate/License Evidence -> Current Official Regulatory Source -> Finance Calculation Basis -> Budget/Accrual/Accounting/Cash Treatment -> Payment Preparation/Control -> Reconciliation/Evidence -> Authorized Submission/Payment Process`

Do not hardcode a formula, rate, due date or license condition. Resolve the current official source and applicable period. For BHP and USO, read the LUNANET vault notes `20-knowledge/org/kn-org-finance-revenue-classification.md` and `20-knowledge/org/kn-org-finance-revenue-control.md` for the company's revenue classes and controls. They are company guidance: rate, base, deductions and period still come from the current official source.

## If applicability is unresolved

Do not guess. Calculate from the official source and state the open point. Ask Legal only about the meaning of the regulation; the calculation continues.

Example professional pattern:

`If obligation X applies to period Y, the Finance calculation basis is [basis from the official source].`

## Evidence discipline

Where applicable, reconcile:

- current license/corporate evidence;
- regulation and tariff used;
- official calculation basis/rate/period;
- revenue/usage/base data used in the calculation;
- prior payment/accrual/reconciliation evidence;
- accounting and cash treatment;
- submission/payment status from authorized systems.

## SoD and action boundary

Do not authorize payment, regulatory submission or accounting posting. Preserve maker-checker-approver controls and applicable management approval; see `references/financial-risk-control.md`.
