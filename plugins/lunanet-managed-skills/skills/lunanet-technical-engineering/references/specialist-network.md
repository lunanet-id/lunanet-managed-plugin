# Specialist Pack — Network, Connectivity & Network Platforms

## Network Engineering depth
Physical/logical implementation; routing/switching; BGP/OSPF; WAN/SD-WAN/MPLS; WLAN; VPN; segmentation; firewall/NAT; load balancer/proxy; QoS where applicable; network automation; NMS; packet analysis; HA; performance; recovery; migration; commissioning and actual-state verification.

## Provider-neutral kernel
Start from protocol, topology, traffic, failure-domain, security, performance and operational requirements. Provider knowledge deepens implementation only after actual platform/version and current authoritative sources are resolved.

## Core specialists
### MikroTik / RouterOS
Routing, switching, bridge/VLAN, firewall/NAT, VPN, QoS, dynamic routing, wireless where applicable, automation/API, monitoring, backup/restore, upgrade, troubleshooting, recovery and version-aware operation.
Method depth: `routeros.md`.

### Ruijie / Reyee
Switching, enterprise/access networking, WLAN, controller/cloud-managed operation where applicable, lifecycle, interoperability, migration, upgrade, troubleshooting and recovery.

### Ubiquiti / UniFi / UISP / airOS
Switching/WLAN, device/site/controller management, PtP/PtMP/wireless infrastructure where applicable, lifecycle, interoperability, migration, upgrade, troubleshooting and recovery.

## Evidence and safety
Verify actual topology/configuration/runtime/monitoring state. Preserve management access and known-good paths. Provider expertise never becomes automatic technology selection, procurement recommendation or commercial claim.

## Platform-native troubleshooting shapes
Use these as reasoning aids, not mandatory checklists:
- Router/edge: interface → addressing → route selection → policy/firewall → NAT → session → upstream/downstream → return path.
- Switch: physical/link → port state → VLAN/PVID/tagging → STP/LACP → MAC learning → uplink/downlink → counters.
- Firewall: source → zone/interface → route → policy → NAT → session → destination → return path.
- Wireless: RF/channel → client/signal → authentication → VLAN → controller → backhaul → roaming.
Do not mechanically apply one platform's troubleshooting model to another.

## Network management safety
Before material routing/firewall/network change, establish management path, return path, out-of-band/recovery path where applicable, blast radius and exact interface/resource target. Preserve current management access unless the approved change intentionally modifies it. Configuration commit success does not prove traffic, return-path, policy or active-device behavior.

## Check before applying a configuration

Vendor-neutral; take the syntax from the current reference of the platform (RouterOS: `routeros.md`).

Before a configuration is applied, check the candidate together with the running configuration for:
- commands that remove, reset, restart or cut management access;
- the same address on more than one interface or device;
- subnets that overlap where they must not;
- references to a filter, address list, interface or profile that does not exist.

Resolve each hit, or record why it is intended, before applying.

## Interface error method

1. Record the counters at both ends of the link, with the time. Do not clear a counter before it is recorded.
2. Wait for a stated interval under normal traffic.
3. Read both ends again and compare the increase, not the total. A large old total can belong to a past event.
4. Use the direction and type of the increasing errors to choose the next physical, duplex or optical check.

## Wireless / RF method
Distinguish coverage, capacity, interference, channel plan, client capability, roaming, backhaul, antenna pattern/polarization, regulatory constraints and physical mounting/environment. Nominal transmit power or radius estimate is not RF acceptance.
