---
version: 2
name: cross-cutting-before-introducing-modifying-code-depend-b937
description: "Adoption of next/server for Server Route Handlers and Middleware: Before Introducing Modifying Code Depending Next"
metadata:
  actual:
    adr_id: b9371a8d-b727-4b79-bd10-ea7426354f52
    status: accepted
    candidate_group_id: f06bd313-ed5e-4d65-a027-1c5a54f1834c
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - lib/api/**
      - lib/auth/**
      - lib/middleware/**
---

# Adoption of next/server for Server Route Handlers and Middleware: Before Introducing Modifying Code Depending Next

Scope: applies to `app/**`, `lib/api/**`, `lib/auth/**`, `lib/middleware/**`.

These rules are ALWAYS ACTIVE for:
- All server-side API route handlers providing endpoint capabilities
- All edge and server middleware handlers processing incoming requests

### Rules

- **R-B9371A8D-001** MUST: Before introducing or modifying code depending on next/server, engineers MUST discover the dependency manifest and inspect the authoritative lock artifact in the repository to determine and adhere to the exact resolved framework version.

### Verify

- Discover and run the project repository linting suite to ensure all route and middleware files correctly import next/server.
- Discover and execute the repository type-checking script to confirm next/server API usage aligns with the resolved dependency types.
- Discover and run the repository test suite to validate route handler and middleware response behaviors.

**Accept when:**

- All server route handlers and middleware modules import HTTP abstractions from next/server.
- The project repository type-checker and linting suites pass without errors related to server module interfaces.
- Automated integration tests verify successful response generation and header handling across all endpoints.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and type verification checks in continuous integration pipelines.
- Verified by: Peer code review for all modifications affecting route handlers and middleware dispatchers.
- Violation handling: Pull requests attempting to introduce custom or platform-native HTTP response constructors will be blocked in code review.
- Violation handling: Violations discovered during static analysis will fail continuous integration builds.
- Exception process: Submit an architectural review request outlining technical constraints that prevent next/server adoption for approval by lead backend architects.
</enforcement>
