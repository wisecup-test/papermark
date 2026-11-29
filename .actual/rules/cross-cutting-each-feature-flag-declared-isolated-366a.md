---
version: 2
name: cross-cutting-each-feature-flag-declared-isolated-366a
description: "Adoption of @/lib/featureFlags Internal Module: Each Feature Flag Declared Isolated Module"
metadata:
  actual:
    adr_id: 366aba1e-48bb-45ce-844b-be51a7c92c36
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

# Adoption of @/lib/featureFlags Internal Module: Each Feature Flag Declared Isolated Module

Scope: applies to `lib/featureFlags/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All endpoint handlers and services introducing conditional feature gates or plan-based capability restrictions

### Rules

- **R-366ABA1E-001** MUST: Each feature flag MUST be declared as an isolated flag module within the feature flags module namespace.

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
