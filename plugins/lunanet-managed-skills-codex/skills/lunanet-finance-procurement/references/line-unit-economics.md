# Unit Economics per Business Line

Finance methods for measuring the economics of each LUNANET business line with the same definitions, so lines can be compared and priced. Extends the service unit economics in `telecom-charges-economics.md`. Solution and Engineering provide sizing and operating inputs, Commercial provides prices and volumes, and Finance owns the calculation and treatment.

## Invariants

- REVENUE != CONTRIBUTION.
- BOOKINGS != RECOGNIZED REVENUE.
- ALLOCATED COST != CAUSAL COST.
- PILOT ECONOMICS != STEADY-STATE ECONOMICS.

## 1. Common definitions

- Unit per line: subscriber, site, rack or kW, tenant, seat, monitored camera, protected asset or event volume, contract.
- Revenue per unit, direct cost per unit (capacity, licenses, platform, field and operator time, third-party services), contribution per unit and margin; shared costs allocated by a stated driver and shown separately.
- Recurring metrics: monthly recurring revenue, churn, net revenue retention, customer acquisition cost, acquisition payback, lifetime value with stated churn and margin assumptions.

## 2. Line-specific drivers

- Hosting and data center: cost per kW and per rack (power, cooling, space, depreciation), utilization of sold versus built capacity.
- Managed security and contact center: analyst or agent hours per unit at the tier's service level, platform cost per event volume or seat.
- Video surveillance and monitoring: storage and bandwidth per camera, operator time per alarm, field maintenance per site.
- SaaS: hosting cost per tenant and per active user, support cost, payment and channel fees.
- Rental and device-as-a-service: asset cost, depreciation period, residual value, refurbishment and loss rate, return on asset.
- Trading: gross margin, inventory turns, days of stock, working capital tied up; repair: cost per ticket and per unit repaired, warranty recovery.

## 3. Use

- Price floor per offer from direct cost and target contribution; bundle economics from component units.
- Line scorecard per period with trend; deviations explained by driver.
- Investment cases per line use the same definitions and state sensitivity to utilization and churn.
