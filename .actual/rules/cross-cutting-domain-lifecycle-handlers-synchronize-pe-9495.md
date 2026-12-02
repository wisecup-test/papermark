---
version: 2
name: cross-cutting-domain-lifecycle-handlers-synchronize-pe-9495
description: "Adoption of the Internal Domain Redis Client Module for Domain State Caching and Routing: Domain Lifecycle Handlers Synchronize Persistent Storage"
metadata:
  actual:
    adr_id: 9495f486-5e53-49f7-bce4-8499f4f74288
    status: accepted
    candidate_group_id: b1390050-314e-4854-8784-f11a299c24bf
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/stripe/webhooks/**
      - lib/middleware/**
      - pages/api/teams/**
---

# Adoption of the Internal Domain Redis Client Module for Domain State Caching and Routing: Domain Lifecycle Handlers Synchronize Persistent Storage

Scope: applies to `ee/stripe/webhooks/**`, `lib/middleware/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- Incoming request routing middleware resolving custom domain hostnames.
- Domain lifecycle API endpoints handling domain creation, updating, and deletion.
- Billing and subscription webhook handlers managing team tier limits and domain quotas.

### Rules

- **R-9495F486-001** MUST: Domain lifecycle handlers MUST synchronize persistent storage modifications with the internal domain Redis client module by invoking corresponding cache update or invalidation routines upon domain creation, modification, or deletion.

### Verify

- Discover the project test execution script from the repository dependency manifest and execute the test suite covering domain caching and middleware routing.
- Discover and run the project static analysis and linting verification commands configured in the repository manifest to confirm import boundary conformance.
- Discover the project build verification command from the repository manifest and execute it to validate that type definitions and module bindings compile without errors.

**Accept when:**

- All automated test suites covering custom domain routing, cache invalidation, and subscription webhook updates pass with zero errors.
- Static analysis and architectural boundary checks confirm that edge routing middleware accesses domain records via the internal domain caching module rather than querying persistent database stores directly.
- Build validation succeeds with all module imports and cache integration types resolving cleanly against the locked repository dependencies.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline running integration tests covering domain cache operations and edge routing.
- Verified by: Static code analysis rules verifying that edge routing middleware does not import persistent database clients.
- Verified by: Mandatory architectural code reviews on all modifications affecting domain lifecycle endpoints, webhooks, or routing middleware.
- Violation handling: Pull requests introducing direct database queries within routing middleware or bypassing cache invalidation in domain handlers will be blocked by automated checks and rejected during code review.
- Violation handling: Production anomalies resulting from unsynchronized cache mutations trigger immediate incident review and remediation.
- Exception process: Exceptions require a formal architectural review submission documenting the operational necessity, compensating latency controls, and approval from the domain infrastructure lead.
</enforcement>
