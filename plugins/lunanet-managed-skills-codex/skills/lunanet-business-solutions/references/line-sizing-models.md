# Sizing Models for Service Lines

Solution sizing methods for the newer service lines. Outputs feed the solution design, the bill of quantities, Finance economics and Engineering capacity plans. Inputs and assumptions are stated with their source; Engineering verifies with actual measurements after deployment.

## Invariants

- AVERAGE LOAD != PEAK LOAD.
- SIZED CAPACITY != PROVISIONED CAPACITY != MEASURED CAPACITY.
- ASSUMPTION != MEASURED INPUT.

## 1. Contact center

- Inputs per channel and interval: contact volume, average handle time, target service level and answer time, shrinkage, concurrency for messaging.
- Voice agents from an Erlang-C type calculation per interval with the target service level, then divided by (1 − shrinkage); messaging agents from concurrent sessions per agent; bot containment applied only from measured or piloted rates.
- Trunks/lines from peak simultaneous calls including queued calls; licenses per peak logged-in agents.

## 2. Managed security monitoring

- Event volume per source type (events per second at average and peak), retention days, searchable versus archive tiers → ingestion and storage capacity.
- Alert volume after tuning, minutes per alert by severity → analyst hours per shift; coverage model (business hours, extended, 24×7) → headcount with leave and training allowance.

## 3. Video surveillance

- Per camera: bitrate × recording hours/day × retention days → storage, plus redundancy overhead; live-view and export bandwidth per site; uplink for cloud recording.
- Analytics: processing per stream at the target frame rate; alarm volume per site → operator capacity.

## 4. Hosting and data center

- Per rack: IT load in kW, power density class, redundancy (N, N+1, 2N) → upstream electrical and cooling capacity; space units; cross-connects.
- Compute/accelerator hosting: power and cooling per node, network fabric bandwidth, storage throughput.
- Facility availability and service availability sized and reported separately.

## 5. SaaS and platforms

- Tenants, active users, transactions per second at peak, data growth per tenant → compute, database, storage and bandwidth tiers; headroom factor stated.

## 6. Output

- Sizing sheet with inputs, sources, formulas, results, headroom and sensitivity to the two most uncertain inputs; verification points after go-live handed to Engineering.
