---
version: 2
name: cross-cutting-feature-flag-modules-that-depend-9c7e
description: "Adoption of @/lib/featureFlags Internal Module: Feature Flag Modules That Depend Plan"
metadata:
  actual:
    adr_id: 9c7ef89a-f688-4f74-8f8e-63ca97cb8b04
    status: accepted
    candidate_group_id: a2df211e-f64c-4068-916b-2522e61a7dfa
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/featureFlags/**
      - pages/api/teams/**
---

# Adoption of @/lib/featureFlags Internal Module: Feature Flag Modules That Depend Plan

Scope: applies to `lib/featureFlags/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All endpoint handlers and services introducing conditional feature gates or plan-based capability restrictions

### Rules

- **R-9C7EF89A-001** SHOULD: Feature flag modules that depend on plan restrictions SHOULD integrate with the centralized plan messaging module to provide uniform upgrade prompts.

### Verify

- discover_test_runner && run_feature_flag_test_suite
- discover_linter && run_linter_on_feature_flag_modules
- discover_typechecker && run_typecheck

**Accept when:**

- All feature flag unit tests pass without errors.
- Static type analysis and module linting pass across all feature flag definitions and consumer endpoints.
- No direct inline plan checks exist outside the designated feature flags module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks verifying module imports and passing unit tests
- Verified by: Peer code reviews ensuring all plan-restricted endpoints invoke feature flag evaluations
- Violation handling: Pull requests introducing bypasses or direct inline checks are blocked until refactored to use the feature flags module
- Exception process: Formal architectural review submission documented in the repository issue tracker with approval from technical leadership
</enforcement>
