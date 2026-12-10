# Backward stage analysis — independent draft

Status: Phase 7 draft from accepted pre-stage baseline `f0c2e908ff366f8679d3433fecc2d183627cb41b`; not canonical, approved, implemented or reconciled with a forward analysis. Derivation runs Production → MVP → Prototype → PoC. [Accepted seams and C1–C8](../revised-seams.md) · [role specs](../workers/index.md) · [data and permissions](../data-permissions/index.md) · [runtime assessment](../runtime/index.md) · [pinned sources](../sources.md). Local beta.7 fixture evidence and current upstream semantics are separate; neither proves hosted qualification or production parity. Each transition requires scoped executable evidence and review, not this document, a diagram, or results from a different profile.

## Production target → MVP obligations

**P7-PROD outcome.** One bounded, explicitly approved OpenTofu workspace, supported pinned engine/image and qualified provider profile may perform live apply only after independent admission, current authorization, exact plan/source/state approval, protected transfer, issuance, effect settlement, restore and operational evidence. An accountable operator, measured limits and cost, access and rollback procedures are prerequisites. S2 is sole workspace metadata authority; provider effects remain external. Native-owned workspaces remain native. No automatic VCS/configure, no-op PR head gate, broader engine, legacy listener/unphased token behavior, optional transport or portfolio integration enters the supported envelope without its own operation-scoped qualification.

| Role | Production disposition and earliest prerequisite |
| --- | --- |
| S1 Gateway | Qualified supported routes, current identity and authorization, mediated scoped reads. Depends on MVP route differential, denial and revocation evidence; unsupported operations explicitly fail or stay native. |
| S2 Control | One qualified authority with atomic C1/C3/C6/C8 receipts and outbox, fenced claims and externally enforced quarantine. Depends on MVP transaction, restore, fault and actual-effect evidence. |
| S3 Transfer | Qualified private stage and protected final seals, version/digest-bound attestation and guarded C6 deletion. Depends on MVP integrity, replacement race, read and origin-deletion evidence. |
| S4 Broker | Independently scoped live provider issuance after recorded intent/permit; operator can verify revocation or expiry and settle in-flight effects. Depends on separate disposable effect rehearsal and custody tests. |
| S5 Linux runner | Qualified isolated per-phase pinned image/engine and provider profile; execution only after claim, permission, approval and grant. Depends on Linux fault drills, limits and independent effect reconciliation. |
| S6 Delivery | Optional qualified outbox consumer or S2 polling; sink failure never changes authority. Depends on event-ID deduplication, retry/DLQ, privacy and destination qualification. |

**Fresh environment and acceptance.** Authorized operator selects a self-service account/tier and documented quota within measured envelope, a separately protected IaC state backend and identities. Exact provider permissions, account and tier remain qualification inputs. Provision identity and IaC state → private stores and metadata authority → private services/bindings and issuer → isolated Linux pool → public gateway → optional sink; apply schema under gated maintenance before compatible service release. Perform scoped read/deny, synthetic plan and C8 receipt, then separately approved bounded real operation only after all preceding gates. Record pinned build, schema, bindings, policy versions, source C, head H, signed-off owner, operation receipts, actual provider inventory, limit/cost and restore/old-principal-denial evidence. Recheck freshness at claim. If required self-service enablement, revocation, restore or cleanup is unavailable, remain in MVP/native; do not rely on Support.

**Authority migration and rollback.** Before transfer independently close old admissions and issuance, fence old writer from outside moving/restored authority, reconcile or hold attempts, and compare source, head, audit, receipts, approvals and actual provider inventory. Verify old writer and grants denied before minting a fresh epoch and enabling exactly one new writer. Once new authority accepts work, reversal requires a verified reverse handoff and independent fencing; code rollback cannot undo external effects. On unknown effect quarantine, preserve evidence and block issuance until provider operations and engine state are independently reconciled. Retire the old path only after readback, retained-history obligations and owner sign-off.

