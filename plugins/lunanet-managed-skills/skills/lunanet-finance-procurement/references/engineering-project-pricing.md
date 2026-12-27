# Pricing of Engineering Projects

Additional pricing method for projects with equipment, installation, long operation or imported goods. The general build-up, bonds, retention and bid review are in `bid-pricing-and-cashflow.md`; investment appraisal in `technology-economics-modeling.md`; stock rules in `procurement-and-sourcing.md`. Quantities, failure data and life come from Business & Solutions and Engineering, dates from Project, contract meaning from Legal. Price approval stays with the authorized person.

## Invariants

- EXPECTED FAILURES != STOCK TO HOLD.
- MTBF != SERVICE LIFE.
- PROVISIONAL SUM IN THE CONTRACT PRICE != REVENUE EARNED.
- MILESTONE REACHED != INVOICE PAID.

## 1. Spare parts from MTBF

1. Inputs per item: number installed, operating hours per year, MTBF with source and conditions, horizon, repairable or not, repair turnaround, replenishment time, consequence of being without it, shelf life, price with date.
2. Expected failures over the horizon: `F = units × operating hours in the horizon / MTBF`. For example, 20 units that run continuously for 5 years (43,800 h) with MTBF 50,000 h give 17.5 failures. This is an average for budget, not a promise and not rounded per year before adding.
3. The formula holds for a constant failure rate. Parts that wear out, such as batteries, fans, filters, contacts and pumps, are planned by life or interval: `replacements = units × (⌈horizon / life⌉ − 1)`, plus random failures. Correct MTBF for temperature and load only with Engineering's basis. A catalog MTBF from a laboratory is optimistic for a harsh site; show a second case.
4. Stock to hold is a separate calculation. Demand during replenishment: `m = units × hours of replenishment / MTBF`. Take the smallest stock s for which the Poisson probability `P(X ≤ s) = Σ(k = 0..s) e^(−m) × m^k / k!` reaches the target. In the example with 90 days replenishment m = 0.86; 2 pieces give 94 % and 3 give 99 %. The target comes from the consequence, decided with the service owner, not from habit.
5. Repairable parts: use the repair turnaround for the pool, and price repair, transport and scrap share. Not repairable: price replacement for all of F.
6. Total: initial stock + replacements over the horizon − stock left at the end where it has value + storage, renewal of expired parts, transport and labor. Do not count the initial stock again in the replacements that it covers.
7. State what the warranty covers, and from which date. End of production: last purchase quantity or successor with its engineering cost.

## 2. Life-cycle cost

1. Fix the horizon, start date, service level, price basis, currency and what is excluded. Use the evaluation formula of the tender exactly when it gives one.
2. Rows per year: investment, energy, fuel, operation staff, inspection and preventive maintenance, corrective maintenance, spares, batteries and other mid-life replacements, licenses and communication, calibration, insurance, training, removal and residual value. Loss from downtime is shown separately when the customer supplies its value.
3. Present value: `LCC = Σ Ct / (1 + r)^t`. Nominal costs with a nominal rate, or real costs with a real rate; never mixed. The rate comes from the tender or the authorized finance basis.
4. Compare alternatives on the same function, horizon and service level. Show undiscounted total, present value and the year of large replacements. A choice that turns with a small change in one input is reported as sensitive.
5. Test at least energy price, failure rate, life of the battery and exchange rate.

## 3. Payment terms and cash flow

1. List each payment: event, percentage, condition, document, certifier, days to certification, days to payment, deductions (advance recovery, retention, tax withheld), security needed.
2. Receipt date = event + time to complete documents + certification + payment days + measured delay of this kind of customer. Use dates from Project's schedule, with the approval and test chain.
3. Costs by payment date to suppliers: deposit, before shipment, on delivery; import taxes; labor and partner. Large equipment is often paid before the milestone that earns it.
4. Monthly: opening cash + receipts − payments = closing cash. Report the lowest point, its month, how long it is negative, the financing cost and the source of funds.
5. Cases: base; milestone 1 and 2 months later; one repeated performance test; late payment. Give the change of the lowest point.
6. Propose terms that match cost: advance against guarantee, payment at factory test or delivery, monthly progress, split of the last payment. A payment tied to an event that depends on others is a named risk. Commercial negotiates, Legal reads the terms.
7. Partner terms: a "paid when paid" rule or a retention passed down needs Legal's reading and the partner's ability to carry it.

## 4. Provisional sum, contingency and allowances

- A **provisional sum** is fixed by the employer for work not yet defined. Carry the exact amount from the documents, unchanged, in its own row. It is used only on instruction and paid by the rule of the contract, including the allowed overhead and profit. Do not count it as certain turnover, margin or cash; show results with and without it.
- **Contingency** is our cost reserve for identified risks: per risk probability, cost effect and basis, or an approved range method. It stays visible internally and is not put into quantities.
- An **allowance or prime cost item** is a price for a defined item whose final choice is open. State assumed price and how the difference is settled.
- Unclear label in the bill: ask a clarification before pricing, and record the assumption used.
- Undefined work inside a lump sum is a risk of ours. Price it, exclude it openly where the tender permits, or raise it as a question.

## 5. Imports and exchange rate

1. Landed cost per item: price and currency, delivery term with place, freight, insurance, then import duty, import value-added tax, income tax on import, handling, inspection, certificate, inland transport, storage and delay reserve. Classification code, origin and rates come from the current official sources on a recorded date; confirm the code with the customs broker or authority. Recoverable taxes are cash, not cost.
2. For the item itself, check import rules, device certification and local content consequence before relying on it. The company's own licenses are not a check here.
3. Rate: name the source, date and type (buying, selling, tax rate for customs). Use one rate table for the whole model, separate from tax rates.
4. Exposure = payments in foreign currency − receipts in the same currency, per month. From offer validity to payment the rate can move: show the result at rates changed by a stated step both ways, with the basis of that step.
5. Options with cost: price in the currency of cost, adjustment clause, short validity, early purchase, forward contract through the bank. The authorized person chooses; Legal checks the currency rules and the clause.
6. Supplier quotes: validity at least to the expected award, otherwise the gap is a named risk.

## 6. Checks, stop conditions and output

- Check: quantities equal the bill and the drawings; each obligation has a price row; no item twice; units and horizons agree; failures and stock are separate; formulas recalculated independently; totals equal the price schedule; inputs with source and date.
- Leave the result open when MTBF, quantity, term or rate is missing and governs; name who supplies it. Do not replace it with an invented figure.
- Output: price build-up addition, spare list with failures and stock, life-cycle table, cash curve with lowest point, provisional sums, import and rate exposure, sensitivities, assumptions, and decisions for the authorized person.
