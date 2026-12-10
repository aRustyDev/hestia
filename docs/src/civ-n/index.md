# Civ n: initial system design

Status: Phase 1 candidate, not an approved architecture or implementation. [Sources and evidence](sources.md) · [Operations and seams](initial-seams.md).

Civ n explores a Cloudflare-hosted control plane compatible with selected TerraPod workflows, with an isolated Linux execution environment. The native Kubernetes/FastAPI deployment, Cloudflare Workers control plane, and Linux runner are separate security and runtime environments. The initial proposal retains native semantics as the reference, ports a bounded contract with differential tests, and keeps unqualified capabilities native or deferred. No claim of full TerraPod or TFE compatibility follows from the fork's proof.

**First useful operator slice.** An authorized operator creates or selects an explicitly linked OpenTofu workspace, admits a run from a pinned configuration, observes a remote plan and logs, reviews the exact saved plan, and explicitly approves its apply. An isolated Linux runner claims the authorized phase, applies the reviewed artifact, and commits state under a fenced authority. The operator sees a durable outcome or an actionable uncertain/diverged state. A plan-only run ends after planning. Use synthetic provider infrastructure and a bounded test workspace until real credentials, isolation, and recovery are qualified. VCS integration, real provider mutations, automated retention, and broader engines are not prerequisites for the first isolated plan; a real apply requires the full safety gates below.

The proposal has one authoritative control-plane writer for run, workspace and state metadata; immutable or version-bound artifact storage; a separately isolated runner that cannot independently decide approval or authority; and a credential broker scoped to a run and phase. A Worker-facing API authenticates and authorizes callers. These are responsibility boundaries, not a decision to deploy one Worker per box. The exact database, locking primitive, object store and runner substrate remain open. Operations and failure handling are listed in [initial seams](initial-seams.md).

**Required before a real apply:** prove single admission and claim under concurrency and lost replies; bind approval to exact plan, source and state version; reject stale claims and credentials; fence state writes; preserve and reconcile interrupted apply without blind replay; verify encryption, access, secret lifecycle and isolation; establish a recoverable operator path; and qualify provider consistency, durability, limits, deletion and bootstrap in the intended account. The fork's local success does not satisfy these gates for a hosted deployment or the newer upstream revision.

**Compatibility policy.** Maintain an explicit operation-by-operation matrix for the TFE and native APIs, status codes and representations, authentication, engine behavior, UI and event streams. Unsupported operations must fail clearly, not suggest parity. OpenTofu is the first engine; Terraform, Terragrunt, Pulumi and Ansible behavior require separate decisions and evidence. Upstream remains authoritative for its own release, not automatically for an independently implemented service.

## Revised architecture — Phase 3

<a id="app-civ-n"></a>

This revision supersedes the initial deployment hypotheses above while retaining them as history. It proposes hosted qualification in a production-target design; the first executable lane is an isolated **synthetic OpenTofu plan**, not a real provider apply. See [revised seams and source deltas](revised-seams.md) for contracts, alternatives, provider qualifications and gates. No hosted behavior is asserted.

[Deployment and readiness](deployment.html) · [Trust boundaries](boundaries.html) · [Block tree](blocks.html) · [Primary blueprint](blueprint.html) · [Bundle manifest](bundle.json)

### Logical roles and operating criteria

Healthy measures progress or liveness; Ready means admission of the specified work is safe. These are proposed criteria, not observed health.

<a id="svc-gateway"></a>
**S1 Gateway:** Healthy: serves authenticated protocol requests. Ready: identity and private control transport work and supported routes are configured. Gateway maps native/TFE protocols but does not own state.

<a id="svc-control"></a>
**S2 Control:** Healthy: command loop and authoritative store respond. Ready: schema, authority epoch, transactional guards and required protected storage are verified; quarantine affected workspace when uncertain. Control is the sole metadata writer.

<a id="svc-transfer"></a>
**S3 Transfer:** Healthy: transfer endpoint responds. Ready: private staging and protected sealing paths pass access and integrity checks; no runner may promote, overwrite or delete a seal.

<a id="svc-broker"></a>
**S4 Broker:** Healthy: issuance service responds. Ready: issuer, policy, expiry and revocation checks pass; deny issuance for quarantined or unclaimed phases.

<a id="svc-runner"></a>
**S5 Linux runner:** Healthy: isolated job reports progress. Ready: a valid phase claim, pinned image, isolation, capacity and credential policy pass. A live job does not imply its provider effect is known.

<a id="svc-delivery"></a>
**S6 Delivery:** Healthy: outbox poller progresses. Ready: durable event claims and destination configuration work; paused delivery does not block authority or imply event delivery.

### Phase 4 specifications

[Worker and companion role specifications and flows](workers/index.md) define the proposed contracts, operating conditions and failure handling. They remain design documents; no live resources or effects were exercised.

### Phase 5 inventories

[Data lineage, copies and permissions](data-permissions/index.md) trace the proposed synthetic workspace and identify future qualification and cleanup evidence.

### Phase 6 runtime assessment

[Runtime options and paired qualification](runtime/index.md) compare role-stage choices without assuming performance improvements or changing the Linux execution and authority boundaries.

### Reconciled stage sequence

The [canonical prospective stages](stages/index.md) supersede earlier stage sequencing where it differs, while retaining the independent drafts as history. The [provisional portfolio registry](stages/portfolio.md) records separately gated integrations. No stage qualification is claimed.

### Phase 10 task conversion

[Task bundle](tasks/index.md) contains the proposed machine-readable graph, role-stage records, independent plan and effect gates, and resource retirement work.

### Phase 11 roadmap

The [delivery roadmap](roadmap/index.md) derives stage milestones, bootstrap and lifecycle obligations from the independently reviewed task graph.

### Phase 12 decisions

The [decision status index](adrs/index.md) records design boundaries, conditional choices and deferred capabilities with task and evidence links.