## MVP → Prototype obligations

**P7-MVP outcome.** An isolated hosted, independently usable synthetic plan lane with current-upstream differential cases, qualified private bindings, one guarded metadata authority, protected stage/seal, audited synthetic issuer and real isolated Linux execution. A separately authorized **disposable provider-effect rehearsal** exercises external observation, independent revocation and state commit; it is a separate gate for Production, and its failure does not invalidate or expand the plan lane. No live provider permit is issued in the synthetic lane; no portfolio connection is required.

| Role | MVP disposition and prerequisite |
| --- | --- |
| S1 | Hosted scoped gateway and mediated C8 read; depends on Prototype captured route/error/authorization oracle and denied foreign actor. |
| S2 | Qualified guarded D1 authority or separately documented native-only fallback; depends on Prototype race, replay, claim and receipt tests. |
| S3 | Private staged/final protected objects and digest attestation; depends on Prototype replacement and corruption tests and self-service storage checks. |
| S4 | Audited synthetic issuer; only the separately scoped rehearsal may use disposable provider grant after independent approval and intent/permit. Depends on Prototype no-live-credential discipline. |
| S5 | Real isolated Linux OpenTofu plan under pinned image and synthetic inputs; separately gated rehearsal tests process death and provider settlement. Depends on Prototype local kill and cleanup drills. |
| S6 | Optional qualified destination or authoritative S2 polling; depends on Prototype duplicate/failure cases, not on a queue for authority. |

**Provision and qualify.** An authorized operator identifies a disposable account/tier, quotas, separate IaC state and short-lived roles; create state/identity → metadata/store → private role bindings → isolated Linux job → gateway → optional delivery. Capture current-native wire/phase comparison against identical synthetic cases, including payloads, denials, status and resulting state, plus guarded database and final-seal races, lost responses, scoped reads, rotation, restore and deletion readback. Independently rebuild from empty resources, inject partial failures, measure bounded cost/capacity and record exact role digests and environment. Rehearsal evidence must include grant revocation or demonstrated expiry and real provider inventory before it can qualify Production. Hosted product probe results are scoped to their exact account and operation; an unavailable binding or self-service check triggers native fallback or blocks that capability.

**Failure and rollback.** Freeze admission and issuance, drain/fence jobs, query C3/C8 receipts on lost replies and preserve unknown effects and artifacts. Roll back only compatible versions after an independent external fence; metadata restoration is not provider rollback. Retain an operator, location and review deadline for any unresolved rehearsal; do not retire held resources merely to close the stage.

## Prototype → PoC obligations

**P7-PROTOTYPE outcome.** Reproducible local private-role topology or faithful simulation with isolated local Linux OpenTofu on synthetic data, plus current-native oracle capture. No live provider effects. Optional isolated hosted product probes require separate scope and authorization and do not turn fixture results into hosted conformance.

| Role | Prototype disposition and prerequisite |
| --- | --- |
| S1 | Split or faithfully simulated protocol boundary; exercises scoped auth, error and reader routes. Depends on PoC authorized read and foreign denial. |
| S2 | Local sole authority with transaction races, replay, stale generation, C8 recovery and mocked restore interleavings. Depends on PoC stable operation IDs and head invariant. |
| S3 | Private staged/protected seal boundary with final-byte verification, replacement and wrong-scope tests. Depends on PoC digest/readback vector. |
| S4 | Synthetic scoped issuer and durable issuance receipt; no live credentials. Depends on PoC synthetic identity and explicit denied issuance. |
| S5 | Real local isolated Linux process with pinned synthetic config and bounded resource/kill tests. Depends on PoC reproducible image and input hashes. |
| S6 | Optional local outbox consumer or direct S2 polling; exercise duplicate, retry and dead-letter without domain writes. |

