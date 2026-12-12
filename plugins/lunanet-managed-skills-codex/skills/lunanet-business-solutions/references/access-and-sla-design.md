# Access Technology Selection & Service-Level Design

Target-solution methods for connectivity and hosted services. Engineering supplies feasibility and actual parameters; Commercial owns the offer and any binding service commitment; Finance owns authoritative economics; Legal owns contractual service terms.

## Invariants

- TARGET SERVICE LEVEL != CONTRACTUAL COMMITMENT.
- FACILITY AVAILABILITY (power, cooling, building) != SERVICE AVAILABILITY (the customer's service at its measurement point).
- COVERAGE CLAIM != SITE FEASIBILITY.
- REDUNDANCY ON PAPER != INDEPENDENT FAILURE DOMAINS.

## 1. Access technology selection per site

1. Requirement record: site and address, bandwidth (committed and burst), symmetry, latency/jitter sensitivity, availability target, installation deadline, budget indication, duration.
2. Feasibility inputs from Engineering: nearest fiber distribution point and capacity, build distance and permit exposure, radio line-of-sight and spectrum constraints, satellite capacity and terminal constraints, existing infrastructure that can be shared or leased.
3. Compare options (fiber, fixed wireless, satellite GEO/low-earth-orbit, leased or shared third-party infrastructure, hybrid primary + backup) on: requirement fit, time to service, one-time and recurring cost drivers, availability achievable, operability and lifecycle risk.
4. Recommend with trade-offs; state what would change the choice. Prefer shared or leased passive infrastructure when it is equal-or-better on the requirement and avoids duplicate build.

## 2. Service-level design

- Define the service and its measurement point (customer edge, provider edge, hosting instance, facility).
- Translate the availability target into an allowed downtime budget per period (for example 99.5% ≈ 3.6 hours per month; 99.9% ≈ 43.8 minutes per month) and check it against the design: single points of failure, mean repair time including travel and spares, upstream dependencies.
- Choose the redundancy pattern that meets the budget: diverse path, second access technology, dual-homed upstream, power and hardware redundancy; verify that redundant elements do not share a failure domain.
- Specify exclusions and dependencies (planned maintenance, customer-side power, force majeure as defined by Legal) and the data needed to measure the level (from Engineering monitoring).
- Keep facility-level and service-level targets as separate specifications; a facility target never substitutes for a service target in any customer-facing specification.
- Output: target service-level specification per service family and option; Commercial decides what is offered and committed.
