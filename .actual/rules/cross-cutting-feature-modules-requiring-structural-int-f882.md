---
version: 2
name: cross-cutting-feature-modules-requiring-structural-int-f882
description: "Internal ./types Module Adoption for Feature Contract Isolation: Feature Modules Requiring Structural Interfaces Payload"
metadata:
  actual:
    adr_id: f88256cf-6197-426f-9724-a1a91c6fb97b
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

# Internal ./types Module Adoption for Feature Contract Isolation: Feature Modules Requiring Structural Interfaces Payload

Scope: applies to `ee/features/**`, `lib/integrations/slack/**`, `lib/webhook/**`.

These rules are ALWAYS ACTIVE for:
- Domain modules, workflow execution handlers, external integration clients, and background task processors that declare or consume structured contracts.
- Feature directories containing multiple implementation files that share local contract representations.

### Rules

- **R-F88256CF-001** MUST: Feature modules requiring structural interfaces, payload definitions, or configuration models MUST encapsulate those contracts within an internal co-located ./types module rather than defining them inline within execution files.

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
