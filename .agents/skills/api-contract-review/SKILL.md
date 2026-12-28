---
name: api-contract-review
description: Review order REST endpoints, Cart/Product Feign contracts, or notification event payload changes for compatibility and error behavior.
---

# Order contract review

1. Inspect the affected controller/DTOs and the corresponding Feign interface or event producer/consumer definition.
2. Verify paths, methods, field names/types, validation, authorization, status/error shape, and event topic/payload expectations.
3. Assess compatibility for clients and downstream services. Identify any breaking API or event change and consumers that need coordinated updates.
4. Keep persistence entities and internal payment/customer secrets out of public responses and logs. Add contract-focused tests for success and failure cases.
