---
version: 2
name: cross-cutting-modules-initiating-notification-delivery-2fae
description: "Adoption of `@/lib/utils/unsubscribe` Internal Module for Centralized Unsubscribe and Notification Preference Handling: Modules Initiating Notification Delivery Managing Recipient"
metadata:
  actual:
    adr_id: 2fae5ac6-9ce2-4767-a454-cc345e1feefb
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

# Adoption of `@/lib/utils/unsubscribe` Internal Module for Centralized Unsubscribe and Notification Preference Handling: Modules Initiating Notification Delivery Managing Recipient

Scope: applies to `ee/features/conversations/api/**`, `lib/emails/**`, `pages/api/**`.

These rules are ALWAYS ACTIVE for:
- Notification preference API endpoints managing viewer or user communication frequencies
- Unsubscribe webhook and HTTP route handlers processing suppression requests
- Asynchronous background workers and services dispatching email or message notifications

### Rules

- **R-2FAE5AC6-001** MUST_NOT: Modules initiating notification delivery or managing recipient preferences MUST NOT implement custom or duplicate unsubscription token verification and suppression logic outside the dedicated internal module.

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
