# MikroTik RouterOS Method

Method depth for Network Engineering on MikroTik RouterOS v7: CLI, scripting, binary API and REST API. Load only when RouterOS is actually in scope. This file adds provider depth under `specialist-network.md`; it does not make MikroTik a default choice, and the provider-neutral kernel still applies first.

Reference pin: RouterOS Manual (https://manual.mikrotik.com/docs/introduction/) at version 7.26. The manual publishes version-matched pages only for recent releases (version selector). The device and the manual are the authorities; this file points to them and does not copy them.

## Invariants

- RUNNING VERSION != MANUAL VERSION != REMEMBERED SYNTAX.
- CONFIG COMMITTED != TRAFFIC BEHAVES AS INTENDED.
- SAFE MODE (INTERACTIVE) != ROLLBACK FOR SCRIPT / API / REST.
- IMPORT DRY-RUN PASS != IMPORT WILL SUCCEED.
- EXPORT != FULL BACKUP. BACKUP TAKEN != RESTORE TESTED.
- REST PUT RETRY != IDEMPOTENT WRITE.
- API REPLY `!trap` != SUCCESS.
- ITEM NUMBER FROM PRINT != STABLE TARGET IDENTITY.
- COMMAND ACCEPTED != INTENDED VALUE (an address-list `address` also accepts a DNS name).
- SSH EXIT CODE 0 != GATE PASS (a block that ends in `:error` still returns 0 over SSH).

## Version and reference gate

1. Read actual state first: version, board and architecture from `/system/resource`; enabled packages from `/system/package`.
2. Resolve exact syntax for the running version on the device with `/console/inspect` (Developer Guides → Scripting → Console inspect). Before any mutating command, state both the running version and the reference the syntax comes from: the manual version or `/console/inspect`.
3. Use the manual page for semantics and pitfalls: fetch only the needed `.md` page for the console path, from the version-matched manual when that version is published. Never load `llms-full.txt` or the whole `llms.txt`.
4. When no version-matched manual exists for the running version, `/console/inspect` is the syntax source and the manual's CLI version comparison is an aid only. A version-sensitive command is then REQUIRES VERIFICATION and no mutating command is issued until its syntax is verified on the running version.
5. v6 syntax is not valid input for v7. For v6 → v7 work use "Upgrading to v7" (one-time conversion of BGP, OSPF, MPLS, routing filters, PIM-SM, User Manager) and verify the converted result.

## CLI and scripting

- Use v7 slash paths (`/routing/bgp/connection`).
- Bind targets deterministically with `find where …`, name or comment. Do not act on item numbers from `print`. Zero or multiple matches: STOP and reinspect.
- Catch run-time errors with `:onerror <var> in={…} do={…}`. It returns true on error and false otherwise, so it can drive `:if`; `:error` stops the script. Confirm availability on older v7 versions through the version gate. Print a PASS result only after the proving assertion succeeds. Count matches with `[:len [find where …]]`; `print count-only` also prints the number to the console.
- `:retry` inside `:onerror` only for idempotent commands; never retry an add or an uncertain write without first reading the current state.
- `/system/history` keeps the last 100 changes and is cleared on reboot; `/undo` is a convenience, not a guaranteed rollback.

## Export, import and backup

- `export` prints only non-default values and hides sensitive values by default. Use `export terse path=<menu>` before and after a change as diff evidence.
- `show-sensitive` only with explicit authorization; treat its output as a secret.
- Export omits user accounts and passwords, certificates, and The Dude / User Manager databases. Do not call an export a complete backup.
- `import` adds and never removes. Duplicate rules are added again; an entry that already exists fails the import. It stops at the first failing line and the earlier lines stay applied, so an import is not atomic. Prefer the same RouterOS version as the source export.
- `import … verbose=yes dry-run` checks syntax only; it does not detect existing entries.
- `.backup` is a binary copy for the same device; `.rsc` is a readable script for review and diff. Neither proves recovery until a restore is tested.

## Safe change

- **Safe Mode** (interactive sessions only):
  - Only one session holds it.
  - If the holding session ends without releasing it, every change made while Safe Mode was on is undone, including changes from other sessions.
  - After more than 100 changes the session leaves Safe Mode and nothing is undone. Change in small steps.
  - A cut, unclosed connection is detected only after about 15 minutes.
- **Non-interactive changes** (SSH one-liner, script, binary API, REST) have no Safe Mode. Before the change:
  - arm a target-specific timed revert built from the pre-change `export terse` of the same menu; because import cannot replace configuration, the revert explicitly removes or resets the changed items;
  - keep a second management session open and verify through it;
  - remove the revert only after verification passes.
- **Scheduler timing:**
  - Without `start-time`, an entry's first run is the moment it is added, so a revert can fire immediately.
  - With `start-time=startup` and a non-zero `interval`, the first run falls on the next scheduler slot, anywhere from 0 to one interval after the entry is added (seconds, in tests), and again after reboot. Do not use it as a revert timer.
  - For a revert, put the revert commands in one named `/system/script` that also removes its scheduler and itself, and schedule it with `start-time=([/system/clock/get time] + <delay>)` and `interval=<delay>`. The first run is then at the set time, and a repeat cannot pile up because the script removes itself.
  - `next-run` is the authoritative revert time. Read it right after arming and stop before the change when it leaves less than the verification window. Do not arm when the set time would cross midnight or while the clock is unsynchronized or about to be adjusted, and keep the delay under 24 hours. Deliver a gate block as one SSH exec; another delivery path is REQUIRES VERIFICATION.
  - After a reboot, read `next-run` again from the second management session; if the revert is missing or later than planned, run the revert script manually.
- Before routing or firewall changes, confirm the management path, return path and out-of-band/RoMON recovery path (`specialist-network.md`). After failure or uncertainty, follow `execution-safety-and-recovery.md`: classify side effects, no blind rerun.

## REST API

- Method mapping:
  - GET = print (200).
  - PUT = add (201, one record per request, not idempotent).
  - PATCH = set (200, records only).
  - DELETE = remove (204).
  - POST = any command; menus without records use POST `set`.
- Before a PUT, GET with a filter and add only when absent. A failed or timed-out write is an uncertain side effect: reconcile before retry.
- A request is limited to 60 seconds; do not run long operations (monitoring, upgrade, large exports) through REST.
- Access:
  - A dedicated user group with `rest-api` and `api` plus only the task policies (read-only: `read,api,rest-api`).
  - `www-ssl` with a certificate and `tls-version=only-1.2` (the default accepts TLS 1.0–1.2).
  - `available-from` on the service.

## Binary API and API-SSL

- Default ports 8728 (API) and 8729 (API-SSL).
- A reply ends with `!done`; `!trap` is a failure even when `!done` follows.
- API-SSL can run without a certificate. Outside a trusted management network require a certificate that the client verifies.
- Same least-privilege group and `available-from` discipline as REST.

## Secrets and evidence

- Never print passwords, keys, pre-shared keys, tokens or PPP secrets. Prove them by existence or count (`print count-only where …`) or a masked value.
- Minimum change evidence:
  - identity and version;
  - `export terse` of the affected menus before and after;
  - verification print of the exact target;
  - revert state (armed, fired, removed);
  - traffic or session observation when the claim is about behavior.
- For device gate and REST/API receipt formats see `remote-and-delegated-execution.md`.

## Manual section map

Load a section page only when its subject is in scope. CLI Reference is used per console path, never as a whole.

| Section | Manual page |
| --- | --- |
| Getting Started | https://manual.mikrotik.com/docs/getting-started.md |
| Management Tools | https://manual.mikrotik.com/docs/management-tools.md |
| System Information and Utilities | https://manual.mikrotik.com/docs/system-information-and-utilities.md |
| Diagnostics and Monitoring | https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting.md |
| Hardware | https://manual.mikrotik.com/docs/hardware.md |
| Wired Connections | https://manual.mikrotik.com/docs/wired-connections.md |
| Wireless | https://manual.mikrotik.com/docs/wireless.md |
| Mobile Networking | https://manual.mikrotik.com/docs/mobile-networking.md |
| Bridging and Switching | https://manual.mikrotik.com/docs/bridging-and-switching.md |
| Network Services | https://manual.mikrotik.com/docs/network-management.md |
| Routing and Networking Protocols | https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols.md |
| Firewall and Quality of Service | https://manual.mikrotik.com/docs/firewall-and-quality-of-service.md |
| Virtual Private Networks | https://manual.mikrotik.com/docs/virtual-private-networks.md |
| AAA and User Management | https://manual.mikrotik.com/docs/authentication-authorization-accounting.md |
| High Availability Solutions | https://manual.mikrotik.com/docs/high-availability-solutions.md |
| Internet of Things | https://manual.mikrotik.com/docs/internet-of-things.md |
| Storage | https://manual.mikrotik.com/docs/storage.md |
| Containers | https://manual.mikrotik.com/docs/containers.md |
| Developer Guides | https://manual.mikrotik.com/docs/developer-guides.md |
| CLI Reference | https://manual.mikrotik.com/docs/cli-reference.md |
