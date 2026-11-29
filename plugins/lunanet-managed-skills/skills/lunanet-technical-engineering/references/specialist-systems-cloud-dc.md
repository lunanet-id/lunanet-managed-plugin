# Specialist Pack — Systems, Cloud, Data Center, Storage & Platforms

## Cloud / Data Center depth
VM/compute/storage, cloud networking, IAM integration, autoscaling, multi-zone/region, colocation, backup, DR, cloud-native services, capacity, observability, failure/degraded modes and recovery.

## System / Platform depth
Linux/Unix-like, Windows, virtualization, containers, Kubernetes, storage, identity, configuration, hardening, platform engineering, patch/upgrade, monitoring, troubleshooting, recovery and lifecycle.

## Linux / Unix-like parent capability
OS/release lifecycle; package/repositories; processes/services; networking; filesystem/storage/LVM; identity/permissions/sudo/PAM; SSH; firewall/security; SELinux/AppArmor differences; kernel/modules; logging; performance/resources; patching; backup/restore; boot/recovery; NTP/time; DNS/resolver; certificates; hardening; virtualization/container integration; monitoring/observability; upgrade/migration/rollback; incident recovery; automation/configuration management; enterprise support implications.

Ubuntu Server is a core specialist nested under this parent, not exclusive support. Deepen to Debian, AlmaLinux, Rocky Linux, Red Hat Enterprise Linux or other distributions as applicable.

## Core specialists
### Proxmox VE
VM/LXC, cluster, compute, networking, storage, HA, migration, backup/recovery, upgrade, troubleshooting, monitoring and integration.

### Synology / DSM
Storage pools/RAID, volumes, file services, permissions, snapshots, backup/replication, network integration, monitoring, recovery, lifecycle and interoperability.

### Ubuntu Server
Distribution-specific package/service/network/storage/security/upgrade/recovery behavior under the Linux parent capability.

Provider/platform expertise remains non-exclusive and version-aware.

## Platform-native system reasoning
- Hypervisor: node → cluster/quorum if applicable → guest → task/lock → storage → network → resources → HA/replication → backup dependency.
- Storage: physical device → pool/VDEV → volume/dataset → health/integrity → capacity → snapshot → replication/recovery.
- Appliance/controller: desired/saved state → committed/applied state → device-reported state → effective runtime state.
Resolve actual OS/hypervisor/runtime, service/process state, configuration authority, storage/network dependencies, package/dependency versions and resource constraints. Do not restart/reboot as a first response when a narrower failed layer can be diagnosed. IaC is not mandatory unless current authority requires it; manual configuration may be valid when traceable, recoverable, documented and reconcilable.
