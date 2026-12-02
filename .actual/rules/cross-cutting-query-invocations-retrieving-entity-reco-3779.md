---
version: 2
name: cross-cutting-query-invocations-retrieving-entity-reco-3779
description: "Prisma Client ORM for Relational Data Access: Query Invocations Retrieving Entity Records Specify"
metadata:
  actual:
    adr_id: 3779b574-c757-4182-8934-e42fe0f8e2af
    status: accepted
    candidate_group_id: 5b9006dc-6df9-450d-8f07-d0b200746e5e
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/**
      - ee/limits/**
      - lib/api/**
      - lib/dataroom/**
      - lib/documents/**
      - lib/emails/**
      - lib/integrations/**
      - lib/notifications/**
      - lib/signing/**
---

# Prisma Client ORM for Relational Data Access: Query Invocations Retrieving Entity Records Specify

Scope: applies to `app/**`, `ee/features/**`, `ee/limits/**`, `lib/api/**`, `lib/dataroom/**`, `lib/documents/**`, `lib/emails/**`, `lib/integrations/**`, `lib/notifications/**`, `lib/signing/**`.

These rules are ALWAYS ACTIVE for:
- All backend route handlers, server functions, background cron jobs, and domain service utilities interacting with relational database persistence.

### Rules

- **R-3779B574-001** MUST: Query invocations retrieving entity records MUST specify explicit selection clauses to restrict returned properties to the fields required by the caller.

### Verify

- Discover the build and typecheck scripts from the repository dependency manifest and execute them to verify Prisma Client query typings.
- Discover and run the project test runner to execute persistence test suites against database models.
- Inspect dependency manifests and resolution artifacts to confirm that the installed Prisma dependencies match the authoritative lock definitions.

**Accept when:**

- The project build and static typechecker pass without errors on all data access call sites.
- All test suites verifying persistence layer operations and queries execute cleanly.
- All database access code consumes the shared client instance with explicit property selections.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated build and static type checking pipelines.
- Verified by: Architecture lint rules verifying import paths for database clients.
- Verified by: Peer code review during pull request evaluation.
- Violation handling: Block pull requests containing direct client instantiations or unapproved database drivers.
- Violation handling: Refactor non-compliant call sites to utilize the centralized client instance.
- Exception process: Submit an architectural exception request detailing why the shared client is insufficient.
- Exception process: Require written sign-off from data architecture leads prior to introducing alternative database drivers.
</enforcement>
