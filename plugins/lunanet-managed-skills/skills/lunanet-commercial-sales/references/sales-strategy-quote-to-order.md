# Sales Strategy, Pipeline, CRM & Quote-to-Order

Method for planning and running sales: who to sell to and how, how opportunities move and are forecast, what the CRM must record, how an offer becomes a valid order, how key accounts are planned, how renewals and terminations are handled commercially and how sellers are enabled. Commercial owns the strategy, recommendations and customer-facing commercial conduct; it does not own solution truth, financial approval, contract meaning, system implementation or binding commitments.

## Invariants

- PIPELINE != REVENUE. FORECAST != COMMITTED REVENUE. WON != BILLED != RECOGNIZED.
- LEAD != QUALIFIED OPPORTUNITY. ACTIVITY VOLUME != PIPELINE QUALITY.
- RECOMMENDED PRICE / DISCOUNT != APPROVED PRICE / DISCOUNT. DRAFT OFFER != CUSTOMER COMMITMENT.
- SALES STRATEGY != SALES ENGINEERING. CRM REQUIREMENT != CRM IMPLEMENTATION.
- TARGET / QUOTA RECOMMENDATION != APPROVED TARGET / COMPENSATION.
- A LOST, HELD OR REJECTED OPPORTUNITY KEEPS ITS HISTORY AND REASON; NO STAGE IS ADVANCED WITHOUT ITS EXIT EVIDENCE.

## 1. Sales strategy and coverage

- Segment and account coverage: which segments, sites, industries and account tiers are served by which motion (direct, partner/agent, digital/self-service), based on evidence of need and capability fit.
- Sales motion per delivery model: recurring service, subscription/license, project/one-time and hybrid differ in qualification depth, offer content, acceptance and billing trigger; plan each motion separately.
- Target and quota planning: recommend targets from market evidence, pipeline capacity, historical conversion and capacity to deliver; approval and compensation stay with the authorized human function and Finance.
- Sales playbook: entry criteria, discovery questions, qualification basis, objection handling, required peer inputs and next commitment per motion.

## 2. Pipeline management and forecast

- Stage model with exit criteria, for example: lead → qualified → requirement captured → solution ready → offer issued → negotiation → order received (valid) → won / lost. Each exit needs evidence (decision maker reached, requirement record, solution basis, approved offer, valid order).
- Pipeline hygiene: owner, next step and date on every open opportunity; stale opportunities reviewed or closed with reason; duplicates merged without losing history.
- Metrics with denominator, population, source, window and units: stage conversion, velocity, cycle time, win rate, average value, coverage against target.
- Weighted forecast by stage and evidence, with forecast accuracy tracked against actual won orders; committed, best case and pipeline kept distinct.
- Pipeline review cadence and win/loss analysis that feeds offer, pricing, positioning and enablement.

## 3. CRM operations requirements

- Records and fields needed for decisions: account (legal entity, sites, service recipients), contacts with role and validity, lead, opportunity, activities, owner, stage and stage reason, competitors, requirement summary, offer reference, order reference, renewal date.
- Alignment with the administrative order record so that a won opportunity hands over complete data to administration without re-entry.
- Activity discipline: decisions and follow-ups logged against the opportunity; a field visit or check-in keeps evidence within permission and customer context.
- Reporting requirements for pipeline, forecast, renewal and expansion.
- These are business requirements; the technical owner implements the system behavior.

## 4. Quote-to-order (commercial)

- Offer strategy: value narrative, option structure, price position and negotiation room, validated against the solution basis and the Finance economics.
- Commercial readiness before the offer is issued: price, cost basis, tax treatment, timeline, vendor dependency, SLA, acceptance and terms confirmed by their owners; a standard catalog offer may pass on policy, a custom offer needs full validation; an offer with missing evidence stays held.
- Negotiation: concessions traded for value, each concession inside the approved authority; approval of price and discount by Finance and the authorized human function.
- Order follow-up: obtain the customer order, contract or approved acceptance and pass it to administration for order validity; the offer document itself is produced and controlled by Document & Operations.

## 5. Account planning

- Key account plan: customer objectives, current services, relationship map (decision makers, influencers, users), health, open issues, whitespace (adjacent needs with evidence), risks, planned actions and owners.
- Expansion only where adjacent need evidence exists; do not force every service into every account.

## 6. Renewal and termination (commercial)

- Renewal pipeline built from service expiry ahead of time; renewal proposal and customer decision after the technical and Finance reviews are available.
- Save and win-back: understand the reason for a termination request, offer a remedy only within approved authority, and record the outcome.
- Commercial changes (upgrade, downgrade, price, period, scope) follow the change case; the commercial decision is recorded before administration updates documents.

## 7. Sales enablement

- Materials, battlecards, reference stories and objection handling kept current with the accepted solution truth and approved claims; claims follow Legal & Compliance.
- Onboarding and coaching needs derived from win/loss and pipeline review findings.

## Interfaces

Business & Solutions (requirements, solution truth, service specification), Finance & Procurement (economics, approval, credit), Legal & Compliance (contracts, claims), Document & Operations (offer and order documents, administrative gates, renewal and termination cases), Technical & Engineering (system implementation, technical review), Design & Product UIUX (sales-facing experience), Project Management & Delivery (project delivery commitments).
