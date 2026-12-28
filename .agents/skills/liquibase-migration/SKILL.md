---
name: liquibase-migration
description: Create or review a PostgreSQL schema change for orders and order items managed by this service's Liquibase changelogs.
---

# Order Liquibase workflow

1. Inspect the master changelog and adjacent order changesets for IDs, ordering, naming, constraints, and rollback style.
2. Add a new uniquely identified changeset; never modify or reuse an already-applied changeset.
3. Check order/order-item relationships, state representation, uniqueness, indexes, and existing data against repository queries and service invariants.
4. Include a safe rollback where practical and identify irreversible or data-destructive operations.
5. Update entity/repository tests as needed and verify migrations against PostgreSQL when available. Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`).
