---
version: 2
name: cross-cutting-entitlement-limit-payloads-persisted-tea-4cf1
description: "Centralized Entitlement Limits Module (@/ee/limits/constants): Entitlement Limit Payloads Persisted Team Records"
metadata:
  actual:
    adr_id: 4cf188a5-d920-4ece-82c8-84b17c3730ab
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

# Centralized Entitlement Limits Module (@/ee/limits/constants): Entitlement Limit Payloads Persisted Team Records

Scope: applies to `ee/stripe/webhooks/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- Team provisioning routines, subscription lifecycle event handlers, and entitlement quota assignment workflows.
- All services and handlers updating team subscription tiers and persistent limit configurations.

### Rules

- **R-4CF188A5-001** MUST: Entitlement limit payloads persisted to team records upon tier creation or subscription transitions MUST use structured copies of exported plan limit objects.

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
