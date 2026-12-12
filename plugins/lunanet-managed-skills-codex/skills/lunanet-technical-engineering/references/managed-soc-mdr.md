# Managed SOC / MDR Engineering

Implementation and runtime methods for operating security monitoring, detection and response as a managed service for many customers. Vendor-neutral; deepen with the current documentation of the actual platform. Solution owns the service tier and target design, Legal owns data-processing and notification obligations, Commercial owns the offer, Document & Operations owns incident records, and the customer's own authority decides containment actions on customer assets unless the contract delegates them.

## Invariants

- ALERT != INCIDENT != CONFIRMED BREACH.
- LOG RECEIVED != LOG PARSED, NORMALIZED AND SEARCHABLE.
- DETECTION RULE DEPLOYED != DETECTION RULE VALIDATED.
- CONTAINMENT RECOMMENDED != CONTAINMENT AUTHORIZED.
- TENANT DATA COLLECTED != TENANT DATA ISOLATED.

## 1. Onboarding and ingestion

- Per-tenant asset and log-source inventory: identity, endpoint, network edge, cloud control plane, email, critical applications; owner and criticality per source.
- Collection path per source (agent, syslog/forwarder, API pull), time synchronization, parsing and normalization to a common schema; volume baseline (events per second, daily volume) recorded for sizing and cost.
- Ingestion health: silent-source detection, parser-failure rate, lag; a source that stops sending is itself an alert.
- Tenant isolation: separate indexes/partitions or enforced tenant tags, per-tenant access control for analysts, no cross-tenant query by default; retention per tenant from the contract and Legal's obligation basis.

## 2. Detection engineering

- Detection content mapped to an attack-technique framework and to the tenant's threat profile; coverage matrix shows what is and is not detected.
- Rule lifecycle: hypothesis → rule → test with recorded or simulated events → tuning for false positives → deployment → periodic revalidation; every rule carries owner, version, data dependencies and expected severity.
- Threat intelligence: indicator feeds with source, confidence and expiry; indicators expire rather than accumulate.
- Use-case acceptance with the tenant: which scenarios are covered, which are excluded, which data is missing.

## 3. Triage, investigation and response

- Severity model with objective criteria; triage steps per alert class; enrichment (asset, identity, intelligence) before escalation.
- Playbooks (SOAR or manual) per scenario with explicit decision points; any action on customer assets (isolate host, disable account, block address) requires the authorization defined in the contract or a live customer approval, recorded with time and approver.
- Escalation and notification timers per severity; notification content separates facts, assessment and recommendation.
- Evidence handling: preserve raw events, timeline and analyst notes with integrity (hash, time source); hand to Document & Operations for the incident report and to Legal when a personal-data or regulated incident is suspected.

## 4. Service operations and evidence

- Measured indicators per tenant: mean time to detect, acknowledge and respond, alert volume and false-positive rate, coverage gaps, source health.
- Analyst capacity: alerts per analyst-hour by severity, shift coverage, queue age; feed into sizing and cost.
- Periodic tenant report generated from platform data, not estimated; exclusions and missing sources stated.
- Platform self-protection: analyst access with strong authentication and logging, separation between platform administration and tenant investigation, tested backup of detection content and case history.
