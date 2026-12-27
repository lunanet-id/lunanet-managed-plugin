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

`Company Vault -> Current Official Regulatory Source where the vault has none -> Finance Calculation Basis -> Budget/Accrual/Accounting/Cash Treatment -> Payment Preparation/Control -> Reconciliation/Evidence -> Authorized Submission/Payment Process`

Do not hardcode a formula, rate, due date or license condition. For BHP and USO, use the LUNANET vault notes `20-knowledge/org/kn-org-finance-revenue-classification.md` and `20-knowledge/org/kn-org-finance-revenue-control.md` as written: revenue classes, rate, base, deductions, due dates and controls. Use the current official source for what the vault does not state.

## If applicability is unresolved

Do not guess. Calculate from the vault, or from the official source where the vault has none, and state the open point. Ask Legal only about the meaning of the regulation; the calculation continues.

Example professional pattern:

`If obligation X applies to period Y, the Finance calculation basis is [basis from the vault or the official source].`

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
