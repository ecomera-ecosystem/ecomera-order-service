---
name: integration-testing
description: Test order behavior involving Spring MVC, JPA/H2, Liquibase, Cart/Product Feign clients, or Kafka event production.
---

# Order integration testing

1. Follow existing JUnit 5/Spring Boot tests. Use Mockito for order rules and controlled Feign/Kafka collaborators for boundary behavior.
2. Test the order service's own persistence and HTTP wiring where needed. Do not require live Cart/Product/Kafka services for ordinary tests.
3. Cover checkout success and failure, invalid or repeated state transitions, downstream not-found/timeout/server errors, and the event payload/send result relevant to the change.
4. Verify PostgreSQL-specific migration behavior in a real PostgreSQL test environment when available; H2 does not prove PostgreSQL compatibility.
5. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); report unavailable infrastructure separately.