**Setup and exit.** Use a local toolchain and pinned lockfiles/images, isolated local stores and test identities; any hosted probe has a separate disposable account/tier, permissions and IaC state. Provision fixture identity/store → S2 → S3/S4 → Linux runner → S1 → optional S6. Capture native and candidate route and phase expectations separately for the current pinned upstream and historical beta.7, including exact source and candidate digests. Run transaction contention, stale claims at same head, seal replacement, denied reads, lost reply and C8 receipt, synthetic approval and mocked apply/restore failures. Mock provider observations establish fixture behavior only. Record negative results and blockers; a structural or documentation check is not the exit receipt.

## PoC minimum

**P7-POC outcome.** One authorized synthetic tenant and workspace with pinned configuration, one OpenTofu plan, exact protected plan byte/digest retrieval, denied foreign actor, identical receipt replay and unchanged state head. No live apply, automated VCS, retention-policy claim or production runner version is assumed.

| Role | PoC disposition and prerequisite |
| --- | --- |
| S1 | Synthetic authorized operator gateway, may co-release with S2 while preserving logical boundary. |
| S2 | Single fixture metadata writer, records admission, claim and C8 receipt; replay returns existing outcome. |
| S3 | Fixture private staging and create-only seal, possibly same deployment with distinct logical permissions; final digest verified. |
| S4 | Synthetic issuer or explicit no-grant path, no live credential; deny wrong scope. |
| S5 | Pinned isolated local Linux OpenTofu fixture with synthetic inputs and bounded resources. |
| S6 | Deferred or local non-authoritative observation; S2 direct read suffices. |

**Fresh setup and evidence.** A developer uses a local isolated account-free fixture, pinned tools and image, separate synthetic fixture state and short-lived test identities. Create fixture stores/identity → S2 and S3 → optional synthetic S4 → Linux runner → S1 → optional S6. Capture source/config/image digests, actor scope, exact plan bytes/digest, unchanged H, denial and replay receipt; distinguish beta.7 and current-native comparison if each is run. Fail closed if authorization, final seal or readback fails. Stop fixture, preserve sanitized vectors and receipts for Prototype, revoke synthetic identities and verify local resource cleanup. Never transfer live test credentials to the next stage.

## Transition contracts and evidence receivers

| Transition | Producer → consumer and portable handoff | Acceptance, freshness and rollback |
| --- | --- | --- |
| PoC → Prototype | Fixture operator → Prototype owner: pinned source/config and image digests, synthetic vectors, sanitized admission/C8 receipts, exact byte/digest comparison, H and foreign-denial result. | Consumer independently reproduces on the named revisions, proves no head change and no duplicate work on replay. Expired identities are replaced, not copied. If reproduction fails, remain PoC; destroy or hold resources per inventory below. |
| Prototype → MVP | Prototype owner → hosted qualification owner: current-native oracle and separate beta.7 comparison, trace and fault cases, versions, race/denial results and documented unresolved mismatches. | Consumer reruns relevant cases against hosted candidate and exact upstream, adds account-specific binding, restore and deletion evidence. Mocked effects cannot prove a real provider result. On failure remain local or native; preserve any held evidence. |
| MVP plan → Production plan service | Hosted plan owner → production operator/security reviewer: pinned role/build/schema and environment, operation-scoped compatibility, auth/read/seal/claim/receipt tests, fault/restore and self-service readbacks, limits/cost. | Reviewer rechecks versions, current permissions and expiration before enabling the bounded profile. Failure or stale evidence blocks enablement; freeze and fence before rollback. |
| Disposable effect rehearsal → Production apply | Rehearsal owner → independent operator/reviewer: separately approved provider scope, grant issuance/revocation or expiry, effect IDs, actual provider inventory, C3 and restore/recovery receipts, cleanup/holds. | Re-run or refresh for changed provider, image, credentials, authority or material configuration. Unknown effect, missing denial or incomplete reconciliation blocks live apply; rehearsal failure does not block the synthetic plan lane. |
| Native → candidate authority for W | Existing native owner and new operator → independent migration reviewer: frozen admissions, old-writer denial, reconciled attempts, source/head/audit/receipts/approvals and external inventory, proposed fresh epoch. | Compare and approve before enabling one writer. A later reversal is a new verified handoff; any unresolved grant or effect keeps W quarantined. |

