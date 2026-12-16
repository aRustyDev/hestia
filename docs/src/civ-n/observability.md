# Civ n · Worker observability

[Roadmap](roadmap/index.md) · [Work and dependencies](tasks/index.md) · [Signals and flows](data-permissions/data.md) · [Operating boundaries](data-permissions/permissions.md) · [Decisions](adrs/index.md) · [Worker scope](workers/index.md)

<a id="dec-obs-v1"></a>
## Decision and scope

Use the T00 local escrow and Linux fixture. Observe isolated plan-only execution with no apply authority. T-hosted-preflight remains mandatory for deployed checks. Record runner and Worker scope separately, with no state bytes, plans, provider credentials or unfiltered output. T-delivery and portfolio integrations stay conditional.

OBS-v1 governs development acceptance. Existing authorization, audit, telemetry custody, rollback and release decisions still apply. Each matrix cell is a task for the owner of the linked work. Assign any open owner before dispatch. It inherits the operation test below, its source task dependencies, the stage checks and the cleanup rules. No cell records a completed test.

<a id="task-observe"></a>
## Worker and stage tasks

Read across a row for the dependent work. After the named operation works, run its check before refinement and attach the result to the stage exit. The linked work identifies the scope to exercise, including when the source task also owns the exit. The observation precedes sign-off and never waits on that sign-off.

**L** local Worker eligible for a local proof. **H** hosted Worker proof required. **E** embedded in the serving host, with a distinct operation and host evidence. **F** synthetic or oracle fixture only. **X** external companion with boundary evidence. **D** deferred, verify absence of the capability and grants. **C** conditional, verify disabled state or apply the full active checks. Use the source task to decide activation. Earlier hosted use always requires hosted proof, including fixtures deployed as Workers. An external or fixture designation never excuses an active serving Worker.

