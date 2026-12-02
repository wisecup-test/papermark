---
version: 2
name: cross-cutting-developers-inspect-repository-lock-artif-1da6
description: "Adoption of @/lib/featureFlags Internal Module: Developers Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: 1da6e898-6c24-4e44-b569-26e069651b47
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

# Adoption of @/lib/featureFlags Internal Module: Developers Inspect Repository Lock Artifact Determine

Scope: applies to `lib/featureFlags/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All endpoint handlers and services introducing conditional feature gates or plan-based capability restrictions

### Rules

- **R-1DA6E898-001** MUST: Developers MUST inspect the repository lock artifact to determine the exact resolved dependency versions before integrating third-party dependencies into the feature flags architecture.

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
