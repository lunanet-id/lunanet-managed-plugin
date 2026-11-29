# HLD Pack — Infrastructure and Connectivity

## Navigation
1 Network Architecture
2 Cloud Architecture
3 System / Infrastructure Architecture
4 Physical Infrastructure Architecture

## 1. Network Architecture
**Trigger:** connectivity, LAN/WAN/WLAN, inter-site, carrier/interconnect, segmentation, bandwidth or network-resilience requirements are material.  
**Inputs:** sites/users/devices/traffic, service requirements, current topology, constraints, security/availability needs.  
**HLD decisions:** WAN/LAN/WLAN topology; routing/connectivity model; high-level addressing including IPv4/IPv6 requirement; segmentation; QoS intent; bandwidth/capacity; dedicated vs contended service model when material; BOD/burst requirement when material; carrier/interconnect and access/last-mile dependency; primary/backup/provider diversity; network-security dependencies; demarcation/responsibility. For Wi-Fi, explicitly distinguish coverage from capacity and state site-survey, attenuation, user/device density, concurrency and environmental assumptions when they materially affect the design. For access/distribution infrastructure, define material uplink/backhaul capacity and PoE/power-budget requirements at HLD level.  
**Lifecycle/supportability decisions:** equipment/service class, lifecycle/EOL/EOS/supportability, spare/replacement strategy and maintenance-access requirements when material.  
**Outputs:** target topology intent, addressing/service/capacity classes, Wi-Fi/RF assumptions where applicable, access/backhaul/PoE dependencies, lifecycle/supportability constraints, risks and acceptance intent.  
**Excludes:** detailed IP plan/subnet allocation, routes/BGP/VLAN/firewall rules, RF channel/power tuning, exact AP placement based on survey execution, device configuration and runtime troubleshooting → Engineering.

## 2. Cloud Architecture
**Trigger:** cloud/hybrid/hosted workload, service composition, resilience/DR, region or cloud economics are material.  
**Inputs:** workloads, data/security constraints, availability/DR, scale, region/residency, integration, cost drivers.  
**HLD decisions:** cloud model; landing-zone/service composition intent; regions/zones; resilience/DR; cloud-security dependencies; portability/lock-in; observability/support model; data-transfer/egress flow and material egress-cost implications; major lifecycle/cost drivers.  
**Outputs:** target cloud composition and service classes, region/resilience dependencies, data-transfer/egress assumptions and constraints, and acceptance intent.  
**Excludes:** IaC, tenant/account configuration, resource deployment and runtime validation → Engineering.

## 3. System / Infrastructure Architecture
**Trigger:** servers, virtualization, OS/platform class, compute/storage/cluster infrastructure or foundational platform services are material.  
**Inputs:** workload sizing, availability, storage/performance, lifecycle, environment/site constraints.  
**HLD decisions:** server/platform class; virtualization/OS/platform intent; compute/storage architecture; clustering/resilience; backup/monitoring/support intent; lifecycle/EOL/EOS/supportability; spare/replacement and maintenance-access requirements when material; growth.  
**Outputs:** deployable classes/capacity intent, resilience and lifecycle/supportability dependencies, acceptance basis.  
**Excludes:** OS/hypervisor/storage configuration, patching and runtime validation → Engineering.

## 4. Physical Infrastructure Architecture
**Trigger:** racks, power, UPS, cooling, cabling/pathways, cabinets, mounting/poles, grounding or environmental/site infrastructure materially constrains the solution.  
**Inputs:** equipment load/quantity, site/environment, space/power/cooling constraints, safety/security requirements.  
**HLD decisions:** rack/cabinet/mounting class; power/UPS capacity intent; cooling/environmental needs; cabling/pathway concept; grounding/SPD dependency; site readiness and physical redundancy.  
**Outputs:** physical target requirements, sizing basis, site dependencies and downstream verification requirements.  
**Excludes:** construction drawings, electrical installation, detailed cabling routes and safety certification → applicable Engineering/qualified authority.
