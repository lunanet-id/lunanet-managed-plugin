# Telecom Regulatory Charges & Service Unit Economics

Finance methods for an access, hosting and digital-services provider. Finance owns the regulatory charges; Legal holds the regulation; Engineering and Business & Solutions supply technical quantities; Commercial supplies price, volume, churn and revenue assumptions.

## Invariants

- REVENUE COLLECTED BY A PARTNER != REVENUE OUTSIDE THE CHARGE BASE (follow the vault).
- ESTIMATED CHARGE != FILED OR PAID CHARGE.
- AVERAGE COST != COST TO SERVE A SPECIFIC SITE OR SEGMENT.

## 1. Regulatory charges

- Identify each charge (rate, base, period, due date, deductibles) from the vault, or from the current official source where the vault has none (see `references/regulatory-financial-obligations.md`).
- Build the charge base from the general ledger by revenue line, including revenue from services sold through partners where the provider must book it; reconcile with the subscriber/partner register from Document & Operations.
- Calculate, accrue, review and prepare payment and reporting; keep the calculation and evidence; segregate preparation from approval and payment.

## 2. Service unit economics

- Cost structure per service and access technology: access build (per homepass, per connected site, per radio sector, per satellite terminal), recurring access and capacity (upstream transit per Mbps, satellite capacity, leased infrastructure), operations and support, customer acquisition, billing and collection, regulatory charges.
- Unit metrics: cost to serve per subscriber/site, average revenue per user, contribution margin, payback per area or project, utilization of built capacity (homepassed versus connected, port and link utilization).
- Use utilization to evaluate expansion versus sharing or leasing passive infrastructure.
- Sensitivity on price, churn, utilization and exchange rate; label all non-authoritative inputs as assumptions.

## 3. Service-level economics

- Expected cost of redundancy versus expected service credits and penalties; provisioning of credits and penalties per contract terms confirmed by Legal.
