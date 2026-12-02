---
version: 2
name: cross-cutting-boundary-calls-that-trigger-external-f0b6
description: "subscribe API Integration for External Service Boundaries: Boundary Calls That Trigger External Subscriber"
metadata:
  actual:
    adr_id: f0b6fc62-1d37-44ca-8019-f75266bfcd01
    status: accepted
    candidate_group_id: fd9653b8-8fb6-47f7-bb1e-03f7b135c9b0
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
---

# subscribe API Integration for External Service Boundaries: Boundary Calls That Trigger External Subscriber

Scope: applies to `app/**`.

These rules are ALWAYS ACTIVE for:
- All backend handlers, background tasks, and API routes that interact with external service boundaries or dispatch asynchronous messages.

### Rules

- **R-F0B6FC62-001** SHOULD: Boundary calls that trigger external subscriber notifications SHOULD execute asynchronously or through background execution channels rather than blocking synchronous HTTP request processing.

### Verify

- Discover the project test execution script from the repository manifest and execute integration boundary test suites to verify adapter behavior.
- Discover the project static analysis and linting script from repository configuration and execute it to verify boundary isolation constraints.

**Accept when:**

- All boundary test suites pass without unhandled rejections during external integration calls.
- Static analysis reports zero boundary isolation errors across integration adapters.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated code analysis in continuous integration pipelines checking for unhandled external boundary calls.
- Verified by: Peer code reviews verifying architectural compliance with boundary adapter patterns.
- Violation handling: Pull requests containing direct unencapsulated external boundary calls will be blocked from merging.
- Violation handling: Detected violations must be refactored into designated boundary adapters prior to approval.
- Exception process: Submit an architectural review request outlining technical constraints that necessitate direct inline integration.
- Exception process: Obtain explicit sign-off from the technical lead and record the exception in the module documentation.
</enforcement>
