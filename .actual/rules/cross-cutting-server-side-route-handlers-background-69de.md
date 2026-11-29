---
version: 2
name: cross-cutting-server-side-route-handlers-background-69de
description: "Next.js Runtime Environment Variable Resolution via process.env: Server Side Route Handlers Background Jobs"
metadata:
  actual:
    adr_id: 69de3a0a-05a6-4b41-affc-c2793537c453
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

# Next.js Runtime Environment Variable Resolution via process.env: Server Side Route Handlers Background Jobs

Scope: applies to `app/**`, `components/**`, `ee/emails/**`, `ee/features/**`, `ee/stripe/**`, `lib/**`.

These rules are ALWAYS ACTIVE for:
- All client and server code modules requiring runtime configuration, environment tier detection, or service credentials.

### Rules

- **R-69DE3A0A-001** SHOULD: Server-side route handlers and background jobs SHOULD validate the presence and format of required process.env variables at application initialization or execution entry points.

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
