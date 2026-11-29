---
version: 2
name: cross-cutting-outbound-webhook-event-dispatches-route-fd69
description: "Adoption of @/lib/webhook/send-webhooks for Outbound Webhook Dispatch: Outbound Webhook Event Dispatches Route Through"
metadata:
  actual:
    adr_id: fd693b2a-4817-4be9-8b82-6f38576e5f56
    status: accepted
    candidate_group_id: 90449304-e7ce-49d2-9716-2f8f1705a710
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - lib/api/views/**
      - lib/webhook/triggers/**
---

# Adoption of @/lib/webhook/send-webhooks for Outbound Webhook Dispatch: Outbound Webhook Event Dispatches Route Through

Scope: applies to `lib/api/views/**`, `lib/webhook/triggers/**`.

These rules are ALWAYS ACTIVE for:
- All domain event triggers and API endpoints responsible for emitting outbound webhook notifications.
- Integration points where external notification delivery is initiated based on entity lifecycle changes.

### Rules

- **R-FD693B2A-001** MUST: Outbound webhook event dispatches MUST route through the centralized @/lib/webhook/send-webhooks module rather than constructing direct HTTP requests or managing custom dispatch logic within domain handlers.

### Verify

- Discover the test runner defined in the project repository configuration and execute the test suite covering webhook dispatch handlers.
- Discover the static analysis and linter scripts defined in the project manifest and execute them against outbound webhook trigger modules.
- Discover the type check script defined in the project workspace configuration and run it to verify type conformance across all webhook dispatch calls.

**Accept when:**

- All unit and integration tests covering webhook trigger handlers execute with zero failures.
- Type checking and static analysis validations pass without errors across all trigger and dispatch modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites validating trigger execution and delivery suppression on paused accounts.
- Verified by: Static type analysis and peer code reviews for all pull requests modifying webhook dispatch paths.
- Violation handling: Pull requests bypassing the centralized dispatch module or omitting account pause verification will be rejected during automated checks and code review.
- Exception process: Exceptions require submission of an architectural change proposal detailing the specialized dispatch requirement, reviewed and approved by the Architecture Review Board.
</enforcement>
