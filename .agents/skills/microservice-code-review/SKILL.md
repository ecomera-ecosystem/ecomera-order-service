---
name: microservice-code-review
description: Review order-service changes for transaction and state consistency, Feign/Kafka contracts, security, compatibility, and regressions.
---

# Order service code review

Review the diff and report actionable findings by severity; do not rewrite code unless asked.

- Check layer boundaries, transaction scope, order state transitions, and data consistency.
- Check Cart/Product Feign contracts, error/timeout handling, and notification event schema/production semantics.
- Check API validation, authorization, response compatibility, and sensitive order/customer data handling.
- Check Liquibase constraints, migration ordering, and immutability of existing changesets.
- Check tests cover success, invalid transitions, dependency failures, and messaging outcomes; list unverified infrastructure.