| Role | PoC | Prototype | MVP | Production |
| --- | --- | --- | --- | --- |
| [S1 Gateway](observability.md#sig-gateway) | <a id="obs-gateway-poc"></a>E · [T-poc-s1](tasks/index.md#t-poc-s1) | <a id="obs-gateway-prototype"></a>H · [T-prototype-s1](tasks/index.md#t-prototype-s1) | <a id="obs-gateway-mvp"></a>H · [T-mvp-s1](tasks/index.md#t-mvp-s1) | <a id="obs-gateway-production"></a>H · [T-production-s1](tasks/index.md#t-production-s1) |
| [S2 Control](observability.md#sig-control) | <a id="obs-control-poc"></a>E · [T-poc-s2](tasks/index.md#t-poc-s2) | <a id="obs-control-prototype"></a>H · [T-prototype-s2](tasks/index.md#t-prototype-s2) | <a id="obs-control-mvp"></a>H · [T-mvp-s2](tasks/index.md#t-mvp-s2) | <a id="obs-control-production"></a>H · [T-production-s2](tasks/index.md#t-production-s2) |
| [S3 Transfer](observability.md#sig-transfer) | <a id="obs-transfer-poc"></a>E · [T-poc-s3](tasks/index.md#t-poc-s3) | <a id="obs-transfer-prototype"></a>H · [T-prototype-s3](tasks/index.md#t-prototype-s3) | <a id="obs-transfer-mvp"></a>H · [T-mvp-s3](tasks/index.md#t-mvp-s3) | <a id="obs-transfer-production"></a>H · [T-production-s3](tasks/index.md#t-production-s3) |
| [S4 Broker](observability.md#sig-broker) | <a id="obs-broker-poc"></a>E · [T-poc-s4](tasks/index.md#t-poc-s4) | <a id="obs-broker-prototype"></a>H · [T-prototype-s4](tasks/index.md#t-prototype-s4) | <a id="obs-broker-mvp"></a>H · [T-mvp-s4](tasks/index.md#t-mvp-s4) | <a id="obs-broker-production"></a>H · [T-production-s4](tasks/index.md#t-production-s4) |
| [S5 Linux runner](observability.md#sig-runner) | <a id="obs-runner-poc"></a>X · [T-poc-s5](tasks/index.md#t-poc-s5) | <a id="obs-runner-prototype"></a>X · [T-prototype-s5](tasks/index.md#t-prototype-s5) | <a id="obs-runner-mvp"></a>X · [T-mvp-s5](tasks/index.md#t-mvp-s5) | <a id="obs-runner-production"></a>X · [T-production-s5](tasks/index.md#t-production-s5) |
| [S6 Delivery](observability.md#sig-delivery) | <a id="obs-delivery-poc"></a>D · [T-poc-s6](tasks/index.md#t-poc-s6) | <a id="obs-delivery-prototype"></a>D · [T-prototype-s6](tasks/index.md#t-prototype-s6) | <a id="obs-delivery-mvp"></a>D · [T-mvp-s6](tasks/index.md#t-mvp-s6) | <a id="obs-delivery-production"></a>C · [T-production-s6](tasks/index.md#t-production-s6) |

## Operation checks

For each active role, trace the normal path below to its owner-confirmed outcome. Inject the listed fault, remove it and repeat. Compare counters and timings for all three runs and explain every missing hop. For a disabled capability, use its source task to verify the activation prerequisite remains unmet, the route or trigger is closed and an attempted operation has no effect. For a fixture, record only the simulated scope.

| Role | Trace boundary | Fault and recovery check | Additional measurements |
| --- | --- | --- | --- |
| <a id="sig-gateway"></a>S1 Gateway | request → control command | Deny a cross-workspace read then restore valid scope | scope denials, request latency |
| <a id="sig-control"></a>S2 Control | run acceptance → lease → state transition | Replay an expired lease after restart and verify unchanged state | rejected transitions, lease age |
| <a id="sig-transfer"></a>S3 Transfer | object stage → integrity check | Interrupt upload, discard incomplete bytes and verify sealed readback | aborts, staged age |
| <a id="sig-broker"></a>S4 Broker | authorization → scoped lease | Deny expired material and reissue only to the correct run | expired grants, issue time |
| <a id="sig-runner"></a>S5 Linux runner | claim → plan execution → callback | Kill the isolated runner and confirm termination before reassignment | start delay, abandoned attempts |
| <a id="sig-delivery"></a>S6 Delivery | outbox → notification | Withhold a receipt and verify polling still returns the true run state | retries, outbox lag |

<a id="gate-observed"></a>
## OBS-v1 · Evidence before refinement

Apply **Working → Observed → Refined → Assured → Secured → Fine-tuned → Extended** to each feature increment, starting with the first functional Worker. Preserve minimum authorization and safe effects from the start. The operation owner can hand off partial work. Hold only the affected slice before refinement until an independent reviewer accepts its evidence. Continue unrelated work, containment, cleanup and repairs. A plan, configuration, CI pass or sampled trace alone earns no runtime credit.

### Acceptance by stage

| Stage | Required work and evidence, cumulative |
| --- | --- |
| PoC | Run a synthetic success, controlled failure and recovery through the real entrypoint or designated fixture. Inspect structured logs, the invocation trace and the role-specific counters or timings. Check redaction on both automatic and application capture. Record the local baseline, query procedure, runtime limits and gaps. |
| Prototype | Reproduce the operation across active boundaries, including retry, denial and duplicate handling where applicable. Verify the expected joins, durable effects and recovery. Require an isolated Cloudflare witness for every serving Worker, including hosts of embedded roles, before exit. Record queries, version, configuration, resource baseline, sampling, cost and missing spans. |
| MVP | Run the approved workload. Verify scoped dashboards, thresholds and alert delivery to the responsible operator, then recovery and clearing. Exercise telemetry loss and readiness pause with heartbeat still visible, restore the dependency and verify admission resumes. Approve retention, access, sampling and spend limits. |
| Production | Agree SLO population, numerator, denominator, window, missing-data treatment and error budget with the owner. Rehearse an incident, sink outage, canary stop and compatible rollback. Verify continuous collection, release comparisons, detection of missing signals, cost controls, retention and disposal. |

**First hosted use takes precedence.** Before the first deployed exercise, configure [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/) and [Traces](https://developers.cloudflare.com/workers/observability/traces/) explicitly in the effective environment. During that exercise read both back and query [Workers Metrics](https://developers.cloudflare.com/workers/observability/metrics-and-analytics/) for the same script, version where available, environment and UTC interval. If a stage originally used local fixtures only, add a small authorized synthetic deployment after local correctness and before Prototype exit. Reuse the earliest safe bootstrap prerequisites without pulling forward pilot admission, live integrations or load tests. Missing authority or isolation leaves the hosted gate open.

### What to inspect

- **Logs.** Use allowlisted operation, role, environment, release, bounded outcome and reason, duration and a protected opaque correlation reference. Filter first by release and time, then by operation and outcome. Inspect a success and denial or fault and compare to the owning receipt. Scan automatic invocation records, exception fields, spans and exports with synthetic sentinels. Exclude credentials, raw identities, bearer material, URLs, query strings, bodies, private data and unfiltered errors. Disable unsafe capture before exercising the path.
- **Traces.** Start at ingress or the trigger. Inspect the binding, Durable Object, storage or provider call and terminal outcome. Record enqueue, receive, claim, durable commit, retry and acknowledgment separately where used. Link Queue and Workflow attempts by safe operation reference and attempt number across split traces. Verify both ends of shared paths against their own builds. Preserve ordering and duplicate suppression with independent receipts.
- **Metrics.** Report invocation and logical completion counts separately, errors by class, latency distribution in ms, CPU and memory scope, retries, dependency failures, heartbeat freshness, readiness reason and backlog age in seconds when relevant. Group by bounded role, operation and result, never raw IDs. Compare an idle baseline, injected fault and recovery. Missing data is unknown. Exact counts and product audit require durable records independent of sampled telemetry.
- **Local and Wasm.** Use [Local Explorer](https://developers.cloudflare.com/workers/local-development/local-explorer/) where supported, or capture equivalent local spans, structured events and test counters. Mark local CPU and memory proxies explicitly. For Rust/Wasm isolate module load, initialization, invocation, trap, host call and dependency time. Compare cold and warm requests. Record linear memory separately from whole-isolate evidence and state unavailable measurements. Keep existing runtime qualification gates.

### Access, exceptions and cleanup

1. **Before** the test, identify the candidate, scope, task, owner and independent reviewer. Inventory all bindings, telemetry readers, destinations, retention, sampling, cost ceiling, restoration steps and temporary resources. Prefer pinned OpenTofu/Terraform with scoped self-service CLI or dashboard steps. Use an environment-scoped reader distinct from the deployment identity. Demonstrate permitted lookup and denial outside scope. No dependency on Cloudflare Support or tickets.
2. **During** the test, use full trace sampling only for bounded, approved synthetic traffic where safe. Preserve stricter project restrictions and separately approved production rates. Stop on disclosure, scope drift, exceeded limits or uncertain effects. Quarantine and reconcile outstanding work before retrying. Keep the service safe when the sink is unavailable.
3. **After** the test, restore sampling and permissions, drain or fence remaining work, retire temporary resources, verify deletion or record approved retention with a custodian and deadline. Preserve only redacted evidence and reproducible query instructions. Recheck the baseline and revoked access.
4. **Restricted signals** require a security rationale, owner, independently approved substitute, positive and negative tests, linked result and review trigger. Use caller spans, safe counters or an independent probe when capture is prohibited. Never turn on a forbidden signal to satisfy this gate. Unavailable signals without approved substitutes remain open.
5. **Handoff** the tested commit, config identity, actual environment, window, role, operation, three signal verdicts, success, failure, recovery, correlation and redaction results, stage checks, gaps, cleanup and evidence links. Recheck changed code, bindings, runtime, instrumentation and affected callers or consumers. Carry forward unaffected evidence only with a linked review of impact and matching scope. No previous pass automatically qualifies another consumer or environment.
