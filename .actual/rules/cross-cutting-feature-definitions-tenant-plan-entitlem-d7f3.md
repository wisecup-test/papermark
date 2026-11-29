---
version: 2
name: cross-cutting-feature-definitions-tenant-plan-entitlem-d7f3
description: "Internal Feature Flags Module (@/lib/featureFlags) Adoption for Entitlement and Capability Gating: Feature Definitions Tenant Plan Entitlement Resolutions"
metadata:
  actual:
    adr_id: d7f3b446-d225-4e56-92ca-f2c26c86bfa9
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

# Internal Feature Flags Module (@/lib/featureFlags) Adoption for Entitlement and Capability Gating: Feature Definitions Tenant Plan Entitlement Resolutions

Scope: applies to `app/**`, `ee/features/storage/**`, `ee/limits/**`, `lib/api/**`, `lib/featureFlags/**`, `lib/hooks/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- All server-side HTTP request handlers evaluating tenant capabilities or feature availability
- Asynchronous background processing tasks and external worker jobs requiring conditional feature activation
- Client-side components and hooks presenting plan-gated interfaces or behaviors

### Rules

- **R-D7F3B446-001** MUST: Feature definitions and tenant plan entitlement resolutions MUST be encapsulated within dedicated flag definitions rather than implemented as inline conditional comparisons against tenant attributes in request handlers.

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
