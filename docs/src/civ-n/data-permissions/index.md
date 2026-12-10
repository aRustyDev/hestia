# Phase 5: data and permissions

Status: design inventory at accepted architecture revision `ba546b18338333e23d3c1f5681bd79254e704b93`, 2026-12-10. No account, real identity, resource, jurisdiction, retention policy or deletion has been inspected or qualified. [Data lineage and copies](data.md) · [Permission planes and lifecycle](permissions.md) · [Role specifications](../workers/index.md) · [Contracts C1–C8](../revised-seams.md) · [Source register](../sources.md).

The first lane is a bounded synthetic OpenTofu plan. Future apply, VCS automation, provider grants, retention and production deployment remain gated. S2 is the sole metadata authority; actual Linux provider effects are external and cannot be undone by rolling back metadata. All current access, locations and retention values are **unknown** until independently measured in an authorized fixture. Each required provider operation must be documented and self-service; if it requires Support, isolate, narrow or defer it. No Support activity is part of this design.

Stable IDs below identify future work and evidence; they are not completed tests. Every later task must assign an operator, environment and resource scope, capture timestamps and positive and negative readback, and link its evidence to the exact candidate revision. Redact credentials, state and sensitive plan data from receipts.
