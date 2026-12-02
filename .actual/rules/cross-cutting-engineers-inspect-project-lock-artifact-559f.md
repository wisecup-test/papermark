---
version: 2
name: cross-cutting-engineers-inspect-project-lock-artifact-559f
description: "Adoption of @vercel/functions for Serverless API Route Execution: Engineers Inspect Project Lock Artifact Resolve"
metadata:
  actual:
    adr_id: 559fc2bd-6fbb-4d1a-bb3f-9d492ab9a511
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

# Adoption of @vercel/functions for Serverless API Route Execution: Engineers Inspect Project Lock Artifact Resolve

Scope: applies to `app/**`, `ee/features/**`, `ee/stripe/webhooks/**`, `lib/api/**`, `lib/auth/**`, `lib/emails/**`, `lib/integrations/**`, `lib/signing/**`, `lib/tracking/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All HTTP API endpoints and route handlers executing in serverless environments.
- Enterprise and core feature endpoints managing asynchronous execution, streaming, or specialized runtime controls.

### Rules

- **R-559FC2BD-001** MUST: Engineers MUST inspect the project lock artifact to resolve the exact installed version of the serverless function library and verify supported API signatures prior to introducing new runtime bindings.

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
