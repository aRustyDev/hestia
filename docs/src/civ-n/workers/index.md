# Phase 4 role specifications

Status: proposed, not implemented or hosted qualification. The first lane is a bounded synthetic OpenTofu plan. The [accepted architecture](../index.md), [C1–C8 contracts and compatibility matrix](../revised-seams.md), and [pinned evidence](../sources.md) govern these specifications. Endpoint names here identify logical operations; exact wire routes, schemas, error representations and native parity remain decisions. Unsupported operations must fail clearly. S1–S6 are logical roles; co-release is possible without changing authority.

| Role | Spec | Authority and first-stage position |
| --- | --- | --- |
| S1 | [Gateway](gateway.md) | Protocol adapter; no metadata writes. Synthetic lane. |
| S2 | [Control](control.md) | Sole authoritative metadata writer. Synthetic lane. |
| S3 | [Transfer](transfer.md) | Stage and protect sealed bytes; cannot publish pointers. Synthetic lane. |
| S4 | [Broker](broker.md) | Scoped credential issuer; synthetic credentials only initially. |
| S5 | [Linux runner](runner.md) | Isolated executor; never authority. Synthetic lane. |
| S6 | [Delivery](delivery.md) | Outbox delivery; cannot transition runs. Optional in first lane; polling provides observation. |

[Components, flows and state diagrams](flows.md). The native service remains sole authority for native-owned workspaces; no dual write. Provider claims, product limits, exact APIs, role assignments and resource bindings are qualifications, not observed deployment behavior. Follow [provider checks and fallbacks](../sources.md#official-provider-evidence-and-qualification-grid); no Support dependency is assumed. Ordinary Mermaid diagram rendering is required to view diagrams; source remains readable as text.

## Common contract and operating rules

Each request is tenant- and workspace-scoped; actor identity, authorization, audience, operation ID and trace correlation are checked independently at each private boundary. C1 commands include replay key and payload digest; C2 attests protected final bytes; C3 fences state commit; C4 issues phase-scoped credentials; C5 delivers outbox events; C6 protects retention; C7 gates VCS/configure; C8 fences plan completion and read. Refer to the [canonical contracts](../revised-seams.md#int-command), including their exact required bindings. Wire encoding, token format, lease durations, rate limits, SLOs and error codes remain unresolved and must be versioned before implementation.

Return an explicit denial for unauthorized or wrong-audience callers, validation error for malformed input, conflict for mismatched replay or stale claim, and retryable unavailable for unavailable dependencies; exact HTTP status mapping is unqualified. Never expose credentials, state contents or sensitive plan data in errors, logs, metrics or traces. A timeout is an unknown outcome: clients query authoritative command receipt by operation ID, then retry only an idempotent identical command. Duplicate events use stable IDs. Signals distinguish liveness from admission readiness; report age, counts and errors with bounded cardinality, not secret values. Protect telemetry access and set explicit retention before release.

No effectful apply, real provider credentials, automated VCS or retention runs are approved by this document. Apply requires the independently reviewed release gates in [revised seams](../revised-seams.md), including actual provider settlement and independent stale-grant fencing; no state pointer or job status establishes effect rollback. Bootstrap must be reproducible by an authorized operator with self-service resources and synthetic secrets. Rollback freezes new work, drains or fences claims and preserves compatible receipts, seals and state. Cleanup must respect active references, quarantine and legal holds, verify deletion at the owning store, and record a scoped receipt. Provider and portfolio integrations are provisional and cannot block a standalone synthetic fixture.

<!-- OBS-v1 -->
## Worker observability acceptance

Each active role inherits the stage-specific signal contract and operation proof. Embedded work uses the serving host. Preserve explicitly disabled roles and document their activation gate. See [Civ n OBS-v1](../observability.md#task-observe).
