---
version: 2
name: cross-cutting-middleware-route-handlers-use-next-f54e
description: "Adoption of next/server for Server Route Handlers and Middleware: Middleware Route Handlers Use Next Server"
metadata:
  actual:
    adr_id: f54e808a-a7ee-4c73-8fec-cfcddf140539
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

# Adoption of next/server for Server Route Handlers and Middleware: Middleware Route Handlers Use Next Server

Scope: applies to `app/**`, `lib/api/**`, `lib/auth/**`, `lib/middleware/**`.

These rules are ALWAYS ACTIVE for:
- All server-side API route handlers providing endpoint capabilities
- All edge and server middleware handlers processing incoming requests

### Rules

- **R-F54E808A-001** MUST: Middleware and route handlers MUST use next/server request abstractions for header extraction, URL parsing, and cookie management.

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
