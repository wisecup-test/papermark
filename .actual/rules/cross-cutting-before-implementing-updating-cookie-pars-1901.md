---
version: 2
name: cross-cutting-before-implementing-updating-cookie-pars-1901
description: "Adoption of cookie Library for HTTP Request Cookie Parsing: Before Implementing Updating Cookie Parsing Routines"
metadata:
  actual:
    adr_id: 1901d04a-d118-4aed-b4f2-f27d29da72d4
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

# Adoption of cookie Library for HTTP Request Cookie Parsing: Before Implementing Updating Cookie Parsing Routines

Scope: applies to `lib/auth/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Server-side HTTP request handlers and API routes receiving client cookie headers
- Internal authentication, session verification, and authorization helper modules

### Rules

- **R-1901D04A-001** MUST: Before implementing or updating cookie parsing routines, engineers MUST inspect the repository lock artifact to determine the exact resolved version of the cookie library and verify supported parsing signatures.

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
