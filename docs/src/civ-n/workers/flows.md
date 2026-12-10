# Components and operation diagrams

Proposed behavior; see [role specs](index.md) and [C1–C8](../revised-seams.md). Labels are logical operations, not claimed wire routes. Synthetic plan is the only initial lane. Mermaid source is intentionally included for accessible text review.

## Component and trust boundaries

```mermaid
flowchart LR
 U[Authorized operator] -->|C1 and C8| G[S1 Gateway]
 subgraph CF[Proposed private control environment]
 G -->|Authenticated command| C[S2 Control]
 C -->|Sole writer| DB[(Metadata and outbox)]
 C -->|C4 permits| B[S4 Broker]
 C -->|C5 event claim| D[S6 Delivery]
 T[S3 Transfer] -->|C2 attestation| C
 T --> ST[(Stage store)]
 T --> SE[(Protected seal store)]
 end
 subgraph Linux[Isolated Linux environment]
 R[S5 Runner]
 end
 C -->|C1 phase claim| R
 R -->|C2 staging| T
 B -->|Scoped synthetic grant| R
 D --> N[Synthetic destination]
```

## Synthetic plan: flow and sequence

```mermaid
flowchart TD
 A[Operator authenticates] --> B{S2 authorizes and admits C1}
 B -->|Denied| X[Return denial]
 B -->|Admitted or replay| C[Record intent and phase claim]
 C --> D[S5 executes bounded synthetic plan]
 D --> E[S3 verifies final protected seal C2]
 E --> F{S2 fences C8 result}
 F -->|Stale or mismatch| Q[Reject; preserve head and receipt]
 F -->|Valid| H[Atomically record outcome, receipt, outbox]
 H --> I[Authorized operator reads exact sealed plan]
 H --> J[S6 may deliver event C5]
```

```mermaid
sequenceDiagram
 actor User
 participant G as S1 Gateway
 participant C as S2 Control
 participant R as S5 Linux runner
 participant T as S3 Transfer
 participant D as S6 Delivery
 User->>G: Admit pinned configuration, replay key
 G->>C: C1 authenticated command
 C-->>G: Durable receipt or denial
 C->>R: Phase claim after intent
 R->>T: Stage plan and output
 T->>T: Verify final create-only sealed bytes
 T-->>R: Trusted seal attestation
 R->>C: C8 completion with claim and attestation
 C->>C: Fence and atomically record result, receipt, outbox
 Note over C: Plan-only leaves state head unchanged
 C-->>R: Receipt; retry identical input after loss
 User->>G: Review or download plan
 G->>C: Recheck current authorization
 C->>T: Authorized scoped read
 T-->>User: Exact protected result via authorized path
 D->>C: Claim and acknowledge event ID
```

## Guarded apply and uncertain effect

```mermaid
flowchart TD
 A[Reviewed plan and explicit approval] --> B{S2 validates rights, source, state, plan, phase and claim}
 B -->|Fail| X[Reject without effect]
 B -->|Pass| C[Durably record intent and acquire permits]
 C --> D[S4 issues scoped credential C4]
 D --> E[S5 executes exact approved plan]
 E -->|Known complete| F[S3 verifies state seal C2]
 F --> G{S2 fences epoch, phase, claim, approved plan and expected head C3}
 G -->|Pass| H[Commit state pointer and receipt]
 G -->|Fail| Q[Quarantine and reconcile]
 E -->|Timeout, crash or unknown effect| Q
 Q --> R[Stop grants and fence old activity]
 R --> S[Revoke or demonstrate expiry; settle in-flight calls]
 S --> T[Operator inspects actual provider objects and engine state]
 T -->|Evidence incomplete| Q
 T -->|Resolution recorded| U[Fresh authority and approval as required]
```

```mermaid
stateDiagram-v2
 [*] --> PlanReady
 PlanReady --> Approved: explicit bound approval
 Approved --> Claimed: current rights and fenced claim
 Claimed --> Effecting: durable intent, permit, scoped grant
 Effecting --> StateSealed: effect known and bytes sealed
 StateSealed --> Committed: C3 atomic guard succeeds
 Effecting --> Quarantined: uncertain effect
 StateSealed --> Quarantined: stale or failed commit
 Quarantined --> Quarantined: evidence incomplete
 Quarantined --> PlanReady: independent reconciliation and fresh authority
 Committed --> [*]
```

## Read and transfer

```mermaid
sequenceDiagram
 actor User
 participant G as S1 Gateway
 participant C as S2 Control
 participant T as S3 Transfer
 participant Store as Protected store
 User->>G: Request plan or state
 G->>C: Identity, tenant, workspace, action
 C->>C: Recheck current read permission and object binding
 alt authorized and available
 C->>T: Scoped read authorization and seal identity
 T->>Store: Read protected object
 Store-->>T: Sealed bytes
 T-->>G: Bound result
 G-->>User: Authorized response
 else denied or dependency unavailable
 C-->>G: Denial or retryable unavailable
 G-->>User: Safe error without sensitive data
 end
```

C2 uses immutable version-bound source copy or verifies the final sealed object digest; a stage replacement race, collision or missing final attestation prevents C8/C3 publication. An orphan is retained for guarded collection, not treated as committed.

## Credential issuance

```mermaid
sequenceDiagram
 participant C as S2 Control
 participant B as S4 Broker
 participant R as S5 Runner
 C->>C: Persist intent and acquire permit
 R->>B: Issue request with claim and audience
 B->>C: Verify phase, lease, rights and quarantine
 C-->>B: Scoped authorization or denial
 alt authorized
 B->>B: Persist non-secret issuance identity
 B-->>R: Scoped short-lived synthetic grant
 else denied or uncertain
 B-->>R: Denial or retryable unavailable
 end
```

## Event delivery

```mermaid
flowchart LR
 C[S2 atomic outcome and outbox] --> P[S6 claims event ID]
 P --> D{Destination result}
 D -->|Success| A[Acknowledge event ID]
 D -->|Failure or lost reply| R[Bounded retry or dead-letter]
 R --> P
```

Delivery may duplicate; consumers deduplicate when supported. S2 remains the source of truth and direct read remains available when S6 is paused.

## Recovery and restore

```mermaid
flowchart TD
 A[Freeze writes and new grants outside restored metadata] --> B[Fence prior epoch and active identities]
 B --> C[Restore isolated metadata copy]
 C --> D[Verify lineage, seals, decryption, receipts and outbox]
 D --> E[Independently inspect actual provider effects]
 E --> F{All evidence reconciled?}
 F -->|No| Q[Quarantine and preserve evidence]
 F -->|Yes| G[Mint fresh epoch and fresh approval if stale]
 G --> H[Verify old identities denied before enabling work]
```

## Gated VCS and configure

```mermaid
flowchart TD
 A[Provider event] --> B[Authenticate signature and source]
 B --> C[Deduplicate event and verify current binding]
 C --> D{Feature and compatibility gates passed?}
 D -->|No| X[Explicitly defer or keep native-only]
 D -->|Yes| E[Adapter calls same C1 admission]
 E --> F[Plan and review through C8]
 F --> G[Evaluate merge and configure with current native semantics]
```

Before enabling, qualify zero-change configure handoff and sibling-plan merge behavior, module-impact exclusion, latest-run-at-head scope, capabilities-derived claim sequence, source freshness and event replay. No provider event or configure operation is enabled by this design.
