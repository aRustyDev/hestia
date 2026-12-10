# S1 Gateway

**Scope and evidence.** Public protocol adapter authenticates users and maps explicitly supported requests to C1/C8; see [native and fork evidence](../sources.md) and [first-profile matrix](../revised-seams.md#first-profile-compatibility-matrix). It owns no authoritative metadata or artifact bytes. Native aliases, response shapes and token skew are not claimed compatible.

**Entrypoints and actors.** Logical admit, run status, plan review and plan download accept an authenticated user; S2 rechecks tenant, workspace and action. Reject anonymous, cross-tenant, wrong-audience and revoked identities. No runner credential or private binding alone authorizes a user action. Other routes are explicitly unsupported or native-only.

**Data and authority.** Send C1 operation ID, tenant, workspace, pinned source/config, intent, replay key and payload digest; C8 reads name a run and sealed result. Forward user identity and scoped claims over authenticated private transport; S2 must not trust unverified caller assertions. No database, private bucket or issuer-key binding. Read exact bytes only through authorized S2/S3 path.

**Errors and retries.** Apply common errors and receipt lookup in [role index](index.md#common-contract-and-operating-rules). Preserve documented candidate errors without claiming native status parity. A lost response triggers C1 receipt lookup, not new admission; never cache authorization-sensitive results as authority.

**Telemetry and readiness.** Record redacted request/operation IDs, route class, outcome and latency, without tokens, URLs containing secrets or payloads. Healthy means serving; Ready requires identity verification, compatible S2 contract and private transport. Fail closed if these are unavailable.

**Deploy and cleanup.** Version and co-release compatible S1/S2 contracts. Bootstrap a synthetic identity and private transport, test allowed and denied callers. Freeze and drain before rollback; verify old identity and routes are denied after retirement. Delete only fixture resources and verify removal. Capacity, timeout and rate-limit bounds remain decisions.
