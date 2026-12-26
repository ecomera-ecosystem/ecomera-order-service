---
name: spring-boot-feature
description: Implement or extend order or checkout behavior, including Cart/Product Feign calls and notification event production.
---

# Order feature workflow

1. Trace the use case through `OrderController`, DTOs, `OrderService`, Feign clients, event producer, repositories, and tests.
2. Define HTTP and event contracts first. Preserve existing client-facing fields, error/status behavior, and event compatibility unless a change is explicitly required.
3. Keep state transitions and transaction boundaries in the service layer. Treat Cart/Product calls and Kafka publication as failure-prone external boundaries; do not claim an event is consumed just because it was published.
4. Add tests for valid checkout, state/validation errors, downstream failures, persistence behavior, and event payload/send behavior as relevant.
5. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report actual outcomes and environment limits.
