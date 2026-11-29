---
version: 2
name: cross-cutting-server-endpoints-requiring-team-role-3fca
description: "NextAuth Authentication Library Adoption: Server Endpoints Requiring Team Role Authorization"
metadata:
  actual:
    adr_id: 3fca8ab8-d7b3-40ae-b734-07d332c8501f
    status: accepted
    candidate_group_id: 2eca3c3f-01a2-46a4-945d-cf5db44365a7
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/**
      - ee/limits/**
      - lib/api/auth/**
---

# NextAuth Authentication Library Adoption: Server Endpoints Requiring Team Role Authorization

Scope: applies to `app/**`, `ee/features/**`, `ee/limits/**`, `lib/api/auth/**`.

These rules are ALWAYS ACTIVE for:
- All server-side route handlers and background execution triggers that access or mutate user-owned and team-scoped resources.
- Enterprise and core feature endpoints that require session validation and user identity resolution.

### Rules

- **R-3FCA8AB8-001** SHOULD: Server endpoints requiring team or role authorization SHOULD evaluate tenant and role memberships immediately after resolving the authenticated NextAuth user session.

### Verify

- Discover the repository build script from the dependency manifest and execute the compilation check.
- Discover and run the project test runner configured in the dependency manifest to validate authentication route tests.
- Execute the repository static analysis linter discovered from the project configuration to verify import boundaries.

**Accept when:**

- All server-side route handlers requiring user authentication resolve identity through the shared NextAuth configuration contract.
- Static type checking and automated tests pass with zero errors across all endpoint modules.
- Lock file inspection confirms that the installed authentication library matches repository specifications.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing repository test suites and build scripts.
- Verified by: Peer code review verifying adherence to centralized authentication imports and session guards.
- Verified by: Static analysis lint rules detecting unauthenticated database access patterns.
- Violation handling: Continuous integration pipeline failure on build or test errors.
- Violation handling: Code review rejection for pull requests bypassing the centralized authentication options module.
- Violation handling: Security advisory and immediate remediation required for any route handling unauthenticated privileged actions.
- Exception process: Submission of an architectural change request detailing the security justification for non-standard authentication.
- Exception process: Mandatory review and signed approval by lead security and architecture engineers.
- Exception process: Traceable documentation recorded in the repository documentation repository.
</enforcement>
