---
version: 2
name: cross-cutting-notification-dispatch-handlers-unsubscri-c342
description: "Adoption of `@/lib/utils/unsubscribe` Internal Module for Centralized Unsubscribe and Notification Preference Handling: Notification Dispatch Handlers Unsubscribe Routes Route"
metadata:
  actual:
    adr_id: c342a7fd-c4b9-47d7-9264-50a4b4d752c4
    status: accepted
    candidate_group_id: 0abe6eb0-70c8-4af1-8032-940fdf412f57
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/conversations/api/**
      - lib/emails/**
      - pages/api/**
---

# Adoption of `@/lib/utils/unsubscribe` Internal Module for Centralized Unsubscribe and Notification Preference Handling: Notification Dispatch Handlers Unsubscribe Routes Route

Scope: applies to `ee/features/conversations/api/**`, `lib/emails/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Notification preference API endpoints managing viewer or user communication frequencies
- Unsubscribe webhook and HTTP route handlers processing suppression requests
- Asynchronous background workers and services dispatching email or message notifications

### Rules

- **R-C342A7FD-001** MUST: All notification dispatch handlers and unsubscribe API routes MUST route unsubscription token generation, validation, and suppression state calculations exclusively through the `@/lib/utils/unsubscribe` internal module.

### Verify

- Discover and run the project's static analysis test suite to verify imports of the centralized unsubscribe module in all notification and unsubscription endpoints.
- Discover and execute the automated test runner targeting notification dispatch and unsubscribe preference test suites.
- Discover and run repository typecheck scripts to confirm interface compatibility across all modules consuming the unsubscribe utility.

**Accept when:**

- All notification dispatchers and preference update endpoints route suppression checks and token handling through the centralized unsubscribe utility without inline duplication.
- Automated unit and integration test suites for unsubscribe token validation and preference persistence pass with zero failures.
- Static analysis and type validation checks complete with zero errors across all modules consuming the unsubscribe utility.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines validating static analysis and test suite execution
- Verified by: Peer code reviews mandatory for any changes touching notification dispatch pipelines or preference routes
- Violation handling: Pull requests introducing ad-hoc unsubscription logic or bypassing centralized suppression utilities are blocked from merging
- Violation handling: Discovered regressions require immediate remediation and test coverage additions before deployment
- Exception process: Submit an architectural review request with written legal or technical justification for non-standard notification handling to the core engineering team.
</enforcement>
