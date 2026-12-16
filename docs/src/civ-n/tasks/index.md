# Civ n task graph

Status: proposed, unexecuted. [Authoritative machine-readable graph](graph.json) contains every task, dependency, acceptance and cleanup field. This index projects the graph. [Stages](../stages/index.md) · [Contracts](../revised-seams.md) · [Permissions](../data-permissions/permissions.md). Functional owners are unassigned. Required conditional dependencies are fail-closed: resolve the predicate with evidence, and when true pass the named prerequisite before activation. Unknown workspace ownership blocks live activation.

<a id="t00"></a>
## T00 — Preflight, escrow and local bootstrap

**Role/stage:** S2 / poc · **Disposition:** required · **Owner:** fixture operator

**Depends on:** none

**Acceptance:**

- Pin revisions, lockfiles, synthetic W/C/H and Linux image; inventory ownership, baseline, isolated workspace, separate fixture state, credentials, holds, inverse operations and redacted evidence escrow.
- Verify local setup and denial without hosted access; no prior stage receipt required.
- Fixture developer produces release-scope matrix identifying enabled and excluded routes, engine, credentials, actor and environment; independent operator verifies it before local components consume it.
- Escrow exact file paths and hashes for source/config, image, receipts, rollback image and sanitized evidence in a separate owned local directory with hold deadline. Rehearse rollback/fence and independent readback before integrated PoC witness; no hosted account or portfolio service is required.

**Requirements:** R1, R2, O1, O2 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P1 developer local fixture; P2 CI synthetic build; P1 developer local fixture; P2 CI synthetic build. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [sources.md](../sources.md) · [index.md](../data-permissions/index.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** local fixture state, synthetic identities. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t00).

<a id="t-poc-s1"></a>
## T-poc-s1 — Gateway — poc

**Role/stage:** S1 / poc · **Disposition:** embedded verification · **Owner:** gateway owner

