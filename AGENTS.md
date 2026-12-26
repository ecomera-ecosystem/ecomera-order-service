# Ecomera Order Service

## Project context

This Java 17 / Spring Boot 3.5.11 MVC service owns order and checkout behavior. It uses Spring Data JPA/PostgreSQL and Liquibase, Redis/cache dependencies, OpenFeign clients for Cart and Product services, Spring Kafka for notification event production, Spring Cloud Config/Eureka/Vault integrations, Actuator, and Micrometer/Brave Zipkin tracing. Code is under `src/main/java/com/ecomera/order` with `order`, `client`, and `shared` packages. Runtime configuration and Liquibase changelogs are under `src/main/resources`; tests are under `src/test`.

These dependencies/configurations do not prove that databases, Kafka, downstream services, Redis, Config Server, Eureka, Vault, or Zipkin are running.

## Engineering conventions

- Keep HTTP, order use cases, Feign clients, Kafka event production, and persistence in their existing boundaries. Keep order state transitions and transaction rules in services.
- Treat Cart, Product, and Kafka as external boundaries. Preserve their existing API/event contracts and define safe failure behavior without assuming synchronous delivery.
- Keep API DTOs separate from JPA entities; preserve validation, security, HTTP status, and error conventions.
- Use Liquibase for schema changes with a new changeset; never edit an already-applied changeset. Review constraints and rollback implications.
- Do not log credentials, payment details, or unnecessary customer data. Avoid speculative dependencies and unrelated refactoring.

## Testing and workflow

- Tests use JUnit 5/Spring Boot support and H2. Test business logic with focused unit tests; test HTTP, persistence, and Feign/Kafka boundaries with controlled fakes or integration setup appropriate to the behavior.
- Cover order state transitions, checkout failures, unavailable dependencies, event payload behavior, and transaction/persistence edge cases as relevant.
- Inspect API, event, migration, and test conventions before editing. Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); report actual results.
- Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- Order behavior meets acceptance criteria and maintains compatible Cart/Product API and notification-event contracts.
- Relevant normal and failure paths are tested and verification results are reported.
- Schema changes use new Liquibase changesets and existing changesets remain untouched.
- The reviewed diff is focused, secure, and contains no secrets.
