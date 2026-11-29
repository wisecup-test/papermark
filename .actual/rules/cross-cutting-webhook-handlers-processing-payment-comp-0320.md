---
version: 2
name: cross-cutting-webhook-handlers-processing-payment-comp-0320
description: "Adoption of @/ee/stripe Module for Subscription Lifecycle and Payment Operations: Webhook Handlers Processing Payment Completion Events"
metadata:
  actual:
    adr_id: 03206746-b377-4687-a6a9-fa3e542e96e9
    status: accepted
    candidate_group_id: 6dd0dadc-a2f6-4f8a-96e6-adfee13f421b
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/**
      - ee/stripe/webhooks/**
      - pages/api/teams/**
---

# Adoption of @/ee/stripe Module for Subscription Lifecycle and Payment Operations: Webhook Handlers Processing Payment Completion Events

Scope: applies to `ee/features/**`, `ee/stripe/webhooks/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- Billing lifecycle management workflows involving subscription pause, resume, cancellation, and reactivation.
- Webhook event ingestion handling payment and checkout completion.
- Payment security operations interfacing with fraud prevention value lists.

### Rules

- **R-03206746-001** MUST: Webhook handlers processing payment completion events MUST verify incoming payload integrity and clear transient cancellation or pause flags upon subscription renewal.

### Verify

- Discover and run the project test suite to verify billing route handlers and webhook execution.
- Discover and run the project static analysis scripts to verify adherence to module import boundaries.

**Accept when:**

- Static analysis and test suites execute successfully with zero billing module import violations.
- Subscription pause, unpause, cancellation, and reactivation integration tests pass with synchronized database assertions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing static analysis and integration test suites.
- Verified by: Peer code review for all pull requests modifying billing workflows or payment provider integrations.
- Violation handling: Pull requests bypassing the central payment module or omitting synchronized database persistence are blocked from merging.
- Violation handling: Identified discrepancies between payment provider state and database records trigger remediation tasks.
- Exception process: Architectural exceptions require written justification submitted to and approved by the lead engineering team.
</enforcement>
