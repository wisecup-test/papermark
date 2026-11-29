---
version: 2
name: cross-cutting-before-consuming-adding-third-party-579c
description: "Internal Feature Flags Module (@/lib/featureFlags) Adoption for Entitlement and Capability Gating: Before Consuming Adding Third Party Dependencies"
metadata:
  actual:
    adr_id: 579c1016-66d9-4f9e-9302-57489b7b049c
    status: accepted
    candidate_group_id: 05221b10-4ebe-459b-b869-3cdcf9ba47ff
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - ee/features/storage/**
      - ee/limits/**
      - lib/api/**
      - lib/featureFlags/**
      - lib/hooks/**
      - pages/api/**
---

# Internal Feature Flags Module (@/lib/featureFlags) Adoption for Entitlement and Capability Gating: Before Consuming Adding Third Party Dependencies

Scope: applies to `app/**`, `ee/features/storage/**`, `ee/limits/**`, `lib/api/**`, `lib/featureFlags/**`, `lib/hooks/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All server-side HTTP request handlers evaluating tenant capabilities or feature availability
- Asynchronous background processing tasks and external worker jobs requiring conditional feature activation
- Client-side components and hooks presenting plan-gated interfaces or behaviors

### Rules

- **R-579C1016-001** MUST: Before consuming or adding third-party dependencies supporting feature flag evaluations or related state management, the consumer MUST discover the project dependency manifest and lock artifact to verify the exact locked versions.

### Verify

- Discover the project test execution script from the repository manifest and run test suites covering feature flag evaluation modules and protected route handlers.
- Discover the static analysis and linting scripts from the repository manifest to verify that no route handlers import direct plan attributes for capability gating.

**Accept when:**

- All unit and integration tests for feature flag evaluation predicates pass with complete coverage of allowed and restricted scenarios.
- Static analysis confirms feature gating logic is imported exclusively from the centralized feature flags module across route handlers and client components.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing repository test and static analysis suites
- Verified by: Mandatory peer code reviews validating that new feature gates use the centralized feature flags module rather than inline plan checks
- Violation handling: Pull requests introducing direct plan checks or bypassing the feature flags module must be blocked until refactored
- Exception process: Exceptions for one-off administrative scripts or migrations must be submitted with written architectural justification and approved by the lead architect
</enforcement>