**Depends on:** [T00](#t00)

**Acceptance:**

- Authorize W and exact plan read; deny foreign, revoked and wrong-action subjects.
- Prove exact sealed result and unchanged state head H; no live effect.

**Requirements:** R1, O1, C1, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [gateway.md](../workers/gateway.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** poc gateway fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-poc-s1).

<a id="t-poc-s2"></a>
## T-poc-s2 — Control — poc

**Role/stage:** S2 / poc · **Disposition:** embedded verification · **Owner:** control owner

**Depends on:** [T00](#t00)

**Acceptance:**

- Enforce sole writer, scoped admission and claim, same-key replay, changed-payload conflict, stale same-head rejection and durable receipt with no partial success.
- Prove exact sealed result and unchanged state head H; no live effect.

**Requirements:** R2, R4, R5, R6, O2, O4, O5, O6, C1, C3, C8 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [control.md](../workers/control.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** poc control fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-poc-s2).

<a id="t-poc-s3"></a>
## T-poc-s3 — Transfer — poc

**Role/stage:** S3 / poc · **Disposition:** embedded verification · **Owner:** transfer owner

**Depends on:** [T00](#t00)

**Acceptance:**

- Stage and verify protected final bytes; reject replacement, bad digest, unauthorized read and overwrite.
- Prove exact sealed result and unchanged state head H; no live effect.

**Requirements:** R6, O6, C2, C8 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [transfer.md](../workers/transfer.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** poc transfer fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-poc-s3).

<a id="t-poc-s4"></a>
## T-poc-s4 — Broker — poc

**Role/stage:** S4 / poc · **Disposition:** embedded verification · **Owner:** broker owner

**Depends on:** [T00](#t00)

**Acceptance:**

- Persist claim intent and permit before scoped synthetic issuance; audit redacted receipt and deny wrong scope, expiry and replay.
- Prove exact sealed result and unchanged state head H; no live effect.

**Requirements:** R3, R5, O3, O5, C4 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [broker.md](../workers/broker.md)

**Before:** Inventory issuer, key versions, grant scopes and held sessions; establish independent revocation and synthetic-only scope.

**During:** Stop issuance on stale claim or unknown session; independently revoke or demonstrate expiry and settle in-flight calls.

**After:** Verify prior issuer and grant denial; preserve authorized historical decrypt capability and record holds.

**Resource custody:** poc broker fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-poc-s4).

<a id="t-poc-s5"></a>
## T-poc-s5 — Runner — poc

**Role/stage:** S5 / poc · **Disposition:** required · **Owner:** runner owner

**Depends on:** [T00](#t00)

**Acceptance:**

- Run pinned isolated Linux OpenTofu plan, phase claims and job cleanup; no live provider permit.
- Prove exact sealed result and unchanged state head H; no live effect.

**Requirements:** R3, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P9 isolated job workload identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [runner.md](../workers/runner.md)

**Before:** Inventory job identity, image, workspace, volumes, egress, grants and independent fence.

**During:** Stop dispatch to failed pool, fence launcher and quarantine unknown workspace; settle in-flight calls.

**After:** Verify old launcher denial, termination and next-job residual-data denial; retain held artifacts.

**Resource custody:** poc runner fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-poc-s5).

<a id="t-poc-s6"></a>
## T-poc-s6 — Delivery — poc

**Role/stage:** S6 / poc · **Disposition:** deferred verification · **Owner:** delivery owner

**Depends on:** [T00](#t00)

**Acceptance:**

- Verify polling-only path and absence of sink deployment, principal and domain write; optional delivery requires T-delivery.

**Requirements:** R8, O9, C5 · **Decision:** D1

**Permissions:** P4 scoped observer of S2 polling; no sink principal. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [delivery.md](../workers/delivery.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="g-poc"></a>
## G-poc — POC core exit

**Role/stage:** S2 / poc · **Disposition:** required · **Owner:** stage reviewer

**Depends on:** [T-poc-s1](#t-poc-s1), [T-poc-s2](#t-poc-s2), [T-poc-s3](#t-poc-s3), [T-poc-s4](#t-poc-s4), [T-poc-s5](#t-poc-s5), [T-poc-s6](#t-poc-s6), [W-poc](#w-poc)

**Acceptance:**

- Independent stage owner accepts only scoped evidence for all six cells; optional sink and effect rehearsal are not core prerequisites.
- Capture revisions, producer/consumer, environment, scope, expiry, negative evidence and unresolved holds.

**Requirements:** R1, R2, R3, R4, R6, O1, O2, O3, O4, O6, C1, C2, C4, C8 · **Decision:** D1

**Permissions:** P4 stage reviewer reads scoped redacted receipts; no runtime write. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="t-prototype-s1"></a>
## T-prototype-s1 — Gateway — prototype

**Role/stage:** S1 / prototype · **Disposition:** required · **Owner:** gateway owner

**Depends on:** [G-poc](#g-poc)

**Acceptance:**

- Authorize W and exact plan read; deny foreign, revoked and wrong-action subjects.
- Compare current-native oracle and candidate; inject kill, lost reply and partial restore with fixture-only effect evidence.

**Requirements:** R1, O1, C1, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [gateway.md](../workers/gateway.md)

**Issue references (status not inferred):** [#25](https://github.com/aRustyDev/terrapod/issues/25) · [#26](https://github.com/aRustyDev/terrapod/issues/26) · [#43](https://github.com/aRustyDev/terrapod/issues/43) · [#30](https://github.com/aRustyDev/terrapod/issues/30) · [#111](https://github.com/aRustyDev/terrapod/issues/111) · [#117](https://github.com/aRustyDev/terrapod/issues/117) · [#124](https://github.com/aRustyDev/terrapod/issues/124) · [#143](https://github.com/aRustyDev/terrapod/issues/143) · [#157](https://github.com/aRustyDev/terrapod/issues/157) · [#159](https://github.com/aRustyDev/terrapod/issues/159) · [#160](https://github.com/aRustyDev/terrapod/issues/160)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** prototype gateway fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-prototype-s1).

<a id="t-prototype-s2"></a>
## T-prototype-s2 — Control — prototype

**Role/stage:** S2 / prototype · **Disposition:** required · **Owner:** control owner

**Depends on:** [G-poc](#g-poc)

**Acceptance:**

- Enforce sole writer, scoped admission and claim, same-key replay, changed-payload conflict, stale same-head rejection and durable receipt with no partial success.
- Compare current-native oracle and candidate; inject kill, lost reply and partial restore with fixture-only effect evidence.

**Requirements:** R2, R4, R5, R6, O2, O4, O5, O6, C1, C3, C8 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [control.md](../workers/control.md)

**Issue references (status not inferred):** [#25](https://github.com/aRustyDev/terrapod/issues/25) · [#26](https://github.com/aRustyDev/terrapod/issues/26) · [#43](https://github.com/aRustyDev/terrapod/issues/43) · [#30](https://github.com/aRustyDev/terrapod/issues/30) · [#111](https://github.com/aRustyDev/terrapod/issues/111) · [#117](https://github.com/aRustyDev/terrapod/issues/117) · [#124](https://github.com/aRustyDev/terrapod/issues/124) · [#143](https://github.com/aRustyDev/terrapod/issues/143) · [#157](https://github.com/aRustyDev/terrapod/issues/157) · [#159](https://github.com/aRustyDev/terrapod/issues/159) · [#160](https://github.com/aRustyDev/terrapod/issues/160)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** prototype control fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-prototype-s2).

<a id="t-prototype-s3"></a>
## T-prototype-s3 — Transfer — prototype

**Role/stage:** S3 / prototype · **Disposition:** required · **Owner:** transfer owner

**Depends on:** [G-poc](#g-poc)

**Acceptance:**

- Stage and verify protected final bytes; reject replacement, bad digest, unauthorized read and overwrite.
- Compare current-native oracle and candidate; inject kill, lost reply and partial restore with fixture-only effect evidence.

**Requirements:** R6, O6, C2, C8 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [transfer.md](../workers/transfer.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** prototype transfer fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-prototype-s3).

<a id="t-prototype-s4"></a>
## T-prototype-s4 — Broker — prototype

**Role/stage:** S4 / prototype · **Disposition:** required · **Owner:** broker owner

**Depends on:** [G-poc](#g-poc)

**Acceptance:**

- Persist claim intent and permit before scoped synthetic issuance; audit redacted receipt and deny wrong scope, expiry and replay.
- Compare current-native oracle and candidate; inject kill, lost reply and partial restore with fixture-only effect evidence.

**Requirements:** R3, R5, O3, O5, C4 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [broker.md](../workers/broker.md)

**Before:** Inventory issuer, key versions, grant scopes and held sessions; establish independent revocation and synthetic-only scope.

**During:** Stop issuance on stale claim or unknown session; independently revoke or demonstrate expiry and settle in-flight calls.

**After:** Verify prior issuer and grant denial; preserve authorized historical decrypt capability and record holds.

**Resource custody:** prototype broker fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-prototype-s4).

<a id="t-prototype-s5"></a>
## T-prototype-s5 — Runner — prototype

**Role/stage:** S5 / prototype · **Disposition:** required · **Owner:** runner owner

**Depends on:** [G-poc](#g-poc)

**Acceptance:**

- Run pinned isolated Linux OpenTofu plan, phase claims and job cleanup; no live provider permit.
- Compare current-native oracle and candidate; inject kill, lost reply and partial restore with fixture-only effect evidence.

**Requirements:** R3, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P9 isolated job workload identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [runner.md](../workers/runner.md)

**Issue references (status not inferred):** [#25](https://github.com/aRustyDev/terrapod/issues/25) · [#26](https://github.com/aRustyDev/terrapod/issues/26) · [#43](https://github.com/aRustyDev/terrapod/issues/43) · [#30](https://github.com/aRustyDev/terrapod/issues/30) · [#111](https://github.com/aRustyDev/terrapod/issues/111) · [#117](https://github.com/aRustyDev/terrapod/issues/117) · [#124](https://github.com/aRustyDev/terrapod/issues/124) · [#143](https://github.com/aRustyDev/terrapod/issues/143) · [#157](https://github.com/aRustyDev/terrapod/issues/157) · [#159](https://github.com/aRustyDev/terrapod/issues/159) · [#160](https://github.com/aRustyDev/terrapod/issues/160)

**Before:** Inventory job identity, image, workspace, volumes, egress, grants and independent fence.

**During:** Stop dispatch to failed pool, fence launcher and quarantine unknown workspace; settle in-flight calls.

**After:** Verify old launcher denial, termination and next-job residual-data denial; retain held artifacts.

**Resource custody:** prototype runner fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-prototype-s5).

<a id="t-prototype-s6"></a>
## T-prototype-s6 — Delivery — prototype

**Role/stage:** S6 / prototype · **Disposition:** deferred verification · **Owner:** delivery owner

**Depends on:** [G-poc](#g-poc)

**Acceptance:**

- Verify polling-only path and absence of sink deployment, principal and domain write; optional delivery requires T-delivery.

**Requirements:** R8, O9, C5 · **Decision:** D1

**Permissions:** P4 scoped observer of S2 polling; no sink principal. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [delivery.md](../workers/delivery.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="g-prototype"></a>
## G-prototype — PROTOTYPE core exit

**Role/stage:** S2 / prototype · **Disposition:** required · **Owner:** stage reviewer

**Depends on:** [T-prototype-s1](#t-prototype-s1), [T-prototype-s2](#t-prototype-s2), [T-prototype-s3](#t-prototype-s3), [T-prototype-s4](#t-prototype-s4), [T-prototype-s5](#t-prototype-s5), [T-prototype-s6](#t-prototype-s6), [T-oracle](#t-oracle), [W-prototype](#w-prototype)

**Acceptance:**

- Independent stage owner accepts only scoped evidence for all six cells; optional sink and effect rehearsal are not core prerequisites.
- Capture revisions, producer/consumer, environment, scope, expiry, negative evidence and unresolved holds.

**Requirements:** R1, R2, R3, R4, R6, O1, O2, O3, O4, O6, C1, C2, C4, C8 · **Decision:** D1

**Permissions:** P4 stage reviewer reads scoped redacted receipts; no runtime write. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="t-mvp-s1"></a>
## T-mvp-s1 — Gateway — mvp

**Role/stage:** S1 / mvp · **Disposition:** required · **Owner:** gateway owner

**Depends on:** [G-prototype](#g-prototype), [T-hosted-preflight](#t-hosted-preflight)

**Acceptance:**

- Authorize W and exact plan read; deny foreign, revoked and wrong-action subjects.
- Rebuild fresh hosted environment, verify private bindings, entitlement, origin readback, isolated pool and scoped denials.

**Requirements:** R1, O1, C1, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [gateway.md](../workers/gateway.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** mvp gateway fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-mvp-s1).

<a id="t-mvp-s2"></a>
## T-mvp-s2 — Control — mvp

**Role/stage:** S2 / mvp · **Disposition:** required · **Owner:** control owner

**Depends on:** [G-prototype](#g-prototype), [T-hosted-preflight](#t-hosted-preflight)

**Acceptance:**

- Enforce sole writer, scoped admission and claim, same-key replay, changed-payload conflict, stale same-head rejection and durable receipt with no partial success.
- Rebuild fresh hosted environment, verify private bindings, entitlement, origin readback, isolated pool and scoped denials.

**Requirements:** R2, R4, R5, R6, O2, O4, O5, O6, C1, C3, C8 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [control.md](../workers/control.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** mvp control fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-mvp-s2).

<a id="t-mvp-s3"></a>
## T-mvp-s3 — Transfer — mvp

**Role/stage:** S3 / mvp · **Disposition:** required · **Owner:** transfer owner

**Depends on:** [G-prototype](#g-prototype), [T-hosted-preflight](#t-hosted-preflight)

**Acceptance:**

- Stage and verify protected final bytes; reject replacement, bad digest, unauthorized read and overwrite.
- Rebuild fresh hosted environment, verify private bindings, entitlement, origin readback, isolated pool and scoped denials.

**Requirements:** R6, O6, C2, C8 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [transfer.md](../workers/transfer.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** mvp transfer fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-mvp-s3).

<a id="t-mvp-s4"></a>
## T-mvp-s4 — Broker — mvp

**Role/stage:** S4 / mvp · **Disposition:** required · **Owner:** broker owner

**Depends on:** [G-prototype](#g-prototype), [T-hosted-preflight](#t-hosted-preflight)

**Acceptance:**

- Persist claim intent and permit before scoped synthetic issuance; audit redacted receipt and deny wrong scope, expiry and replay.
- Rebuild fresh hosted environment, verify private bindings, entitlement, origin readback, isolated pool and scoped denials.

**Requirements:** R3, R5, O3, O5, C4 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [broker.md](../workers/broker.md)

**Before:** Inventory issuer, key versions, grant scopes and held sessions; establish independent revocation and synthetic-only scope.

**During:** Stop issuance on stale claim or unknown session; independently revoke or demonstrate expiry and settle in-flight calls.

**After:** Verify prior issuer and grant denial; preserve authorized historical decrypt capability and record holds.

**Resource custody:** mvp broker fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-mvp-s4).

<a id="t-mvp-s5"></a>
## T-mvp-s5 — Runner — mvp

**Role/stage:** S5 / mvp · **Disposition:** required · **Owner:** runner owner

**Depends on:** [G-prototype](#g-prototype), [T-hosted-preflight](#t-hosted-preflight)

**Acceptance:**

- Run pinned isolated Linux OpenTofu plan, phase claims and job cleanup; no live provider permit.
- Rebuild fresh hosted environment, verify private bindings, entitlement, origin readback, isolated pool and scoped denials.

**Requirements:** R3, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P9 isolated job workload identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [runner.md](../workers/runner.md)

**Before:** Inventory job identity, image, workspace, volumes, egress, grants and independent fence.

**During:** Stop dispatch to failed pool, fence launcher and quarantine unknown workspace; settle in-flight calls.

**After:** Verify old launcher denial, termination and next-job residual-data denial; retain held artifacts.

**Resource custody:** mvp runner fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-mvp-s5).

<a id="t-mvp-s6"></a>
## T-mvp-s6 — Delivery — mvp

**Role/stage:** S6 / mvp · **Disposition:** deferred verification · **Owner:** delivery owner

**Depends on:** [G-prototype](#g-prototype), [T-hosted-preflight](#t-hosted-preflight)

**Acceptance:**

- Verify polling-only path and absence of sink deployment, principal and domain write; optional delivery requires T-delivery.

**Requirements:** R8, O9, C5 · **Decision:** D1

**Permissions:** P4 scoped observer of S2 polling; no sink principal. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [delivery.md](../workers/delivery.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="g-mvp"></a>
## G-mvp — MVP core exit

**Role/stage:** S2 / mvp · **Disposition:** required · **Owner:** stage reviewer

**Depends on:** [T-mvp-s1](#t-mvp-s1), [T-mvp-s2](#t-mvp-s2), [T-mvp-s3](#t-mvp-s3), [T-mvp-s4](#t-mvp-s4), [T-mvp-s5](#t-mvp-s5), [T-mvp-s6](#t-mvp-s6), [T-hosted-preflight](#t-hosted-preflight), [T-measure](#t-measure), [W-mvp](#w-mvp), [T-retention](#t-retention), [T-oracle](#t-oracle)

**Acceptance:**

- Independent stage owner accepts only scoped evidence for all six cells; optional sink and effect rehearsal are not core prerequisites.
- Capture revisions, producer/consumer, environment, scope, expiry, negative evidence and unresolved holds.

**Requirements:** R1, R2, R3, R4, R6, O1, O2, O3, O4, O6, C1, C2, C4, C8 · **Decision:** D1

**Permissions:** P4 stage reviewer reads scoped redacted receipts; no runtime write. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="t-production-s1"></a>
## T-production-s1 — Gateway — production

**Role/stage:** S1 / production · **Disposition:** required · **Owner:** gateway owner

**Depends on:** [G-mvp](#g-mvp)

**Acceptance:**

- Authorize W and exact plan read; deny foreign, revoked and wrong-action subjects.
- Before traffic test stale epoch and unavailable revocation; independently prove no grant, dispatch or effect and then fresh positive readiness.

**Requirements:** R1, O1, C1, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [gateway.md](../workers/gateway.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** production gateway fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-production-s1).

<a id="t-production-s2"></a>
## T-production-s2 — Control — production

**Role/stage:** S2 / production · **Disposition:** required · **Owner:** control owner

**Depends on:** [G-mvp](#g-mvp)

**Acceptance:**

- Enforce sole writer, scoped admission and claim, same-key replay, changed-payload conflict, stale same-head rejection and durable receipt with no partial success.
- Before traffic test stale epoch and unavailable revocation; independently prove no grant, dispatch or effect and then fresh positive readiness.

**Requirements:** R2, R4, R5, R6, O2, O4, O5, O6, C1, C3, C8 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [control.md](../workers/control.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** production control fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-production-s2).

<a id="t-production-s3"></a>
## T-production-s3 — Transfer — production

**Role/stage:** S3 / production · **Disposition:** required · **Owner:** transfer owner

**Depends on:** [G-mvp](#g-mvp)

**Acceptance:**

- Stage and verify protected final bytes; reject replacement, bad digest, unauthorized read and overwrite.
- Before traffic test stale epoch and unavailable revocation; independently prove no grant, dispatch or effect and then fresh positive readiness.

**Requirements:** R6, O6, C2, C8 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [transfer.md](../workers/transfer.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** production transfer fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-production-s3).

<a id="t-production-s4"></a>
## T-production-s4 — Broker — production

**Role/stage:** S4 / production · **Disposition:** required · **Owner:** broker owner

**Depends on:** [G-mvp](#g-mvp)

**Acceptance:**

- Persist claim intent and permit before scoped synthetic issuance; audit redacted receipt and deny wrong scope, expiry and replay.
- Before traffic test stale epoch and unavailable revocation; independently prove no grant, dispatch or effect and then fresh positive readiness.

**Requirements:** R3, R5, O3, O5, C4 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [broker.md](../workers/broker.md)

**Before:** Inventory issuer, key versions, grant scopes and held sessions; establish independent revocation and synthetic-only scope.

**During:** Stop issuance on stale claim or unknown session; independently revoke or demonstrate expiry and settle in-flight calls.

**After:** Verify prior issuer and grant denial; preserve authorized historical decrypt capability and record holds.

**Resource custody:** production broker fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-production-s4).

<a id="t-production-s5"></a>
## T-production-s5 — Runner — production

**Role/stage:** S5 / production · **Disposition:** required · **Owner:** runner owner

**Depends on:** [G-mvp](#g-mvp)

**Acceptance:**

- Run pinned isolated Linux OpenTofu plan, phase claims and job cleanup; no live provider permit.
- Before traffic test stale epoch and unavailable revocation; independently prove no grant, dispatch or effect and then fresh positive readiness.

**Requirements:** R3, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P9 isolated job workload identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [runner.md](../workers/runner.md)

**Before:** Inventory job identity, image, workspace, volumes, egress, grants and independent fence.

**During:** Stop dispatch to failed pool, fence launcher and quarantine unknown workspace; settle in-flight calls.

**After:** Verify old launcher denial, termination and next-job residual-data denial; retain held artifacts.

**Resource custody:** production runner fixture or deployment. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-production-s5).

<a id="t-production-s6"></a>
## T-production-s6 — Delivery — production

**Role/stage:** S6 / production · **Disposition:** deferred verification · **Owner:** delivery owner

**Depends on:** [G-mvp](#g-mvp)

**Acceptance:**

- Verify polling-only path and absence of sink deployment, principal and domain write; optional delivery requires T-delivery.

**Requirements:** R8, O9, C5 · **Decision:** D1

**Permissions:** P4 scoped observer of S2 polling; no sink principal. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [delivery.md](../workers/delivery.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="g-production"></a>
## G-production — PRODUCTION core exit

**Role/stage:** S2 / production · **Disposition:** required · **Owner:** stage reviewer

**Depends on:** [T-production-s1](#t-production-s1), [T-production-s2](#t-production-s2), [T-production-s3](#t-production-s3), [T-production-s4](#t-production-s4), [T-production-s5](#t-production-s5), [T-production-s6](#t-production-s6), [T-startup](#t-startup)

**Acceptance:**

- Independent stage owner accepts only scoped evidence for all six cells; optional sink and effect rehearsal are not core prerequisites.
- Capture revisions, producer/consumer, environment, scope, expiry, negative evidence and unresolved holds.

**Requirements:** R1, R2, R3, R4, R6, O1, O2, O3, O4, O6, C1, C2, C4, C8 · **Decision:** D1

**Permissions:** P4 stage reviewer reads scoped redacted receipts; no runtime write. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="t-oracle"></a>
## T-oracle — Current native differential oracle

**Role/stage:** S1 / prototype · **Disposition:** required · **Owner:** conformance owner

**Depends on:** [G-poc](#g-poc), [T-prototype-s1](#t-prototype-s1), [T-prototype-s2](#t-prototype-s2), [T-prototype-s3](#t-prototype-s3), [T-prototype-s4](#t-prototype-s4), [T-prototype-s5](#t-prototype-s5)

**Acceptance:**

- Capture method, route, actor, phase, time, status/body and before/after state for absent phase, terminal log/profile writes within and outside two minutes, late reads and other-route denial against exact current native and candidate.
- Candidate denies absent-phase and late reads/writes; retain intentional mismatches. Historical beta.7 receipts and separate state snapshot are never current-native evidence.

**Requirements:** R1, R3, O1, O3, C1 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action; P1 fixture developer; P11 synthetic test actors; P1 fixture developer; P11 synthetic test actors. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [sources.md](../sources.md) · [index.md](../stages/index.md)

**Issue references (status not inferred):** [#25](https://github.com/aRustyDev/terrapod/issues/25) · [#26](https://github.com/aRustyDev/terrapod/issues/26) · [#43](https://github.com/aRustyDev/terrapod/issues/43) · [#30](https://github.com/aRustyDev/terrapod/issues/30) · [#111](https://github.com/aRustyDev/terrapod/issues/111) · [#117](https://github.com/aRustyDev/terrapod/issues/117) · [#124](https://github.com/aRustyDev/terrapod/issues/124) · [#143](https://github.com/aRustyDev/terrapod/issues/143) · [#157](https://github.com/aRustyDev/terrapod/issues/157) · [#159](https://github.com/aRustyDev/terrapod/issues/159) · [#160](https://github.com/aRustyDev/terrapod/issues/160)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** local native oracle, scheduler shim. Replacement: Retain until T-measure hosted oracle replay accepts scoped redacted evidence or owner records abandonment; quarantine and holds override retirement. [Retirement](#ret-t-oracle).

<a id="t-hosted-preflight"></a>
## T-hosted-preflight — Self-service hosted bootstrap and safe fallback

**Role/stage:** S2 / mvp · **Disposition:** required · **Owner:** infrastructure owner

**Depends on:** [G-prototype](#g-prototype)

**Acceptance:**

- Provision only resource and configuration capability in an authorized isolated environment, not a completed serving plan. Record account/tier, selectors, permission scopes, location, quotas, budget, separate IaC state, restore and teardown capability.
- Create identity/state, metadata/store, private bindings, independently qualified isolated pool and gateway configuration in order. Role tasks prove serving behavior. Failed pool receives no dispatch or issuance. Native fallback remains sole owner of native W.
- Independent operator verifies self-service permission/placement/limit denials, restore and teardown plus actual rollback readbacks for each enabled hosted capability before admission; narrow or defer if Support is required.

**Requirements:** R1, R2, R3, O1, O2, O3, C1, C2, C4 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P3 bootstrap operator scoped management; P4 observer readback; P3 bootstrap operator scoped management; P4 observer readback. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [sources.md](../sources.md) · [permissions.md](../data-permissions/permissions.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** hosted fixture account resources, isolated pool, IaC state. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-hosted-preflight).

<a id="t-measure"></a>
## T-measure — Matched native and candidate plan measurement

**Role/stage:** S5 / mvp · **Disposition:** required · **Owner:** measurement owner

**Depends on:** [T-hosted-preflight](#t-hosted-preflight), [T-oracle](#t-oracle), [T-mvp-s1](#t-mvp-s1), [T-mvp-s2](#t-mvp-s2), [T-mvp-s3](#t-mvp-s3), [T-mvp-s4](#t-mvp-s4), [T-mvp-s5](#t-mvp-s5)

**Acceptance:**

- Check exact correctness and denials first, then measure matched native/candidate workload with pinned inputs, image, environment and concurrency.
- Report latency, contention, queue/runner, resource and cost scope, uncertainty and unavailable metrics; do not infer language improvement.
- Replay canonical current-native wire/phase oracle against exact hosted candidate and native revisions, preserving beta.7 verdict, separate state snapshot and interrupted-apply discrepancy as distinct evidence.

**Requirements:** R3, O3 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P4 scoped metrics observer; P9 isolated job identity; P4 scoped metrics observer; P9 isolated job identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [measurement.md](../runtime/measurement.md)

**Before:** Inventory job identity, image, workspace, volumes, egress, grants and independent fence.

**During:** Stop dispatch to failed pool, fence launcher and quarantine unknown workspace; settle in-flight calls.

**After:** Verify old launcher denial, termination and next-job residual-data denial; retain held artifacts.

<a id="t-startup"></a>
## T-startup — Startup security and readiness gate

**Role/stage:** S4 / production · **Disposition:** required · **Owner:** security reviewer

**Depends on:** [G-mvp](#g-mvp), [T-production-s1](#t-production-s1), [T-production-s2](#t-production-s2), [T-production-s3](#t-production-s3), [T-production-s4](#t-production-s4), [T-production-s5](#t-production-s5)

**Acceptance:**

- Before admitting production traffic restart with stale epoch and unavailable revocation evidence. Independently observe S1 deny, S2 withhold claim, S3 deny unauthorized transfer, S4 issue no grant, S5 dispatch no job/effect and S6 gain no authority.
- Record per-role negative receipts and fresh positive readiness after valid rights and revocation evidence.
- Separately drill partial restore: externally fence old owner, deny restored historical approvals and grants, reconcile protected artifacts and mint a fresh epoch before reopening affected workspace. Clean plan-only workspaces need neither migration nor provider effects.

**Requirements:** R1, R2, R3, R5, O1, O2, O3, O5, C1, C4 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant; P4 scoped observer; P8 issuer denial; P9 launcher denial; P4 scoped observer; P8 issuer denial; P9 launcher denial. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [broker.md](../workers/broker.md)

**Before:** Inventory issuer, key versions, grant scopes and held sessions; establish independent revocation and synthetic-only scope.

**During:** Stop issuance on stale claim or unknown session; independently revoke or demonstrate expiry and settle in-flight calls.

**After:** Verify prior issuer and grant denial; preserve authorized historical decrypt capability and record holds.

<a id="t-retention"></a>
## T-retention — Manual guarded C6 and custody

**Role/stage:** S3 / mvp · **Disposition:** required · **Owner:** retention owner

**Depends on:** [T-hosted-preflight](#t-hosted-preflight), [T-mvp-s2](#t-mvp-s2), [T-mvp-s3](#t-mvp-s3)

**Acceptance:**

- Reserve eligibility and prevent new references, recheck latest/diverged state, active configs, actionable plans and holds; delete exact eligible version.
- Inject crash between delete and ack; direct origin verification and durable settlement required. Missing readback or hold prevents settlement.

**Requirements:** R6, R7, O6, O7, C2, C6 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion; P13 retention operator; P13 retention operator. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md)

**Before:** Inventory exact object versions, references, holds and origin before reservation.

**During:** Block new references, recheck holds and delete only reserved eligible version.

**After:** Verify direct-origin absence and durable settlement; track backups and holds.

**Resource custody:** staged objects, orphan seals, retained state. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-retention).

<a id="t-effect"></a>
## T-effect — Separate disposable provider effect rehearsal

**Role/stage:** S5 / mvp · **Disposition:** conditional · **Owner:** rehearsal owner

**Depends on:** [G-mvp](#g-mvp)

**Acceptance:**

- Only after explicit isolated account/operation approval and plan/isolation gates, record fresh claim, intent, permit and provider grant; execute exact approved synthetic plan in disposable scope.
- Kill before/during/after effect, independently fence/revoke or demonstrate expiry, settle in-flight calls, inspect provider inventory and engine state, protect sealed state and record C3 receipt or quarantine. This is not core MVP exit.
- Unknown effect quarantines the same workspace and denies new work, issuance and publication until independent reconciliation; plan-only may continue only in separately qualified clean workspaces.
- Before provider effect verify C3 binding to approved engine, lineage, head, generation and exact protected seal, and current rights/source/lease. Race guarded transaction against stale writer: one winner, loser leaves head/history/phase/receipt/outbox unchanged. Commit-before-lost-reply returns original receipt by operation ID and digest without reissuing effect.
- Before effect qualification, force the losing C3 predicate to execute as zero rows inside the actual D1 authority transaction using an authorized isolated controlled interleaving or qualified store-level fixture. Independently compare head, history, phase, receipt and outbox with pre-attempt state and prove no loser write. Early API rejection does not count; alternative sole authority needs equivalent transactional evidence.

**Requirements:** R3, R5, R6, O3, O5, O6, C1, C2, C3, C4 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P8 disposable provider issuer; P12 independent recovery operator; P8 disposable provider issuer; P12 independent recovery operator; P4 independent scoped evidence reader: read authoritative fixture head, history, phase, receipt and outbox without writer, runner or provider mutation privilege. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [flows.md](../workers/flows.md) · [index.md](../stages/index.md)

**Issue references (status not inferred):** [#143](https://github.com/aRustyDev/terrapod/issues/143) · [#157](https://github.com/aRustyDev/terrapod/issues/157) · [#159](https://github.com/aRustyDev/terrapod/issues/159) · [#160](https://github.com/aRustyDev/terrapod/issues/160)

**Before:** Inventory job identity, image, workspace, volumes, egress, grants and independent fence.

**During:** Stop dispatch to failed pool, fence launcher and quarantine unknown workspace; settle in-flight calls.

**After:** Verify old launcher denial, termination and next-job residual-data denial; retain held artifacts.

**Resource custody:** disposable provider resources, effect evidence. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-effect).

<a id="t-live"></a>
## T-live — Per-workspace live activation

**Role/stage:** S2 / production · **Disposition:** conditional · **Owner:** independent recovery owner

**Depends on:** [G-production](#g-production), [T-effect](#t-effect), [T-retention](#t-retention)

**Conditional dependencies:** pre-existing native-owned workspace: [T-handoff](#t-handoff) required

**Acceptance:**

- Independent security/recovery owners approve current workspace/provider/account scope and reconcile authority, grant, effect and startup evidence; record explicit live activation.
- Each run rechecks current rights, source/head and human approval of exact plan, durable intent and permit before issuance. Lost reply queries receipt by operation ID and original digest, never repeats effect. Unknown effect remains quarantined.
- For a pre-existing native-owned workspace, T-handoff must pass before activation. Never claim native workspace from the plan gate alone.
- For C1/C3 bind approval to engine, lineage, head, generation and exact seal, recheck current rights, source and lease at admission and claim. Verify commit-before-lost-reply by original ID/digest without provider replay.

**Requirements:** R1, R2, R3, R4, R5, R6, O1, O2, O3, O4, O5, O6, C1, C2, C3, C4, C8 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P11 approver; P12 independent recovery operator; P11 approver; P12 independent recovery operator. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md) · [control.md](../workers/control.md)

**Issue references (status not inferred):** [#157](https://github.com/aRustyDev/terrapod/issues/157) · [#159](https://github.com/aRustyDev/terrapod/issues/159) · [#160](https://github.com/aRustyDev/terrapod/issues/160)

**Before:** Inventory authority, epoch, claims, grants, provider inventory, protected bytes and independent fence.

**During:** Freeze admissions and issuance, fence old writer outside authority and reconcile effects.

**After:** Verify sole owner and old writer/issuer denial; retain unresolved evidence and reverse-handoff record.

<a id="t-handoff"></a>
## T-handoff — Optional fenced authority migration

**Role/stage:** S2 / production · **Disposition:** conditional · **Owner:** migration owner

**Depends on:** [G-production](#g-production)

**Acceptance:**

- Freeze old admissions/issuance outside moving authority, settle claims/grants/effects, prove old writer and issuer denied, compare lineage, bytes, receipts, approvals, outbox and provider inventory.
- Mint fresh epoch and explicitly enable one owner; reversal after accepting work is a separate fenced handoff.

**Requirements:** R2, R5, R6, O2, O5, O6, C1, C3 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P12 independent recovery operator; P12 independent recovery operator. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../stages/index.md)

**Before:** Inventory authority, epoch, claims, grants, provider inventory, protected bytes and independent fence.

**During:** Freeze admissions and issuance, fence old writer outside authority and reconcile effects.

**After:** Verify sole owner and old writer/issuer denial; retain unresolved evidence and reverse-handoff record.

**Resource custody:** old writer, old routes, old grants. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-handoff).

<a id="t-vcs"></a>
## T-vcs — Conditional VCS and configure qualification

**Role/stage:** S1 / production · **Disposition:** conditional · **Owner:** VCS owner

**Depends on:** [G-production](#g-production)

**Acceptance:**

- Test signature, replay, source freshness and native no-op configure, sibling-plan merge, module-impact exclusion, latest-at-head and capability-derived claims before enabling.
- Retain manual pinned config if any case is unqualified.

**Requirements:** R8, O8, C7 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action; P14 signed VCS ingress; P14 signed VCS ingress. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [revised-seams.md](../revised-seams.md) · [sources.md](../sources.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** VCS ingress fixture, webhook credential. Replacement: Retain until VCS qualification owner and T-vcs acceptance accepts scoped redacted evidence or owner records abandonment; quarantine and holds override retirement. [Retirement](#ret-t-vcs).

<a id="t-delivery"></a>
## T-delivery — Conditional event delivery activation

**Role/stage:** S6 / production · **Disposition:** conditional · **Owner:** delivery owner

**Depends on:** [G-production](#g-production)

**Acceptance:**

- Qualify consent, scoped destination, event-ID duplicate/lost ack, bounded retries, redaction, DLQ and drain; S2 polling remains independently usable.

**Requirements:** R8, O9, C5 · **Decision:** D1

**Permissions:** P10 delivery scoped event/sink; P10 delivery sink; P10 delivery sink. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [delivery.md](../workers/delivery.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** optional sink, queue and DLQ. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-delivery).

<a id="t-runtime"></a>
## T-runtime — Conditional runtime optimization

**Role/stage:** S5 / production · **Disposition:** conditional · **Owner:** runtime owner

**Depends on:** [G-production](#g-production)

**Acceptance:**

- Follow paired correctness/security-first benchmark with pinned toolchains and predeclared thresholds; all Wasm is Rust.
- No kernel may own authority or receive secrets; no language change qualifies arbitrary provider binaries in Workers.

**Requirements:** R3, O3 · **Decision:** D1

**Permissions:** P9 isolated job workload identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [index.md](../runtime/index.md) · [measurement.md](../runtime/measurement.md)

**Before:** Inventory job identity, image, workspace, volumes, egress, grants and independent fence.

**During:** Stop dispatch to failed pool, fence launcher and quarantine unknown workspace; settle in-flight calls.

**After:** Verify old launcher denial, termination and next-job residual-data denial; retain held artifacts.

<a id="t-pc1"></a>
## T-pc1 — Conditional portfolio contract: vault

**Role/stage:** S4 / production · **Disposition:** conditional · **Owner:** vault integration owner

**Depends on:** [G-production](#g-production)

**Acceptance:**

- Both functional owners approve versioned scope, identities, freshness, denial, failure, fallback and retirement checks under PC1.
- No contract is a prerequisite for standalone synthetic plan; failed or stale dependency blocks only affected integrated operation.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [portfolio.md](../stages/portfolio.md)

**Before:** Inventory issuer, key versions, grant scopes and held sessions; establish independent revocation and synthetic-only scope.

**During:** Stop issuance on stale claim or unknown session; independently revoke or demonstrate expiry and settle in-flight calls.

**After:** Verify prior issuer and grant denial; preserve authorized historical decrypt capability and record holds.

**Resource custody:** vault connector and grants. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-pc1).

<a id="t-pc2"></a>
## T-pc2 — Conditional portfolio contract: policy

**Role/stage:** S2 / production · **Disposition:** conditional · **Owner:** policy integration owner

**Depends on:** [G-production](#g-production)

**Acceptance:**

- Both functional owners approve versioned scope, identities, freshness, denial, failure, fallback and retirement checks under PC2.
- No contract is a prerequisite for standalone synthetic plan; failed or stale dependency blocks only affected integrated operation.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [portfolio.md](../stages/portfolio.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** policy connector and grants. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-pc2).

<a id="t-pc3"></a>
## T-pc3 — Conditional portfolio contract: compute

**Role/stage:** S5 / production · **Disposition:** conditional · **Owner:** compute integration owner

**Depends on:** [G-production](#g-production)

**Acceptance:**

- Both functional owners approve versioned scope, identities, freshness, denial, failure, fallback and retirement checks under PC3.
- No contract is a prerequisite for standalone synthetic plan; failed or stale dependency blocks only affected integrated operation.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P9 isolated job workload identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [portfolio.md](../stages/portfolio.md)

**Before:** Inventory job identity, image, workspace, volumes, egress, grants and independent fence.

**During:** Stop dispatch to failed pool, fence launcher and quarantine unknown workspace; settle in-flight calls.

**After:** Verify old launcher denial, termination and next-job residual-data denial; retain held artifacts.

**Resource custody:** compute connector and grants. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-pc3).

<a id="t-pc4"></a>
## T-pc4 — Conditional portfolio contract: artifact

**Role/stage:** S3 / production · **Disposition:** conditional · **Owner:** artifact integration owner

**Depends on:** [G-production](#g-production)

**Acceptance:**

- Both functional owners approve versioned scope, identities, freshness, denial, failure, fallback and retirement checks under PC4.
- No contract is a prerequisite for standalone synthetic plan; failed or stale dependency blocks only affected integrated operation.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [portfolio.md](../stages/portfolio.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** artifact connector and grants. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-pc4).

<a id="t-pc5"></a>
## T-pc5 — Conditional portfolio contract: catalog

**Role/stage:** S6 / production · **Disposition:** conditional · **Owner:** catalog integration owner

**Depends on:** [G-production](#g-production)

**Acceptance:**

- Both functional owners approve versioned scope, identities, freshness, denial, failure, fallback and retirement checks under PC5.
- No contract is a prerequisite for standalone synthetic plan; failed or stale dependency blocks only affected integrated operation.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P10 delivery scoped event/sink. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [portfolio.md](../stages/portfolio.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

**Resource custody:** catalog connector and grants. Replacement: Independent successor qualification and owner acceptance; unresolved evidence remains held. [Retirement](#ret-t-pc5).

<a id="t-retire"></a>
## T-retire — Cross-stage custody checklist (no retirement authority)

**Role/stage:** S2 / production · **Disposition:** reference checklist · **Owner:** custody owner

**Depends on:** [G-poc](#g-poc)

**Acceptance:**

- Maintain cross-stage custody checklist and hold register only. Each RET task governs its own producer and stage, replacement condition, readback and closure; this checklist cannot retire resources or defer earlier-stage credentials.

**Requirements:** R5, R6, R7, R8, O5, O6, O7, O9, C3, C4, C5, C6 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P15 fixture teardown identity; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="ret-t00"></a>
## RET-T00 — Retire or hold resources from T00

**Role/stage:** S2 / poc · **Disposition:** conditional retirement · **Owner:** fixture operator

**Depends on:** [T00](#t00)

**Acceptance:**

- Inventory local fixture state, synthetic identities by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T00, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, R2, O1, O2 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-poc-s1"></a>
## RET-T-poc-s1 — Retire or hold resources from T-poc-s1

**Role/stage:** S1 / poc · **Disposition:** conditional retirement · **Owner:** gateway owner

**Depends on:** [T-poc-s1](#t-poc-s1)

**Acceptance:**

- Inventory poc gateway fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-poc-s1, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, O1, C1, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-poc-s2"></a>
## RET-T-poc-s2 — Retire or hold resources from T-poc-s2

**Role/stage:** S2 / poc · **Disposition:** conditional retirement · **Owner:** control owner

**Depends on:** [T-poc-s2](#t-poc-s2)

**Acceptance:**

- Inventory poc control fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-poc-s2, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R2, R4, R5, R6, O2, O4, O5, O6, C1, C3, C8 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-poc-s3"></a>
## RET-T-poc-s3 — Retire or hold resources from T-poc-s3

**Role/stage:** S3 / poc · **Disposition:** conditional retirement · **Owner:** transfer owner

**Depends on:** [T-poc-s3](#t-poc-s3)

**Acceptance:**

- Inventory poc transfer fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-poc-s3, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R6, O6, C2, C8 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-poc-s4"></a>
## RET-T-poc-s4 — Retire or hold resources from T-poc-s4

**Role/stage:** S4 / poc · **Disposition:** conditional retirement · **Owner:** broker owner

**Depends on:** [T-poc-s4](#t-poc-s4)

**Acceptance:**

- Inventory poc broker fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-poc-s4, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, R5, O3, O5, C4 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-poc-s5"></a>
## RET-T-poc-s5 — Retire or hold resources from T-poc-s5

**Role/stage:** S5 / poc · **Disposition:** conditional retirement · **Owner:** runner owner

**Depends on:** [T-poc-s5](#t-poc-s5)

**Acceptance:**

- Inventory poc runner fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-poc-s5, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-prototype-s1"></a>
## RET-T-prototype-s1 — Retire or hold resources from T-prototype-s1

**Role/stage:** S1 / prototype · **Disposition:** conditional retirement · **Owner:** gateway owner

**Depends on:** [T-prototype-s1](#t-prototype-s1)

**Acceptance:**

- Inventory prototype gateway fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-prototype-s1, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, O1, C1, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-prototype-s2"></a>
## RET-T-prototype-s2 — Retire or hold resources from T-prototype-s2

**Role/stage:** S2 / prototype · **Disposition:** conditional retirement · **Owner:** control owner

**Depends on:** [T-prototype-s2](#t-prototype-s2)

**Acceptance:**

- Inventory prototype control fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-prototype-s2, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R2, R4, R5, R6, O2, O4, O5, O6, C1, C3, C8 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-prototype-s3"></a>
## RET-T-prototype-s3 — Retire or hold resources from T-prototype-s3

**Role/stage:** S3 / prototype · **Disposition:** conditional retirement · **Owner:** transfer owner

**Depends on:** [T-prototype-s3](#t-prototype-s3)

**Acceptance:**

- Inventory prototype transfer fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-prototype-s3, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R6, O6, C2, C8 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-prototype-s4"></a>
## RET-T-prototype-s4 — Retire or hold resources from T-prototype-s4

**Role/stage:** S4 / prototype · **Disposition:** conditional retirement · **Owner:** broker owner

**Depends on:** [T-prototype-s4](#t-prototype-s4)

**Acceptance:**

- Inventory prototype broker fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-prototype-s4, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, R5, O3, O5, C4 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-prototype-s5"></a>
## RET-T-prototype-s5 — Retire or hold resources from T-prototype-s5

**Role/stage:** S5 / prototype · **Disposition:** conditional retirement · **Owner:** runner owner

**Depends on:** [T-prototype-s5](#t-prototype-s5)

**Acceptance:**

- Inventory prototype runner fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-prototype-s5, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-mvp-s1"></a>
## RET-T-mvp-s1 — Retire or hold resources from T-mvp-s1

**Role/stage:** S1 / mvp · **Disposition:** conditional retirement · **Owner:** gateway owner

**Depends on:** [T-mvp-s1](#t-mvp-s1)

**Acceptance:**

- Inventory mvp gateway fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-mvp-s1, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, O1, C1, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-mvp-s2"></a>
## RET-T-mvp-s2 — Retire or hold resources from T-mvp-s2

**Role/stage:** S2 / mvp · **Disposition:** conditional retirement · **Owner:** control owner

**Depends on:** [T-mvp-s2](#t-mvp-s2)

**Acceptance:**

- Inventory mvp control fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-mvp-s2, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R2, R4, R5, R6, O2, O4, O5, O6, C1, C3, C8 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-mvp-s3"></a>
## RET-T-mvp-s3 — Retire or hold resources from T-mvp-s3

**Role/stage:** S3 / mvp · **Disposition:** conditional retirement · **Owner:** transfer owner

**Depends on:** [T-mvp-s3](#t-mvp-s3)

**Acceptance:**

- Inventory mvp transfer fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-mvp-s3, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R6, O6, C2, C8 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-mvp-s4"></a>
## RET-T-mvp-s4 — Retire or hold resources from T-mvp-s4

**Role/stage:** S4 / mvp · **Disposition:** conditional retirement · **Owner:** broker owner

**Depends on:** [T-mvp-s4](#t-mvp-s4)

**Acceptance:**

- Inventory mvp broker fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-mvp-s4, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, R5, O3, O5, C4 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-mvp-s5"></a>
## RET-T-mvp-s5 — Retire or hold resources from T-mvp-s5

**Role/stage:** S5 / mvp · **Disposition:** conditional retirement · **Owner:** runner owner

**Depends on:** [T-mvp-s5](#t-mvp-s5)

**Acceptance:**

- Inventory mvp runner fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-mvp-s5, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-production-s1"></a>
## RET-T-production-s1 — Retire or hold resources from T-production-s1

**Role/stage:** S1 / production · **Disposition:** conditional retirement · **Owner:** gateway owner

**Depends on:** [T-production-s1](#t-production-s1)

**Acceptance:**

- Inventory production gateway fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-production-s1, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, O1, C1, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-production-s2"></a>
## RET-T-production-s2 — Retire or hold resources from T-production-s2

**Role/stage:** S2 / production · **Disposition:** conditional retirement · **Owner:** control owner

**Depends on:** [T-production-s2](#t-production-s2)

**Acceptance:**

- Inventory production control fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-production-s2, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R2, R4, R5, R6, O2, O4, O5, O6, C1, C3, C8 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-production-s3"></a>
## RET-T-production-s3 — Retire or hold resources from T-production-s3

**Role/stage:** S3 / production · **Disposition:** conditional retirement · **Owner:** transfer owner

**Depends on:** [T-production-s3](#t-production-s3)

**Acceptance:**

- Inventory production transfer fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-production-s3, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R6, O6, C2, C8 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-production-s4"></a>
## RET-T-production-s4 — Retire or hold resources from T-production-s4

**Role/stage:** S4 / production · **Disposition:** conditional retirement · **Owner:** broker owner

**Depends on:** [T-production-s4](#t-production-s4)

**Acceptance:**

- Inventory production broker fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-production-s4, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, R5, O3, O5, C4 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-production-s5"></a>
## RET-T-production-s5 — Retire or hold resources from T-production-s5

**Role/stage:** S5 / production · **Disposition:** conditional retirement · **Owner:** runner owner

**Depends on:** [T-production-s5](#t-production-s5)

**Acceptance:**

- Inventory production runner fixture or deployment by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-production-s5, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-hosted-preflight"></a>
## RET-T-hosted-preflight — Retire or hold resources from T-hosted-preflight

**Role/stage:** S2 / mvp · **Disposition:** conditional retirement · **Owner:** infrastructure owner

**Depends on:** [T-hosted-preflight](#t-hosted-preflight)

**Acceptance:**

- Inventory hosted fixture account resources, isolated pool, IaC state by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-hosted-preflight, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, R2, R3, O1, O2, O3, C1, C2, C4 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-retention"></a>
## RET-T-retention — Retire or hold resources from T-retention

**Role/stage:** S3 / mvp · **Disposition:** conditional retirement · **Owner:** retention owner

**Depends on:** [T-retention](#t-retention)

**Acceptance:**

- Inventory staged objects, orphan seals, retained state by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-retention, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R6, R7, O6, O7, C2, C6 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-effect"></a>
## RET-T-effect — Retire or hold resources from T-effect

**Role/stage:** S5 / mvp · **Disposition:** conditional retirement · **Owner:** rehearsal owner

**Depends on:** [T-effect](#t-effect)

**Acceptance:**

- Inventory disposable provider resources, effect evidence by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Retire disposable rehearsal promptly after independent settlement and evidence custody; never wait for live activation. If unsettled, retain named quarantine and evidence.
- Record producer T-effect, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.
- Disposable test-provider effects and staged/held artifacts may retire immediately after independent settlement and scoped evidence custody; no Production activation dependency.

**Requirements:** R3, R5, R6, O3, O5, O6, C1, C2, C3, C4 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-handoff"></a>
## RET-T-handoff — Retire or hold resources from T-handoff

**Role/stage:** S2 / production · **Disposition:** conditional retirement · **Owner:** migration owner

**Depends on:** [T-handoff](#t-handoff)

**Acceptance:**

- Inventory old writer, old routes, old grants by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-handoff, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.
- Inventory and independently verify old routes, copies, grants and writer denial before retirement; held copies remain under named custody.

**Requirements:** R2, R5, R6, O2, O5, O6, C1, C3 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-delivery"></a>
## RET-T-delivery — Retire or hold resources from T-delivery

**Role/stage:** S6 / production · **Disposition:** conditional retirement · **Owner:** delivery owner

**Depends on:** [T-delivery](#t-delivery)

**Acceptance:**

- Inventory optional sink, queue and DLQ by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-delivery, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R8, O9, C5 · **Decision:** D1

**Permissions:** P10 delivery scoped event/sink; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-pc1"></a>
## RET-T-pc1 — Retire or hold resources from T-pc1

**Role/stage:** S4 / production · **Disposition:** conditional retirement · **Owner:** vault integration owner

**Depends on:** [T-pc1](#t-pc1)

**Acceptance:**

- Inventory vault connector and grants by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-pc1, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P8 issuer scoped phase grant; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-pc2"></a>
## RET-T-pc2 — Retire or hold resources from T-pc2

**Role/stage:** S2 / production · **Disposition:** conditional retirement · **Owner:** policy integration owner

**Depends on:** [T-pc2](#t-pc2)

**Acceptance:**

- Inventory policy connector and grants by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-pc2, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P6 sole control metadata writer; P11 application scoped actor/action; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-pc3"></a>
## RET-T-pc3 — Retire or hold resources from T-pc3

**Role/stage:** S5 / production · **Disposition:** conditional retirement · **Owner:** compute integration owner

**Depends on:** [T-pc3](#t-pc3)

**Acceptance:**

- Inventory compute connector and grants by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-pc3, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-pc4"></a>
## RET-T-pc4 — Retire or hold resources from T-pc4

**Role/stage:** S3 / production · **Disposition:** conditional retirement · **Owner:** artifact integration owner

**Depends on:** [T-pc4](#t-pc4)

**Acceptance:**

- Inventory artifact connector and grants by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-pc4, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P7 transfer stage/seal scoped bucket; P13 retention eligibility and object deletion; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-pc5"></a>
## RET-T-pc5 — Retire or hold resources from T-pc5

**Role/stage:** S6 / production · **Disposition:** conditional retirement · **Owner:** catalog integration owner

**Depends on:** [T-pc5](#t-pc5)

**Acceptance:**

- Inventory catalog connector and grants by producer, owner, scope, replacement and retention deadline.
- After producer is stopped and successor or owner-approved abandonment condition is satisfied, independently verify scoped origin/listing and principal or launcher denial. Preserve unresolved effects under named hold; abort custody never waits for a later stage.
- Record producer T-pc5, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R1, R3, R8, O1, O3, O8, O9 · **Decision:** D1

**Permissions:** P10 delivery scoped event/sink; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="w-poc"></a>
## W-poc — poc integrated plan witness

**Role/stage:** S1 / poc · **Disposition:** required integrated witness · **Owner:** independent test operator

**Depends on:** [T-poc-s1](#t-poc-s1), [T-poc-s2](#t-poc-s2), [T-poc-s3](#t-poc-s3), [T-poc-s4](#t-poc-s4), [T-poc-s5](#t-poc-s5)

**Acceptance:**

- Run actual assembled S1–S5 plan: concurrent C8 completions yield one deterministic legal winner and exact loser no-write readbacks of head, history, phase, receipt and outbox.
- Replay same operation ID and digest after lost reply returns original receipt; changed digest conflicts. Reassigned stale same-head claim publishes nothing.
- Interleave staging replacement and verify independent final protected byte attestation; deny runner seal delete/promote. Recheck current S2 authorization on read and compare exact sealed bytes.

**Requirements:** R1, R3, O1, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action; P1 fixture developer; P11 synthetic test actors; P4 independent scoped evidence reader: read authoritative fixture head, history, phase, receipt and outbox, with no mutation or runner grant; P11 scoped synthetic reviewer: current authorized plan read and exact-byte comparison, distinct from P9 runner and P6 writer. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [sources.md](../sources.md) · [index.md](../stages/index.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="w-prototype"></a>
## W-prototype — prototype integrated plan witness

**Role/stage:** S1 / prototype · **Disposition:** required integrated witness · **Owner:** independent test operator

**Depends on:** [T-prototype-s1](#t-prototype-s1), [T-prototype-s2](#t-prototype-s2), [T-prototype-s3](#t-prototype-s3), [T-prototype-s4](#t-prototype-s4), [T-prototype-s5](#t-prototype-s5)

**Acceptance:**

- Run actual assembled S1–S5 plan: concurrent C8 completions yield one deterministic legal winner and exact loser no-write readbacks of head, history, phase, receipt and outbox.
- Replay same operation ID and digest after lost reply returns original receipt; changed digest conflicts. Reassigned stale same-head claim publishes nothing.
- Interleave staging replacement and verify independent final protected byte attestation; deny runner seal delete/promote. Recheck current S2 authorization on read and compare exact sealed bytes.

**Requirements:** R1, R3, O1, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action; P1 fixture developer; P11 synthetic test actors; P4 independent scoped evidence reader: read authoritative fixture head, history, phase, receipt and outbox, with no mutation or runner grant; P11 scoped synthetic reviewer: current authorized plan read and exact-byte comparison, distinct from P9 runner and P6 writer. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [sources.md](../sources.md) · [index.md](../stages/index.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="w-mvp"></a>
## W-mvp — mvp integrated plan witness

**Role/stage:** S1 / mvp · **Disposition:** required integrated witness · **Owner:** independent test operator

**Depends on:** [T-mvp-s1](#t-mvp-s1), [T-mvp-s2](#t-mvp-s2), [T-mvp-s3](#t-mvp-s3), [T-mvp-s4](#t-mvp-s4), [T-mvp-s5](#t-mvp-s5)

**Acceptance:**

- Run actual assembled S1–S5 plan: concurrent C8 completions yield one deterministic legal winner and exact loser no-write readbacks of head, history, phase, receipt and outbox.
- Replay same operation ID and digest after lost reply returns original receipt; changed digest conflicts. Reassigned stale same-head claim publishes nothing.
- Interleave staging replacement and verify independent final protected byte attestation; deny runner seal delete/promote. Recheck current S2 authorization on read and compare exact sealed bytes.
- For D1 C8, use an authorized isolated fixture and controlled interleaving or qualified store-level fixture to observe the losing zero-row guard predicate inside the real authority transaction. Compare head, history, phase, receipt and outbox against pre-attempt authoritative state and prove no loser write. Front-door stale rejection or serialized pre-validation does not satisfy this witness. A selected alternative sole authority requires equivalent observed transactional guard-failure and no-write evidence.

**Requirements:** R1, R3, O1, O3, C1, C2, C8 · **Decision:** D1

**Permissions:** P5 gateway scoped service call; P11 application scoped actor/action; P1 fixture developer; P11 synthetic test actors; P4 independent scoped evidence reader: read authoritative fixture head, history, phase, receipt and outbox, with no mutation or runner grant; P11 scoped synthetic reviewer: current authorized plan read and exact-byte comparison, distinct from P9 runner and P6 writer. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [sources.md](../sources.md) · [index.md](../stages/index.md)

**Before:** Inventory scoped resources, owners, holds and inverse operation before starting.

**During:** Freeze claims and issuance on failure, preserve uncertain effects and evidence under a named hold.

**After:** Verify scoped readback and old principal denial, retain redacted receipt and record residual copies and deadlines.

<a id="ret-t-oracle"></a>
## RET-T-oracle — Retire or hold resources from T-oracle

**Role/stage:** S1 / prototype · **Disposition:** conditional retirement · **Owner:** conformance owner

**Depends on:** [T-oracle](#t-oracle)

**Acceptance:**

- Inventory local native oracle, scheduler shim with owner, scope, escrow location and hold deadline.
- Do not retire until T-measure hosted oracle replay has accepted evidence or owner records explicit abandonment; immediate abort freezes credentials and preserves evidence.
- Use independently scoped P15 teardown, verify sibling denial, exact origin/readback and teardown-grant revocation; retain unresolved holds.
- Record producer T-oracle, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, R5, R6, O3, O5, O6, C1, C2, C3, C4 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

<a id="ret-t-vcs"></a>
## RET-T-vcs — Retire or hold resources from T-vcs

**Role/stage:** S1 / production · **Disposition:** conditional retirement · **Owner:** VCS owner

**Depends on:** [T-vcs](#t-vcs)

**Acceptance:**

- Inventory VCS ingress fixture, webhook credential with owner, scope, escrow location and hold deadline.
- Do not retire until VCS qualification owner and T-vcs acceptance has accepted evidence or owner records explicit abandonment; immediate abort freezes credentials and preserves evidence.
- Use independently scoped P15 teardown, verify sibling denial, exact origin/readback and teardown-grant revocation; retain unresolved holds.
- Record producer T-vcs, named evidence consumer and escrow location/owner/hold deadline. Independent scoped P15 teardown verifies sibling denial and revokes teardown grant. Immediate abort custody preserves needed evidence; successful retirement waits for required consumer acceptance or explicit abandonment.

**Requirements:** R3, R5, R6, O3, O5, O6, C1, C2, C3, C4 · **Decision:** D1

**Permissions:** P9 isolated job workload identity; P15 fixture teardown identity. Only named stage environment, tenant/workspace and action; actual account, resource selectors and vendor enforcement unqualified. See ../data-permissions/permissions.md.

**Evidence:** [data.md](../data-permissions/data.md) · [index.md](../stages/index.md)

**Before:** Record resource IDs, copies, holds, owner, inverse actions and baseline.

**During:** Freeze work and issuance, fence old authority, settle effects and retain held evidence; abort only eligible transfers.

**After:** Record origin and owner readback, residual PITR, logs, exports, external copies and hold deadlines; 404 is not proof of physical erasure.

## Interpretation

Production plan-only does not depend on effect rehearsal or live activation. Unknown actual effect quarantines the same workspace and denies new work, issuance and publication until independently reconciled; separately qualified clean workspaces may retain plan-only service. No Support-dependent fallback is assumed.

<!-- OBS-v1 -->
## Worker observability acceptance

For each applicable task, add the matching role check after working behavior and before refinement. Include independent evidence of success, fault, recovery, signal safety and cleanup. A failed observation holds the affected path. See [Civ n OBS-v1](../observability.md#task-observe).
