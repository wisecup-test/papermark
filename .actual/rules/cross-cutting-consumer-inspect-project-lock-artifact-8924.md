---
version: 2
name: cross-cutting-consumer-inspect-project-lock-artifact-8924
description: "Centralized Entitlement Limits Module (@/ee/limits/constants): Consumer Inspect Project Lock Artifact Resolve"
metadata:
  actual:
    adr_id: 8924ef14-7266-4e9e-abb2-5693d4d39c53
    status: accepted
    candidate_group_id: 1a2a6d61-27d0-4177-9958-6f6cd6f61b84
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/stripe/webhooks/**
      - pages/api/teams/**
---

# Centralized Entitlement Limits Module (@/ee/limits/constants): Consumer Inspect Project Lock Artifact Resolve

Scope: applies to `ee/stripe/webhooks/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- Team provisioning routines, subscription lifecycle event handlers, and entitlement quota assignment workflows.
- All services and handlers updating team subscription tiers and persistent limit configurations.

### Rules

- **R-8924EF14-001** MUST: The consumer MUST inspect the project lock artifact to resolve all pinned dependency specifications before executing or modifying entitlement workflows.

### Verify

- Discover the repository test execution script from the workspace configuration and execute the suite targeting entitlement limit synchronization and team provisioning.
- Discover the static analysis and type verification script from the package configuration and run it against all entitlement and billing handlers.

**Accept when:**

- All team provisioning and subscription transition tests pass with entitlement limits matching the centralized limit definitions.
- Static type analysis confirms that all persisted team limit assignments adhere to the structural types defined by the internal limits module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites validating team plan mutations and webhook synchronization handlers.
- Verified by: Peer code reviews confirming all quota definitions are imported from the centralized limits module.
- Violation handling: Pull requests introducing hardcoded limit structures or inline quota bypasses will fail review and automated verification.
- Violation handling: Violations detected in repository builds must be refactored to consume centralized exports before merging.
- Exception process: Submit an architectural review request outlining the commercial or technical rationale for bespoke plan quota overrides.
- Exception process: Obtain approval from engineering leadership and document the custom entitlement configuration in team metadata.
</enforcement>
