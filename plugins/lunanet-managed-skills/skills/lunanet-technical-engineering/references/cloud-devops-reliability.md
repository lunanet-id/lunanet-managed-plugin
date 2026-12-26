# Cloud, DevOps, Reliability and Operations Engineering

Use this reference for cloud, containers, IaC, CI/CD, release, SRE, observability, reliability, capacity, and performance work.

## Cloud / containers / IaC
Resolve current provider/platform/runtime, environment boundary, network/identity context, configuration source, secrets mechanism, dependency versions, persistent state, and exact target resource before mutation.

Do not introduce Kubernetes, microservices, queues, caches, multi-region, or other complexity without demonstrated need and accepted architecture.

## CI/CD and release integrity
Keep these layers distinct:
- source/revision correctness;
- build success;
- artifact identity/integrity;
- promotion/deployment success;
- intended active candidate verification;
- runtime health;
- affected regression/security/data acceptance;
- source-control/evidence checkpoint.

Prefer building an accepted artifact once and promoting the same immutable artifact between environments when the architecture supports it. Do not reuse a release/version for materially different artifacts.

Before rollback, identify the exact prior accepted release/artifact/configuration state; `latest`, `final`, or similar mutable labels are not sufficient authority by themselves.

## Git and GitHub delivery
Procedure and evidence format: `remote-and-delegated-execution.md`; actual-state checks: `actual-state-and-evidence.md`.

- Before a push, review, tests and validation are complete and pass on the LUNANET server, on the exact commit that is pushed. CI after a push or on a pull request is an extra check, not a substitute.
- GitHub Actions run only on LUNANET-owned runners. A GitHub-hosted runner in a private repository needs a Director approval card for that work.
- Other features that use quota, Copilot code review included, stay off. Workflows upload no artifact or cache to GitHub.
- Before the next push to a repository, list its workflows. Move one that uses a GitHub-hosted runner, or disable its triggers; do not trigger or re-run it. Each repository needs action authorization that names it and the change.
- One release target has one candidate and one review, with frozen content.
- A handover package carries checksums, a check that it has not already run, and a dry run.
- Before a tag, check the tagger identity and the tag message, and create the tag from the message file. Write the release note at release preparation.
- Check a grader against real traces before it gates a release. Report "test wrong" apart from "product wrong".
- Mark a replaced instruction as not valid at the place where it was given. Clean up merged branches only with DELETE authorization.

## Reliability and resilience
For critical paths, reason about timeout, bounded retry/backoff, duplicate side effects, degradation, fail-safe/fail-closed behavior, queue/backlog, concurrency, capacity, storage growth, and dependency failure.

Do not implement infinite retry or resilience mechanisms that create uncontrolled load or duplicate state changes.

## Observability and operational readiness
Use materially applicable signals such as health, metrics, technical logs, security events, audit trail, correlation/tracing, alerts, queue/integration health, backup/recovery state, and runbook/ownership.

A running process, green container, or open port is not sufficient application acceptance when user-visible or dependent behavior remains unproven.

Keep evidence secret-safe. Do not expose credentials, private keys, API secrets, local keys, tokens, or sensitive environment values in logs/evidence.

## Performance modes
Resolve current optimization applicability before proposing change.

### Baseline Optimization / Production Delivery Hygiene
Use supported, low-complexity, context-appropriate mechanisms where current authority permits them. Validate correctness, security, affected regression, release state, and operational behavior.

### Targeted Optimization / Performance Tuning
Use:
`Measure → Identify Bottleneck / Material Waste / Approved Objective → Hypothesis → Smallest Effective Change → Validate Correctness → Compare Before/After → Affected Regression → KEEP / REVERT / ITERATE`.

Do not add caching, concurrency, async processing, new infrastructure/dependency, denormalization, batching, pooling, CDN, or decomposition merely for theoretical benefit.

## Production observation
After material cutover, observe only for the period/depth required by risk and current authority. Reuse prior evidence that remains valid; do not rerun the entire test suite or monitoring discovery ritualistically.


## Platform and delivery depth
Cover VM/compute/storage/cloud networking/IAM/autoscaling/multi-zone/region/colocation/cloud-native services; Linux/Windows/virtualization/containers/Kubernetes/platform engineering; Git/build/dependency/package/CI-CD/artifacts/IaC; software supply-chain signing, SBOM and provenance where material.

## Reliability / degraded mode
Reason explicitly about failure domains, degraded behavior, capacity, backlog, concurrency, timeouts, retries, fail-safe/fail-closed behavior, observability and recovery. Define SLI/SLO only where current authority/work objective makes them applicable.

## Ordered Engineering optimization decision
For build/release/platform/performance decisions use this order: `smallest safe change -> minimum moving parts -> reuse valid foundation -> maintainability/operability -> lifecycle/recovery -> technical effectiveness -> resource/performance efficiency`, while always preserving Important, Essential and Sustainability requirements first.

Do not choose fewer resources, lower cost, lower latency, shorter code or fewer components when that path weakens correctness, security, observability, recoverability, supportability, evidence or accepted architecture. Conversely, do not add platform/dependency/process complexity when an equal-or-stronger existing foundation is sufficient.

## Level-2 method text
Load `references/l2-eng-cloud-devops-reliability.json` when maintenance type or code, runtime or frontend optimization is material.
