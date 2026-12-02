---
version: 2
name: cross-cutting-team-creation-billing-transition-handler-edb7
description: "Centralized Entitlement Limits Module (@/ee/limits/constants): Team Creation Billing Transition Handlers Not"
metadata:
  actual:
    adr_id: edb768d2-c5cc-45a0-8f03-05151d72031f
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

# Centralized Entitlement Limits Module (@/ee/limits/constants): Team Creation Billing Transition Handlers Not

Scope: applies to `ee/stripe/webhooks/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- Team provisioning routines, subscription lifecycle event handlers, and entitlement quota assignment workflows.
- All services and handlers updating team subscription tiers and persistent limit configurations.

### Rules

- **R-EDB768D2-001** MUST_NOT: Team creation and billing transition handlers MUST NOT persist arbitrary or inline numeric quota definitions that bypass centralized module exports.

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