Each producer retains a redacted, revision- and environment-bound evidence bundle and an accountable owner. Each consumer verifies its own permissions, versions and current readback; a previous receipt is evidence only for its original scope and time. Never transfer live credentials. Operation-specific acceptance for VCS/configure, zero-change/PR-head handling, other engines, legacy listeners, optional transports and portfolio links is separate from these transitions.

## Temporary resources, replacement and retirement

All retention durations and actual locations are unknown until stage-specific policy and account qualification. The named stage owner must maintain a resource inventory and inverse operation before stopping work. A hold has an owner, reason, protected objects and review deadline; lack of an owner blocks retirement.

| Temporary item and owner | Replacement / retention condition | Retirement evidence |
| --- | --- | --- |
| Synthetic tenants, workspaces, test identities and keys — stage fixture owner | Replaced by newly issued stage-specific synthetic identities; preserve sanitized vectors and receipts through downstream review. No credential is transferred. | Freeze access, revoke and verify old identity denied, inspect fixture scope and record remaining copies. |
| Local mock provider and native oracle snapshots — Prototype owner | Replaced by independently scoped hosted tests; retain pinned versions and redacted results for reproducibility. | Stop local service and delete eligible test data after consumer acceptance; separately inventory external caches and retained copies. |
| Staged uploads, multipart parts, orphan seals and test logs — transfer owner | C6 reservation and origin readback govern eligible cleanup; preserve referenced/actionable, latest, diverged, held and recovery artifacts. | Abort parts, delete exact eligible versions, verify direct origin and durable receipt. A failed readback or new hold prevents settlement. |
| Ephemeral Linux jobs, disks and synthetic credentials — runner owner | Replaced per attempt; hold encrypted forensic files and request IDs if effect or recovery is uncertain. | Fence and terminate jobs, revoke/expire grants, verify next job cannot read residual data and record deletion/hold. |
| Disposable effect rehearsal provider resources and credentials — rehearsal owner | Replaced only by qualified provider profile; preserve on uncertainty until independent inventory and settlement. | Verify provider-side effect disposition, denied old principal, in-flight settlement and owner acknowledgment. A 404 or local deletion alone does not prove physical erasure. |
| Optional delivery sink, queue/DLQ and local observation — delivery owner | Replace with qualified destination or S2 polling; retain undelivered IDs until explicit disposition. | Drain or record DLQ disposition, revoke sink credentials and verify resource removal without changing authoritative event history. |
| IaC state, test registry, backups/PITR, telemetry and external copies — infrastructure and data owners | Preserve provenance and minimum redacted evidence for downstream review; account for separate retention and recipients. | Verify resource lists and expiry independently; retain redacted teardown record outside fixture and note residual backup/log deadlines. |
| Old native or candidate writer, grants and rollback image — migration owner | Retain only for verified handoff or reverse-handoff procedure; once new work is admitted, a binary rollback alone is insufficient. | Independently deny old writer/grants, reconcile provider effects and retain migration receipts until policy expiry. |

**Cleanup for every stage.** Before: inventory IDs, owners, locations, recipients, holds, baseline and budgets; prepare restore keys, external fence and inverse operations. During: freeze admission/dispatch/issuance, drain or fence jobs and grants, reconcile actual provider operations, preserve uncertain evidence, reserve eligibility and prevent new references. After: verify exact owner-side listings and direct reads, revoke credentials and test old-principal denial, account for sibling resources, PITR, logs, exports and external copies, and record residual holds and deadlines. Continue a held-resource obligation until its named owner supplies resolution and readback. Teardown and recovery are distinct; no Support-dependent step is assumed.
