# S6 Delivery

**Scope.** Optional private outbox consumer for C5; S2 writes authoritative events in the same transaction as transitions. Delivery does not claim or change run state. Synthetic first lane can observe S2 directly if delivery is absent. Native notification behavior remains unqualified; see [sources](../sources.md).

**Entrypoints and permissions.** S2 offers scoped event claim/ack by event ID; delivery reads only minimum event metadata and calls configured authorized destinations. It has no metadata write, state, plan or credential-issuer binding. Deny wrong audience, unconfigured destination or expired claim. Define destination authentication, consent, ordering and schema before enabling.

**Retry and receipts.** Claim and acknowledge stable event IDs. Duplicate or lost acknowledgments may cause redelivery; consumer deduplicates where supported. Persist attempts and outcomes without secrets; bounded retry and dead-letter policy require a decision. Delivery failure never rolls back or proves a run transition. Queue is optional wakeup, not authority; poll outbox if unavailable. Native notification retry and response semantics require differential tests.

**Runtime and observation.** Healthy: poll loop progresses even if a destination is paused. Ready: event claims, destination configuration and required authentication pass. Expose backlog age, attempts and failures without sensitive payloads; define throughput, timeout, retention and alert thresholds before release. Restrict audit access and do not expose secrets or state in events.

**Deploy/cleanup.** Bootstrap synthetic destinations and induce duplicates, failure, restart and lost acknowledgments; verify durable outcomes and outbox remains authoritative. Pause delivery and preserve unacknowledged events on rollback. Retire destinations only after drain or explicit disposition; remove fixture credentials and verify deletion. Provider delivery guarantees remain qualified separately.
