---
version: 2
name: cross-cutting-authentication-utilities-isolate-calls-c-82fa
description: "next/headers Adoption for Server Request and Cookie State Management: Authentication Utilities Isolate Calls Cookies Headers"
metadata:
  actual:
    adr_id: 82fad2de-c405-4831-b9a7-6c326a3f44d2
    status: accepted
    candidate_group_id: a60a0349-d6d5-4705-aae1-09cb2a5c8d42
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - lib/auth/**
---

# next/headers Adoption for Server Request and Cookie State Management: Authentication Utilities Isolate Calls Cookies Headers

Scope: applies to `app/**`, `lib/auth/**`.

These rules are ALWAYS ACTIVE for:
- Server route handlers and API endpoints executing within the server runtime.
- Authentication and session management modules responsible for credential validation and cookie issuance.

### Rules

- **R-82FAD2DE-001** SHOULD: Authentication utilities SHOULD isolate calls to the cookies API and headers API within designated session management boundaries rather than invoking them directly inside deeply nested domain logic.

### Verify

- Discover and execute the repository type-checking script to confirm valid usage of next/headers export signatures.
- Discover and execute the repository static analysis and linting script to ensure no forbidden cookie manipulation patterns exist.
- Discover and execute the automated test runner to validate cookie emission and header inspection behavior in server test suites.

**Accept when:**

- Type checking completes with zero errors across all server routes and session modules referencing next/headers.
- Static analysis validates that all cookie setter calls include required security flags without lint infractions.
- Automated test suites pass, verifying correct cookie lifecycle and header extraction under test scenarios.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline running static analysis and test validation suites.
- Verified by: Peer code review verifying adherence to cookie security standards and next/headers usage boundaries.
- Violation handling: Pull requests containing unapproved manual cookie mutations or missing security flags are blocked by continuous integration.
- Violation handling: Deviations identified during review must be refactored to use standard next/headers session helpers prior to merge.
- Exception process: Submit an architectural review request detailing the specific technical limitation requiring an alternative header or cookie approach.
- Exception process: Obtain explicit written approval from the engineering lead before merging any exception.
</enforcement>
