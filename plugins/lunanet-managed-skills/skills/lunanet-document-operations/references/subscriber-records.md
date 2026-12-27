# Subscriber & Partner Records and Service Evidence

Records and evidence methods for an access and hosting provider. The company vault states which records are kept and how long; Legal advises on what it does not state; Finance owns revenue and charges; Engineering owns the measured data; Commercial owns partner and customer relationships.

## Invariants

- RECORD EXISTS != RECORD RECONCILED.
- MEASURED AVAILABILITY != REPORTED AVAILABILITY until the report is reconciled to monitoring data.

## 1. Subscriber and service register

- One register entry per active service: customer and legal entity with identity, deed, registration and person in charge, site, service and product version, access technology, activation and effective date, sales or partner channel, status (active, suspended, terminated) with dates.
- Reconcile periodically against: network/provisioning inventory (every active service has a provisioned resource and vice versa), billing (every billable service is invoiced), and partner reports.
- Differences become exception records with owner and due date; never edited away.

## 2. Partner and reseller records

- Per partner: cooperation agreement and its validity, authorized products and areas, address/number resources used (provider-owned), reporting obligation and cadence.
- Per period: partner-reported subscribers and revenue versus network evidence (sessions, addresses, provisioned services) and invoicing; variances above tolerance raised as cases to Commercial and Legal.
- Keep the evidence trail ready for regulator or auditor inspection.

## 3. Licenses, permits and obligation calendar

- Register of licenses, permits, numbering/address resources, certifications and cooperation agreements: issuer, scope, validity, renewal lead time, conditions, responsible function, evidence of compliance.
- Calendar of periodic reports and payments with their evidence status (prepared, submitted, acknowledged); content comes from the owning domain.

## 4. Service evidence pack

- Per customer or contract and period: availability report from monitoring data with measurement point and exclusions stated, incident list with reports (timeline, cause, restoration, prevention), changes performed, acceptance and activation documents.
- Facility-level figures (power, cooling) and service-level figures are labeled and reported separately.
- Packs are versioned, reproducible from source data and released only after the owning domain confirms the figures.

## 5. Audit and inspection packaging

- Index of requested items mapped to record locations; evidence extracted with provenance; gaps listed explicitly rather than filled; redaction per Legal instructions.
