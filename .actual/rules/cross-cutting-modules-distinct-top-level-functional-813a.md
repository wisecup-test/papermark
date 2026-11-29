---
version: 2
name: cross-cutting-modules-distinct-top-level-functional-813a
description: "Internal ./types Module Adoption for Feature Contract Isolation: Modules Distinct Top Level Functional Domains"
metadata:
  actual:
    adr_id: 813a834c-5a4a-4050-9f66-e1339edf78b2
    status: accepted
    candidate_group_id: 07a707e9-535d-42ca-9c42-d8d955dc9b76
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/**
      - lib/integrations/slack/**
      - lib/webhook/**
---

# Internal ./types Module Adoption for Feature Contract Isolation: Modules Distinct Top Level Functional Domains

Scope: applies to `ee/features/**`, `lib/integrations/slack/**`, `lib/webhook/**`.

These rules are ALWAYS ACTIVE for:
- Domain modules, workflow execution handlers, external integration clients, and background task processors that declare or consume structured contracts.
- Feature directories containing multiple implementation files that share local contract representations.

### Rules

- **R-813A834C-001** MUST_NOT: Modules in distinct top-level functional domains MUST NOT establish deep relative cross-imports into the ./types module of another unrelated domain.

### Verify

- Discover and run the repository type-checking script from the project manifest to ensure all module contract references resolve without compilation errors.
- Discover and run the project static analysis boundary linting script to ensure no forbidden deep imports cross private domain boundaries.

**Accept when:**

- The project type-checking verification script completes with zero errors across all feature directories.
- Static analysis checks pass with zero boundary violations regarding local module imports.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing repository type verification and architectural boundary linting.
- Verified by: Peer code review verifying that new feature contracts reside in the designated local types module.
- Violation handling: Pull requests with circular imports or cross-boundary deep imports into private feature modules will be blocked from merging until corrected.
- Exception process: Submit an architectural review request with justification to the engineering team for cross-domain contract sharing exceptions.
</enforcement>
