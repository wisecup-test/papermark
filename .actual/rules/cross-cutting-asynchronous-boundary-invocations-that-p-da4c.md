---
version: 2
name: cross-cutting-asynchronous-boundary-invocations-that-p-da4c
description: "subscribe API Integration for External Service Boundaries: Asynchronous Boundary Invocations That Perform Side"
metadata:
  actual:
    adr_id: da4cfc10-4478-4818-9449-aea0adace0c5
    status: accepted
    candidate_group_id: fd9653b8-8fb6-47f7-bb1e-03f7b135c9b0
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
---

# subscribe API Integration for External Service Boundaries: Asynchronous Boundary Invocations That Perform Side

Scope: applies to `app/**`.

These rules are ALWAYS ACTIVE for:
- All backend handlers, background tasks, and API routes that interact with external service boundaries or dispatch asynchronous messages.

### Rules

- **R-DA4CFC10-001** MUST: All asynchronous boundary invocations that perform side effects or external message transmission MUST implement explicit error handling and failure isolation to prevent unhandled rejection from aborting the primary request lifecycle.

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
