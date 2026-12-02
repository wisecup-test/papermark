---
version: 2
name: cross-cutting-before-implementing-updating-configurati-9297
description: "Next.js Runtime Environment Variable Resolution via process.env: Before Implementing Updating Configuration Access Patterns"
metadata:
  actual:
    adr_id: 9297b298-2971-43d7-b108-27336308cdca
    status: accepted
    candidate_group_id: b9388e27-9a55-4a99-8ca6-0138b78c4fdc
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - components/**
      - ee/emails/**
      - ee/features/**
      - ee/stripe/**
      - lib/**
---

# Next.js Runtime Environment Variable Resolution via process.env: Before Implementing Updating Configuration Access Patterns

Scope: applies to `app/**`, `components/**`, `ee/emails/**`, `ee/features/**`, `ee/stripe/**`, `lib/**`.

These rules are ALWAYS ACTIVE for:
- All client and server code modules requiring runtime configuration, environment tier detection, or service credentials.

### Rules

- **R-9297B298-001** MUST: Before implementing or updating configuration access patterns, developers MUST discover the repository lock artifact and verify the exact resolved version of the framework.

### Verify

- Discover and run the project static analysis and linting scripts from the repository manifest to verify compliance with environment variable naming and access conventions.
- Discover and execute the type-checking and build verification scripts from the project manifest to ensure build-time environment variable substitution succeeds without errors.
- Discover and run the automated test suite scripts from the repository manifest to confirm that configuration resolution functions correctly across simulated environments.

**Accept when:**

- All environment variable accesses adhere to framework client and server visibility constraints without bundle leaks.
- Static analysis and build scripts execute without missing variable warnings or undeclared configuration access errors.
- Automated test suites pass across all targeted deployment environments.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis checks
- Verified by: Automated bundle inspection scripts
- Verified by: Peer code review
- Violation handling: Pull requests introducing unauthorized environment variable access or missing prefix compliance must be blocked until remediated.
- Exception process: Architectural review approval documented in an issue tracker exception ticket prior to merging.
</enforcement>
