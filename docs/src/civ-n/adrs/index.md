# Civ n architecture decision records

Status index derived from accepted roadmap `a6db6582fd456745ae70bb1e72fce9012cacbfaa` and task graph `2eb645b09bc300b6601924dc1c9a58066440e680`. These are reviewed design directions and open qualifications. They are not evidence of human deployment approval, hosted operation or provider effects. Owners are functions and named people remain unassigned. No prior decision is superseded by these records. Missing qualification remains a block or explicit exclusion, not an approval.

Existing identifiers remain unchanged. The revised seams **D1 decision** means one writer per workspace. The data lineage table **D1 hop** means its first synthetic data-flow step. **Cloudflare D1** means the database product. C1–C8 are contracts and PC1–PC5 are provisional portfolio interfaces, not new decisions.

| ADR | Decision | Status |
| --- | --- | --- |
| [ADR-01](#adr-01) | Profile and evidence | Narrowed baseline for qualification |
| [ADR-02](#adr-02) | Authority and placement | Adopted design boundary with conditional product |
| [ADR-03](#adr-03) | Plan command and current read | Adopted design boundary |
| [ADR-04](#adr-04) | Protected transfer and bearer access | Adopted seal boundary with bearer mode deferred |
| [ADR-05](#adr-05) | Linux execution and grant custody | Adopted boundary with substrate open |
| [ADR-06](#adr-06) | Guarded apply and live activation | Conditional future capability |
| [ADR-07](#adr-07) | Recovery quarantine and restore | Adopted boundary with operator authority unverified |
| [ADR-08](#adr-08) | Events retention and copies | Polling and guarded manual retention selected, automation deferred |
| [ADR-09](#adr-09) | Stage operations and self-service | Adopted stage sequence with conditional hosted capabilities |
| [ADR-10](#adr-10) | VCS and compatibility extensions | Deferred or separately conditional |
| [ADR-11](#adr-11) | Worker language and runtime | TS baseline with Rust alternatives conditional |
| [ADR-12](#adr-12) | Portfolio integration | Each contract provisional and separately gated |

[Canonical stages](../stages/index.md) · [Roadmap](../roadmap/index.md) · [Sources](../sources.md) · [Contracts](../revised-seams.md) · [Tasks](../tasks/index.md) · [Portfolio](../stages/portfolio.md)

<a id="adr-01"></a>
## ADR-01 Profile and evidence

**Status and scope**  Narrowed baseline for qualification. Stages PoC through Production plan. Accountable function is Protocol and conformance owner. A named person is unassigned.

**Context and rationale**  Pinned synthetic OpenTofu plan and selected native/TFE operations provide a bounded first profile. Current native and fork beta.7 are separate evidence.

**Alternatives and consequences**  Full parity, other engines and unphased or late terminal operations are not inherited. Native remains available for its own profile. Exact source, role, route, status, relationship, rights and bytes require differential results. Current native permits unphased skew and only phase-scoped final log/profile writes inside two minutes of recorded terminal time. Candidate denies absent phase and all late writes and reads.

**Activation, fallback and revisit**  Revisit each extension only with an independently reviewed operation-specific oracle and activation task. Historical 22-case beta.7 receipt is 16 pass, three fail, one unimplemented and two blocked. A separate state snapshot matched synthetic bytes and interrupted apply differed in terminal status and state head.

**Trace**  C1, C8. [T00](../tasks/index.md#t00) · [W-poc](../tasks/index.md#w-poc) · [T-oracle](../tasks/index.md#t-oracle) · [W-prototype](../tasks/index.md#w-prototype) · [W-mvp](../tasks/index.md#w-mvp). [Pinned evidence](../sources.md).


<a id="adr-02"></a>
## ADR-02 Authority and placement

**Status and scope**  Adopted design boundary with conditional product. Stages All stages. Accountable function is Control and native service owners. A named person is unassigned.

**Context and rationale**  One writer owns each workspace, its claims, head, history, receipts and outbox. Gateway transport does not replace control authorization.

**Alternatives and consequences**  A locally co-released fixture shares privileges. Native remains sole writer of native workspaces. A Durable Object could own an entire partition later, but a lease over an independently writable database cannot provide one atomic authority. Cloudflare D1 placement is conditional on transactional and restore qualification. Unknown ownership blocks live activation. Migration needs external freeze, drain, old-writer and issuer denial, inventory and fresh epoch.

**Activation, fallback and revisit**  Revisit product choice on measured constraints and equivalent authority proof. Reverse migration after new work is another fenced handoff, not a code rollback.

**Trace**  C1, C3, C8. [T-hosted-preflight](../tasks/index.md#t-hosted-preflight) · [T-startup](../tasks/index.md#t-startup) · [T-handoff](../tasks/index.md#t-handoff) · [T-live](../tasks/index.md#t-live). [Pinned evidence](../sources.md).


<a id="adr-03"></a>
## ADR-03 Plan command and current read

**Status and scope**  Adopted design boundary. Stages All stages. Accountable function is Control, gateway, transfer and test owners. A named person is unassigned.

**Context and rationale**  Scoped replay identity and payload digest return the original durable receipt for identical retries and reject changed payload.

**Alternatives and consequences**  An unguarded batch or post-commit check cannot restore atomicity. Plan completion is not apply approval. Control atomically guards epoch, phase, generation, lease, source, engine, head and attested seal while recording result, receipt and outbox. Plan-only leaves head unchanged. Reads recheck current object authorization and return exact sealed bytes.

**Activation, fallback and revisit**  For [W-mvp](../tasks/index.md#w-mvp), an authorized isolated controlled interleaving or qualified store-level fixture must observe the losing C8 predicate affect zero rows inside the actual Cloudflare D1 transaction. An independent scoped reader compares head, history, phase, receipt and outbox before and after and verifies no loser write. Front-door rejection is insufficient. Another sole authority requires equivalent transactional evidence. Revisit wire formats through conformance review.

**Trace**  C1, C8. [W-poc](../tasks/index.md#w-poc) · [W-prototype](../tasks/index.md#w-prototype) · [W-mvp](../tasks/index.md#w-mvp) · [T-startup](../tasks/index.md#t-startup). [Pinned evidence](../sources.md).


<a id="adr-04"></a>
## ADR-04 Protected transfer and bearer access

**Status and scope**  Adopted seal boundary with bearer mode deferred. Stages All stages. Accountable function is Transfer and data custodians. A named person is unassigned.

**Context and rationale**  Unique runner staging is separated from a protected create-only seal. Verify version-bound source or final protected bytes and digest before trusted attestation.

**Alternatives and consequences**  Runner digest, key name or multipart ETag alone is insufficient. Prefer per-request mediated reads. Collision compares content, metadata failure leaves a recoverable orphan and runner cannot overwrite, delete or promote seals. A bearer URL remains reusable until expiry and a downloaded copy cannot be recalled.

**Activation, fallback and revisit**  Direct bearer activation has no approved task or release gate. Keep it excluded until a separately reviewed decision covers recipient, TTL, replay, leakage and revocation.

**Trace**  C2, C8. [W-mvp](../tasks/index.md#w-mvp) · [T-retention](../tasks/index.md#t-retention). [Pinned evidence](../sources.md).


<a id="adr-05"></a>
## ADR-05 Linux execution and grant custody

**Status and scope**  Adopted boundary with substrate open. Stages All stages. Accountable function is Runner, issuer and security owners. A named person is unassigned.

**Context and rationale**  A pinned isolated Linux process executes each phase. Control records intent and permit before broker issues scoped tenant, workspace, run, phase, audience and generation grant.

**Alternatives and consequences**  Workers, Rust Wasm and job launchers do not execute arbitrary provider programs or authorize their effects. Unknown issuance blocks overlapping authority. Deployers with bound secrets are data privileged. Actual key custody, provider expiry and independently enforceable revocation remain open.

**Activation, fallback and revisit**  Test scope, termination, egress and next-job residue. App-token revocation or observing a stopped job does not settle a provider session.

**Trace**  C1, C4. [T-hosted-preflight](../tasks/index.md#t-hosted-preflight) · [T-startup](../tasks/index.md#t-startup) · [T-effect](../tasks/index.md#t-effect). [Pinned evidence](../sources.md).


<a id="adr-06"></a>
## ADR-06 Guarded apply and live activation

**Status and scope**  Conditional future capability. Stages MVP rehearsal and Production apply. Accountable function is Control, issuer and independent release owners. A named person is unassigned.

**Context and rationale**  Apply requires current rights and source, a human approval bound to exact plan, engine, lineage, head and generation, an active claim, permit and grant.

**Alternatives and consequences**  Automatic retry after a possible provider effect is rejected. A synthetic plan or rehearsal never transfers authority or credentials to production. The state commit atomically guards epoch, phase, lease, seal, head, serial and lineage with history, receipt and outbox. For [T-effect](../tasks/index.md#t-effect), an authorized isolated controlled interleaving or qualified store-level fixture must observe the losing C3 predicate affect zero rows inside the actual Cloudflare D1 transaction. An independent scoped reader compares head, history, phase, receipt and outbox before and after and verifies no loser write. Front-door rejection is insufficient. Another sole authority requires equivalent transactional evidence.

**Activation, fallback and revisit**  [T-effect](../tasks/index.md#t-effect) follows [G-mvp](../tasks/index.md#g-mvp) and requires a separately authorized disposable account, operation and credentials. [T-live](../tasks/index.md#t-live) requires [G-production](../tasks/index.md#g-production), T-effect and guarded [T-retention](../tasks/index.md#t-retention), plus independent security and recovery owner approval. Resolve workspace ownership fail-closed and require [T-handoff](../tasks/index.md#t-handoff) for an existing native-owned workspace. Separately activate each workspace, provider and account, then obtain current human approval for each run.

**Trace**  C1, C2, C3, C4. [T-effect](../tasks/index.md#t-effect) · [T-live](../tasks/index.md#t-live) · [T-handoff](../tasks/index.md#t-handoff). [Pinned evidence](../sources.md).


<a id="adr-07"></a>
## ADR-07 Recovery quarantine and restore

**Status and scope**  Adopted boundary with operator authority unverified. Stages MVP and Production. Accountable function is Independent recovery custodian. A named person is unassigned.

**Context and rationale**  A lost reply first queries the original operation ID and payload digest. Unknown provider effect quarantines the same workspace and blocks new work, issuance and publication.

**Alternatives and consequences**  Other independently qualified clean workspaces may keep plan-only service. Timeout, job exit, old head, 404 or queue acknowledgment cannot prove rollback. Fence external writers and grants, revoke or demonstrate expiry, settle in-flight calls and compare actual provider inventory and engine state. Restore isolated metadata only after external fence and artifact, key and receipt checks. Deny old identities and restored approvals before fresh epoch.

**Activation, fallback and revisit**  Keep uncertainty under named hold. No independently enforceable fence or recovery authority means no resumption. Revisit on provider, policy or authority change.

**Trace**  C3, C4, C8. [T-effect](../tasks/index.md#t-effect) · [T-startup](../tasks/index.md#t-startup) · [T-live](../tasks/index.md#t-live) · [T-handoff](../tasks/index.md#t-handoff). [Pinned evidence](../sources.md).


<a id="adr-08"></a>
## ADR-08 Events retention and copies

**Status and scope**  Polling and guarded manual retention selected, automation deferred. Stages MVP and Production. Accountable function is Delivery, retention and data owners. A named person is unassigned.

**Context and rationale**  Control records outbox in the winning transaction and polling is sufficient. Retention reserves eligibility, prevents new references and protects latest, diverged, active, actionable and held objects.

**Alternatives and consequences**  Optional Workflows, Queues and K2 are not authority. KV is only a disposable public-safe projection. Delivery must handle duplicate IDs, acknowledgments and DLQ. Direct origin verification and delete-before-ack recovery are required. Client copies, backups, PITR, keys and exports retain independent custody.

**Activation, fallback and revisit**  [T-delivery](../tasks/index.md#t-delivery) qualifies a scoped delivery path and does not authorize any particular product or orchestrator. Workflows, Queues and K2 each require an assigned accountable owner and separately reviewed activation scope and evidence, otherwise remain excluded. Mandatory transactional outbox and polling remain available. Automatic retention has no approved task or release gate. Continue exclusion until separately reviewed race, restart, owner and activation work exists. A 404 is only scoped readback.

**Trace**  C5, C6. [T-delivery](../tasks/index.md#t-delivery) · [T-retention](../tasks/index.md#t-retention) · [T-retire](../tasks/index.md#t-retire). [Pinned evidence](../sources.md).


<a id="adr-09"></a>
## ADR-09 Stage operations and self-service

**Status and scope**  Adopted stage sequence with conditional hosted capabilities. Stages All stages. Accountable function is Platform and release operator. A named person is unassigned.

**Context and rationale**  PoC and Prototype are local. MVP qualifies hosted synthetic plan. Production plan can progress independently of effect rehearsal and live activation.

**Alternatives and consequences**  Optional early product probes are scoped observations only. Failed isolated pools receive no dispatch or issuance. Account, tier, scope, quota, placement, restore and cleanup remain unknown. A separate qualified Linux pool can replace a failed pool, otherwise remain local. Native fallback owns native W exclusively.

**Activation, fallback and revisit**  Require documented self-service checks for each capability. If Support is needed, block, narrow, defer or use a separately qualified fallback. Recheck on version, policy, account, provider or image changes.

**Trace**  C1, C2, C4, C8. [T00](../tasks/index.md#t00) · [T-hosted-preflight](../tasks/index.md#t-hosted-preflight) · [T-measure](../tasks/index.md#t-measure) · [T-startup](../tasks/index.md#t-startup). [Pinned evidence](../sources.md).


<a id="adr-10"></a>
## ADR-10 VCS and compatibility extensions

**Status and scope**  Deferred or separately conditional. Stages Post-core conditional. Accountable function is Protocol and VCS owners. A named person is unassigned.

**Context and rationale**  Manual pinned source is sufficient for the selected plan path. The fork merge-then-apply fixture is historical input, not current-native parity.

**Alternatives and consequences**  Automatic VCS, configure, listener lifecycle, SSE, browser, Terraform, Terragrunt, Pulumi and Ansible require separate scope. Test signature, replay and current binding as well as zero-change configure, sibling merge, module-impact exclusion, latest-at-head and capability-derived claim cases.

**Activation, fallback and revisit**  Broader engines and listener or UI extensions have no approved task or release gate. Keep excluded or separately propose and review graph changes before activation.

**Trace**  C7. [T-oracle](../tasks/index.md#t-oracle) · [T-vcs](../tasks/index.md#t-vcs). [Pinned evidence](../sources.md).


<a id="adr-11"></a>
## ADR-11 Worker language and runtime

**Status and scope**  TS baseline with Rust alternatives conditional. Stages All stages. Accountable function is Runtime and security owners. A named person is unassigned.

**Context and rationale**  Existing TypeScript Worker roles and separate Linux runner are the baseline. Whole Rust Worker or a bounded pure Rust Wasm kernel may be compared.

**Alternatives and consequences**  No Wasm language other than Rust is proposed. A native Go or Python process adds network, privilege and copy obligations. No key handling or authority is moved for speed. No language advantage is measured. Semantics, bindings, isolation, cleanup and security must pass before paired latency, CPU, memory, bytes and cost evaluation.

**Activation, fallback and revisit**  Revisit only with pinned comparable workloads, predeclared thresholds and independently scoped evidence. A failed or unsupported binding retains the simpler qualified path.

**Trace**  C1, C2, C3, C4, C8. [T-measure](../tasks/index.md#t-measure) · [T-runtime](../tasks/index.md#t-runtime). [Pinned evidence](../sources.md).


<a id="adr-12"></a>
## ADR-12 Portfolio integration

**Status and scope**  Each contract provisional and separately gated. Stages Conditional Production. Accountable function is Bilateral integration owners. A named person is unassigned.

**Context and rationale**  Credential references, current policy, isolated compute, managed artifact access and Catalog projections have distinct producers and consumers. None gates standalone synthetic plan.

**Alternatives and consequences**  Vault reference lookup does not revoke provider sessions. Policy errors deny. Catalog eventual facts cannot authorize effects. No shared Pande runner or automatic DB Ops, Data Ops, Registry, gud or pilot notification integration is assumed. Each bilateral pair must assign owners and agree version, scope, freshness, denial, outage, recovery and retirement. Failed compute halts its dispatch and issuance.

**Activation, fallback and revisit**  Use qualified standalone fixture or native authority as applicable. Retire adapters only after fencing old grants, settling sessions and recording denial and custody.

**Trace**  PC1, PC2, PC3, PC4, PC5. [T-pc1](../tasks/index.md#t-pc1) · [T-pc2](../tasks/index.md#t-pc2) · [T-pc3](../tasks/index.md#t-pc3) · [T-pc4](../tasks/index.md#t-pc4) · [T-pc5](../tasks/index.md#t-pc5). [Pinned evidence](../sources.md).


## Evidence and unresolved decisions

The source register pins upstream `30ff855ddb9a4e0de217f671f1a81180b707b352`, fork `45257031c7e3a568147af6ff154d0b0cb689fdac`, and beta.7 comparator `9f90abaad84d50556ee3bcd705eb9569439b5f35`. Fork fixture flags, Go transfer and SOPS helper are not production commitments. Duplicate fork migration prefixes 0034–0036 require classification before adoption. Official provider links describe documented mechanisms, not account qualification.

No new mandatory graph dependency is invented here. Direct bearer, automated retention and broader engines remain excluded until independently reviewed tasks and release gates exist. Human owners, scopes, jurisdiction, SLOs, provider settlement, historical decryption and independent restore authority remain open. Historical backward and forward drafts remain intact. A separate independent ADR review is required.

<!-- OBS-v1 -->
## Worker observability acceptance

OBS-v1 is the portfolio development requirement. Retain stronger service-specific restrictions. Any prohibited signal needs a reviewed alternative with an owner, test receipt and review trigger. Existing proposed sink and release decisions keep their status. See [Civ n OBS-v1](../observability.md#dec-obs-v1).
