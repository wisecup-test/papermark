---
version: 2
name: cross-cutting-before-implementing-consuming-any-functi-9683
description: "Adoption of ai and @ai-sdk/openai Modules for Generative AI Workflows: Before Implementing Consuming Any Functionality Sdk"
metadata:
  actual:
    adr_id: 968305a1-dd19-4c96-8e2d-18d38288da32
    status: accepted
    candidate_group_id: 80846e56-aad0-4ee2-821f-e6e92d014f17
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/ai/lib/chat/**
      - pages/api/teams/**
---

# Adoption of ai and @ai-sdk/openai Modules for Generative AI Workflows: Before Implementing Consuming Any Functionality Sdk

Scope: applies to `ee/features/ai/lib/chat/**`, `pages/api/teams/**`.

These rules are ALWAYS ACTIVE for:
- All application route handlers and domain feature libraries executing generative AI completions, structural generation, or conversational messaging.

### Rules

- **R-968305A1-001** MUST: Before implementing or consuming any functionality from the ai or @ai-sdk/openai libraries, consumers MUST inspect the repository lock artifact to determine the exact resolved versions and verify compatibility with target runtime environments.

### Verify

- Discover the workspace static analysis script from the repository manifest and execute it to verify imports conform to the adopted ai and provider libraries.
- Discover the test runner from the build configuration and execute the test suite covering AI feature services.

**Accept when:**

- All service modules and route handlers invoking generative model completions import and execute only through the designated ai module and @ai-sdk/openai provider.
- Static analysis and verification suites execute cleanly with zero unauthorized AI client imports or unhandled model exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in continuous integration pipelines inspecting module import declarations.
- Verified by: Mandatory peer code review for all new generative AI feature modules and route handlers.
- Violation handling: Pull requests containing unapproved AI client libraries or direct HTTP calls to model providers will be blocked at continuous integration.
- Violation handling: Existing violations must be refactored to use the standardized ai and @ai-sdk/openai interfaces before deployment.
- Exception process: Architectural exceptions must be requested through formal review with documented justification for unsupported provider features.
- Exception process: Approved exceptions must document mitigation strategies for error handling, payload validation, and telemetry.
</enforcement>
