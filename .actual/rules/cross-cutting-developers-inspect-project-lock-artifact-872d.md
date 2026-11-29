---
version: 2
name: cross-cutting-developers-inspect-project-lock-artifact-872d
description: "Adoption of @/ee/features/ai/lib/trigger Module for Asynchronous AI Indexing: Developers Inspect Project Lock Artifact Verify"
metadata:
  actual:
    adr_id: 872d9caa-f364-43f8-84e4-667ed42c393e
    status: accepted
    candidate_group_id: ed1f7bbf-f977-47f8-8ed2-44450f7d7677
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - pages/api/teams/**
---

# Adoption of @/ee/features/ai/lib/trigger Module for Asynchronous AI Indexing: Developers Inspect Project Lock Artifact Verify

Scope: applies to `app/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All HTTP route handlers and API controllers that perform document creation, document updating, or dataroom curation involving AI capabilities.
- All service layers provisioning or synchronizing team and dataroom vector stores.

### Rules

- **R-872D9CAA-001** MUST: Developers MUST inspect the project lock artifact to verify the exact resolved version of all underlying workflow execution and background dispatch dependencies before authoring or modifying trigger integrations.

### Verify

- # Discover the project test runner from the dependency manifest and run integration suites for API route triggers
- # Discover the project static analysis tool and verify type contracts and import boundaries for the trigger module

**Accept when:**

- All API route handlers triggering AI indexing import the centralized @/ee/features/ai/lib/trigger module without direct external SDK couplings.
- Static type verification and unit test suites pass without errors when validating trigger dispatch error-handling paths.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and linting rules restricting direct external background task imports in route handlers.
- Verified by: Pull request code reviews verifying defensive error handling around all trigger dispatch calls.
- Violation handling: Pull requests containing synchronous AI indexing or unhandled trigger dispatch calls will be rejected during automated checks and code reviews.
- Violation handling: Violations in production code will require an immediate corrective patch to restore asynchronous processing.
- Exception process: Exceptions require written approval from the platform engineering architecture lead documenting reasons why asynchronous processing is non-viable.
</enforcement>
