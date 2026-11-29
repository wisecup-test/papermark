---
version: 2
name: cross-cutting-invocations-cookie-parsing-function-prov-11ae
description: "Adoption of cookie Library for HTTP Request Cookie Parsing: Invocations Cookie Parsing Function Provide Defensive"
metadata:
  actual:
    adr_id: 11ae1ae4-5bc1-43f7-8c7c-7c04d6e9060f
    status: accepted
    candidate_group_id: c38420aa-0351-494a-9e30-85e1725a08c3
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/auth/**
      - pages/api/**
---

# Adoption of cookie Library for HTTP Request Cookie Parsing: Invocations Cookie Parsing Function Provide Defensive

Scope: applies to `lib/auth/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Server-side HTTP request handlers and API routes receiving client cookie headers
- Internal authentication, session verification, and authorization helper modules

### Rules

- **R-11AE1AE4-001** MUST: Invocations of the cookie parsing function MUST provide a defensive default empty string fallback when the request cookie header is undefined or null.

### Verify

- Discover the project verification script from the repository manifest and execute the test suite to validate cookie parsing and session authentication handlers.
- Discover and run the repository linter and type checker to confirm that all cookie parsing invocations adhere to approved function signatures and null-handling constraints.

**Accept when:**

- All endpoint test suites covering authenticated routes and session verification pass without unhandled cookie parsing errors.
- Static analysis and type checking pass with zero errors across all modules importing the cookie parsing utility.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executing across pull requests to verify request header handling.
- Verified by: Static analysis rules and peer code reviews ensuring standardized cookie parsing adoption.
- Violation handling: Pull requests containing manual cookie string parsing or missing fallback handling are blocked from merging until corrected.
- Exception process: Exceptions must be submitted via the architectural review workflow and documented with technical justification.
</enforcement>
