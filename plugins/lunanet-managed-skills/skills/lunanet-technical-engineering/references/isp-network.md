# Service Provider Network Engineering

Implementation, runtime and evidence methods for operating as an Internet access provider: inter-domain routing, addressing, access networks and usage assurance. Vendor-neutral; deepen with the current documentation of the actual platform. Solution owns the target design, Commercial owns product and fair-usage policy, Legal owns applicability of regulatory obligations.

## Invariants

- ROUTE ANNOUNCED != ROUTE AUTHORIZED != ROUTE VALIDATED BY PEERS.
- ADDRESS ASSIGNED != ADDRESS TRACEABLE TO A SUBSCRIBER AT A POINT IN TIME.
- USAGE ANOMALY != CONFIRMED UNAUTHORIZED RESALE.
- PLANNED CAPACITY != MEASURED UTILIZATION.

## 1. Inter-domain routing and addressing

- **Upstream and exchange connectivity:** per-neighbor policy (accepted and announced prefixes, max-prefix, communities, local preference/MED/prepending for traffic engineering); document intent per neighbor; verify with the received/advertised tables, not with the configuration alone.
- **Routing security:** route-origin authorizations for every announced prefix with correct max-length; route-origin validation on received routes with an explicit policy for invalid routes; registry route/AS-set objects kept consistent with announcements; anti-spoofing at customer and peering edges; adopt the routing-security community actions where applicable. Re-verify after any prefix, origin or upstream change.
- **IPv6:** dual-stack as the default target for access and hosting; prefix plan per site/customer class (delegation size, reverse DNS, ICMPv6 and neighbor-discovery protection); verify end-to-end reachability and fallback behavior, not only address assignment.
- **Shared IPv4 (CGNAT):** port-block allocation, session and allocation logging with time synchronization, retention from the company vault (from Legal when the vault does not state it), a lock for a case, and a tested lookup path from (public address, port, time) to subscriber; capacity per translation pool; application compatibility exceptions recorded.
- **DNS resolution service:** resolvers in the provider's own address space, redundant and monitored; mandatory filtering lists applied and refreshed through a verified, logged update path; customer and server configuration verified to use the provider resolvers where required.
- **DDoS and abuse:** detection thresholds, remote-triggered blackhole and flow-specification paths agreed with upstreams, scrubbing or upstream-mitigation options, customer-notification hook; exercise the path before it is needed.

## 2. Access network engineering

- **Fiber (FTTx/PON):** OLT/port and splitter planning, optical budget per path (launch power, splitter and splice/connector loss, margin), distribution-point capacity and homepass/homeconnect records, OTDR or power-meter acceptance per drop, as-built outside-plant records tied to the inventory, ONT provisioning and service profile, fault isolation from OLT to ONT.
- **Fixed wireless (PtP/PtMP):** line-of-sight and Fresnel clearance, link budget and fade margin, channel and interference plan, licensing/frequency constraints from Legal, alignment and acceptance readings recorded.
- **Satellite (GEO VSAT and low-earth-orbit):** latency and jitter profile per application, weather/rain-fade margin, contention and capacity commitments of the capacity provider, terminal installation acceptance, and the fair-usage or volume model from the product definition.
- **Backup and diversity:** independent path, power and upstream where the service level requires it; failover tested and timed.

## 3. Usage assurance, unauthorized-resale signals and fair-usage enforcement

- Collect signals per subscriber/service: sustained utilization profile, concurrent session/device counts, NAT/TTL indicators of downstream sharing, unexpected DHCP/PPPoE fan-out, traffic resembling distribution to many end-users, location or topology inconsistent with the contracted site.
- Score anomalies against the product definition and contracted use; route candidates to the commercial/compliance case path with evidence. Engineering never concludes that resale is unauthorized and never disconnects without the authorized decision.
- Implement fair-usage policies exactly as defined by the product owner (thresholds, shaping, notification, reset period); verify enforcement and customer-visible effect; keep enforcement logs.

## 4. Service operations and evidence

- Monitoring per service: availability, latency/loss to defined measurement points, optical/RF levels, capacity utilization; alarms mapped to services and customers.
- Service-availability evidence: measured per service with defined measurement point, maintenance windows and exclusions, so availability reports can be produced from monitoring data rather than estimated.
- Capacity: utilization trend per upstream, backbone link, OLT/PON, wireless sector and translation pool; trigger thresholds for augmentation with lead time.
- Incident evidence: timeline, affected services/customers, cause evidence, restoration and preventive action, handed to Document & Operations for the incident report.

## 5. BGP diagnosis

Vendor-neutral; take the commands from the current platform reference.

1. Fix the exact object: neighbor, address family and routing instance (VRF).
2. Read the session state and the reason for the last reset before touching anything, and record them.
3. Follow the state. Not reaching the neighbor: reachability, source address, port and filtering. Connected but not established: AS number, authentication, capabilities and timers. Established but routes missing: received, accepted and advertised tables, policy, prefix limit and next hop.
4. Reset a session only inside an authorized change window, after the evidence is recorded.
