---
version: 2
name: cross-cutting-engineers-inspect-repository-dependency-0a85
description: "Prisma Client Selective Field Projection Pattern: Engineers Inspect Repository Dependency Manifest Resolution"
metadata:
  actual:
    adr_id: 0a853653-880b-4a55-b691-f6647464e227
    status: accepted
    candidate_group_id: 2b672eee-5880-4ff3-b566-c36598f654f7
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - components/**
      - context/**
      - ee/features/**
      - ee/limits/**
      - ee/stripe/**
      - lib/**
---

# Prisma Client Selective Field Projection Pattern: Engineers Inspect Repository Dependency Manifest Resolution

Scope: applies to `app/**`, `components/**`, `context/**`, `ee/features/**`, `ee/limits/**`, `ee/stripe/**`, `lib/**`.

These rules are ALWAYS ACTIVE for:
- All server-side database read, mutation, and deletion operations executed through backend services, API route handlers, authentication guards, and background tasks.
- Data retrieval operations requiring tenant isolation, role verification, or selective payload consumption.

### Rules

- **R-0A853653-001** MUST: Engineers MUST inspect the repository dependency manifest and resolution artifact to verify the exact locked version of the data access client prior to implementing database operations.

### Verify

- Discover and execute the project static type checker to verify that all data access queries and their consumed response shapes adhere to projection contracts.
- Discover and execute the project automated test suite to validate that repository query filters, transactional operations, and access control boundaries pass functional assertions.
- Discover and run the project code linter and pattern analyzer to verify that data access operations do not bypass selective projection constraints.

**Accept when:**

- The static type checker completes with zero errors across all data access modules and consuming endpoints.
- Automated database integration and unit tests pass with all transactional and projection assertions satisfied.
- Code reviews confirm that all database read and mutation queries explicitly restrict returned fields and enforce authorization constraints.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis and type validation checks.
- Verified by: Automated unit and integration test suites covering data access paths.
- Verified by: Peer code review verification for all queries interacting with relational database entities.
- Violation handling: Pull requests containing unprojected entity reads or unconstrained queries are blocked at code review.
- Violation handling: Static analysis or type check failures in continuous integration halt the deployment pipeline.
- Exception process: Submit an architectural exception request documented with benchmark justification and security review to the backend engineering leads.
- Exception process: Record the approved exception with an assigned expiration review date in the project architectural documentation.
</enforcement>
