---
version: 2
name: cross-cutting-before-implementing-updating-any-integra-15a9
description: "next/headers Adoption for Server Request and Cookie State Management: Before Implementing Updating Any Integration Library"
metadata:
  actual:
    adr_id: 15a92dd0-23ff-49e2-bf04-8479b5687b7a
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

# next/headers Adoption for Server Request and Cookie State Management: Before Implementing Updating Any Integration Library

Scope: applies to `app/**`, `lib/auth/**`.

These rules are ALWAYS ACTIVE for:
- Server route handlers and API endpoints executing within the server runtime.
- Authentication and session management modules responsible for credential validation and cookie issuance.

### Rules

- **R-15A92DD0-001** MUST: Before implementing or updating any integration with the library, developers MUST inspect the repository dependency manifest and the authoritative repository lock artifact to verify the exact resolved version against public documentation.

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
