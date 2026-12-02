---
version: 2
name: cross-cutting-webhook-queries-restrict-returned-field-175c
description: "Adoption of @/lib/webhook/send-webhooks for Outbound Webhook Dispatch: Webhook Queries Restrict Returned Field Selections"
metadata:
  actual:
    adr_id: 175c4f82-6342-42f2-8283-af735e46933c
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

# Adoption of @/lib/webhook/send-webhooks for Outbound Webhook Dispatch: Webhook Queries Restrict Returned Field Selections

Scope: applies to `lib/api/views/**`, `lib/webhook/triggers/**`.

These rules are ALWAYS ACTIVE for:
- All domain event triggers and API endpoints responsible for emitting outbound webhook notifications.
- Integration points where external notification delivery is initiated based on entity lifecycle changes.

### Rules

- **R-175C4F82-001** MUST: Webhook queries MUST restrict returned field selections to only the parameters required for delivery, including endpoint identifier, target URL, and signing secret.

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
