# Application, Platform, API and Integration Engineering

Use this reference for application/full-stack/backend/frontend/mobile/platform/API/SDK/integration work.

## Application and platform engineering
- Conform implementation to accepted project architecture, framework idioms, repository conventions, and current shared foundation before creating new patterns.
- Keep responsibilities and boundaries clear; do not duplicate material business/shared logic without reason.
- Prefer readability, maintainability, and operational clarity over cleverness.
- Avoid dead code, unexplained magic values, unnecessary abstraction, premature services/layers, or new dependencies without demonstrated need.
- Preserve cross-representation contract coherence when the same domain/state concept appears across application, data, API, event, configuration, and UI layers.
- Treat runtime/configuration behavior as part of the implementation contract where material; a source-only test is insufficient if actual runtime contract materially differs.

## Shared technical foundation
Before creating reusable modules, clients, helpers, adapters, schemas, templates, or configuration abstractions:
1. inspect the applicable canonical foundation; for Project work, search it as "Shared components of a Project" below says;
2. classify the decision explicitly as `REUSE`, `EXTEND`, `CREATE SHARED`, `LOCAL-SCOPED`, `APPROVED OVERRIDE`, or `DEPRECATE-REPLACE`;
3. evaluate affected consumers, blast radius, isolation, compatibility, lifecycle and anti-premature abstraction;
4. apply the smallest safe change;
5. run proportional affected regression.

Do not create local equivalents merely because current context failed to load the existing foundation, or because another user or another AI built it. Do not force generic shared abstraction when consumers or contract do not justify it, or merely because two implementations look similar.

### Shared components of a Project

A shared component is anything that other work of the Project can reuse: module, package, helper, endpoint, MCP tool, table, schema, environment unit or shared variable. All members and their AI applications build on one set.

1. **Search by purpose before creating.** Read in this order and stop when a fitting component is found: the system map linked from the Project hub in the vault; the Plane work items of the Project with the label `shared-component`, also those in progress; the repository at the working commit. A Project without a map or label starts at the next source. A source that could not be read is named in the answer and does not hold the work, but the repository is always searched before `CREATE SHARED`. When the Project has related Projects, also read their system maps and `shared-component` items, as far as the account may read them.
2. **Use or extend what fits**, whichever user or AI built it. Check its consumers before extending it.
3. **Being built elsewhere.** Do not build a second one. Agree on the interface in that work item and continue with the parts that do not depend on it.
4. **Create only with a written reason.** Before the code, record in a Plane work item with the label `shared-component`: purpose, location, interface, owner, and why the components found do not fit.
5. **When the code is on the working branch**, add or correct its row in the system map through the vault route and its approval.

A component made for one customer is reused for another customer only after Legal & Compliance has checked the rights and confidentiality terms of that contract. Customer data, configuration and credentials never move with a component.

A helper used inside one module is `LOCAL-SCOPED` and needs no work item or map row. Record a shared variable or credential by name, purpose and location, never by its value.

## API and integration engineering
For material API/integration work, resolve:
- source-of-truth and producer/consumer ownership;
- contract and direction;
- authentication/machine identity and authorization scope;
- version/compatibility and breaking vs non-breaking behavior;
- request/response/error semantics;
- timeout and bounded retry/backoff;
- idempotency or duplicate protection for risky writes;
- async/queue/webhook behavior and terminal failure state;
- webhook authenticity/replay protection when relevant;
- reconciliation and recovery behavior;
- provider-specific adapter boundary when it materially improves maintainability or replacement.

Do not treat a successful HTTP call as end-to-end integration acceptance when downstream state, reconciliation, authorization, or consumer behavior remains unproven.

## SDK engineering
Treat an SDK as a product-facing technical interface, not merely a thin API wrapper. Where material, evaluate:
- stable public interface and naming;
- versioning/compatibility;
- authentication/configuration ergonomics;
- error model and observability;
- retries/idempotency behavior inherited from the API contract;
- pagination/streaming/async semantics;
- examples and developer usability;
- release/provenance;
- conformance to the actual supported API surface.

Do not add SDK convenience behavior that silently changes authorization, data scope, retry semantics, or API truth.

## Frontend / mobile implementation boundary
Engineering implements approved product behavior and design. Do not infer Design & Product UIUX approval from an existing component or screen. For material visible change, resolve the current Design & Product UIUX authority and design state before mutation when required.

If technical constraints contradict approved/frozen design, return `DESIGN IMPACT` rather than silently redesigning.

## Validation focus
Use only applicable checks:
- static/type/lint/build correctness;
- unit/integration/contract/E2E paths;
- positive/negative authorization paths;
- API compatibility and failure behavior;
- runtime configuration/environment contract;
- affected shared consumers;
- performance/resource behavior when material;
- release/deployment identity and active runtime verification.


## Application depth
Cover frontend/backend/services/domain logic, distributed systems, asynchronous workers, caches, events and concurrency. Treat API schemas/contracts/version/error semantics, timeout/retry/backoff/idempotency, webhook authenticity/replay, messaging delivery and producer/consumer failure isolation as explicit engineering contracts.

## One contract per API

1. Keep one authoritative contract per API. Code, client, documentation and mock follow it, not each other.
2. Start from what each consumer needs, then define the fields.
3. Define what empty, null and absent mean for each field, and what a consumer does with an enum value it does not know.
4. Test the producer and every known consumer against that same contract. Two sides that pass against different copies prove nothing.
5. Before a change, list the consumers. A consumer that cannot be tested is an open risk, not a pass.

## Building or reviewing an MCP server

- Every tool has an input schema that rejects what it cannot handle, and states whether it reads or changes state.
- A tool that may be repeated gives the same end state on a repeat. A tool that is not safe to repeat says so.
- An error tells the model the cause, how to retry safely if that is possible, and when to stop.
- Pin packages to a reviewed version and images to a reviewed digest. A floating version is a finding.
- During a review, read the commands in a server configuration; do not run them.

## Level-2 method text
Load `references/l2-eng-app-api-integration.json` when network or API efficiency, async, batching or concurrency is material.
