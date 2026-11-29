---
version: 2
name: cross-cutting-route-handlers-combine-serverless-functi-7f94
description: "Adoption of @vercel/functions for Serverless API Route Execution: Route Handlers Combine Serverless Function Library"
metadata:
  actual:
    adr_id: 7f94e527-cbe6-4169-b542-4ec8ebd12f21
    status: accepted
    candidate_group_id: 0d3e6f99-0321-4df1-bb2f-ce1b709f86c2
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/**
      - ee/stripe/webhooks/**
      - lib/api/**
      - lib/auth/**
      - lib/emails/**
      - lib/integrations/**
      - lib/signing/**
      - lib/tracking/**
      - pages/api/**
---

# Adoption of @vercel/functions for Serverless API Route Execution: Route Handlers Combine Serverless Function Library

Scope: applies to `app/**`, `ee/features/**`, `ee/stripe/webhooks/**`, `lib/api/**`, `lib/auth/**`, `lib/emails/**`, `lib/integrations/**`, `lib/signing/**`, `lib/tracking/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All HTTP API endpoints and route handlers executing in serverless environments.
- Enterprise and core feature endpoints managing asynchronous execution, streaming, or specialized runtime controls.

### Rules

- **R-7F94E527-001** MAY: Route handlers MAY combine the serverless function library with standard schema validation and database client modules within handler entrypoints.

### Verify

- Discover and execute the repository dependency analysis script to verify that serverless route handlers reference the standard functions library.
- Discover and run the project type checking and test suite to confirm all route handlers compile against the resolved library interface without type mismatches.

**Accept when:**

- All serverless API route handlers import serverless primitives exclusively from the designated package interface.
- Project build validation and static type analysis complete without dependency or type errors across all route modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated dependency import checks and static code analysis during continuous integration.
- Verified by: Peer code review on all pull requests introducing or modifying API route handlers.
- Violation handling: Continuous integration pipeline failure on unauthorized or custom runtime wrapper imports.
- Violation handling: Blocking pull request review comments requiring migration to standard serverless primitives.
- Exception process: Submit an architecture exception request detailing the technical constraint preventing use of the standard serverless library.
- Exception process: Obtain documented sign-off from the technical leadership group before introducing alternative runtime helpers.
</enforcement>
