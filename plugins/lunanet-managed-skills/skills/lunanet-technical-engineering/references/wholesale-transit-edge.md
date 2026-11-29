# Wholesale Transit and Edge Caching Engineering

Implementation and runtime methods for providing IP transit and connectivity to downstream access providers and for operating edge caching and content nodes. Extends the service-provider routing methods in `isp-network.md`. Vendor-neutral. Solution owns the target design and service levels, Commercial owns wholesale offers, Legal owns the obligations of providing upstream access to other providers, and Finance owns interconnection economics.

## Invariants

- SESSION ESTABLISHED != CUSTOMER PREFIXES VALIDATED.
- CACHE NODE ONLINE != TRAFFIC OFFLOADED.
- CONTRACTED CAPACITY != DELIVERED CAPACITY AT PEAK.
- DOWNSTREAM ISSUE REPORTED != FAULT LOCATED IN OUR NETWORK.

## 1. Downstream onboarding

- Technical intake per downstream provider: autonomous system, prefixes and their registry/route-origin records, addressing delegated by us if any, physical handover, capacity and redundancy requirement.
- Prefix filtering built from validated registry and route-origin data, max-prefix limits, refusal of bogons and invalid origins; filters regenerated automatically on change and reviewed before activation.
- Session design: full table, default only or partial routes per customer; communities offered for customer traffic engineering, blackholing and announcement control, documented for the customer.

## 2. Capacity and traffic engineering

- Per customer and per upstream: 95th-percentile and peak utilization, burst behavior, growth trend; augmentation trigger with lead time.
- Upstream mix and failover: diverse upstreams and exchanges, tested failover, traffic-engineering changes recorded with intent and verification.
- Exchange and peering: route-server and bilateral sessions with the same filtering discipline; peering ratio and offload measured.

## 3. Edge caching and content nodes

- Placement from traffic analysis (top content sources, peak hours, offload potential); node capacity for storage, throughput and power.
- Integration per content operator's published requirements: addressing, routing announcements, health checks, maintenance notifications.
- Measured offload ratio, cache hit rate and upstream savings; health monitored and failover to transit verified.

## 4. Operations and evidence

- Customer-facing troubleshooting: looking-glass style route and reachability checks, traceroute evidence from our edge, clear separation of in-network and beyond-network faults.
- Abuse and security: anti-spoofing at customer edges, DDoS mitigation options offered per customer, abuse contact handling.
- Service evidence per customer: availability of the handover, latency to defined points, utilization reports generated from monitoring data.
