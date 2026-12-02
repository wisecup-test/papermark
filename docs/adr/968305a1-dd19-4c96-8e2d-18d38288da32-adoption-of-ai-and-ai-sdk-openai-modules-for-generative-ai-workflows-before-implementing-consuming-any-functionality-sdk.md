---
version: 2
name: 968305a1-dd19-4c96-8e2d-18d38288da32-adoption-of-ai-and-ai-sdk-openai-modules-for-generative-ai-workflows-before-implementing-consuming-any-functionality-sdk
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

Date: 2025-02-17
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `ee/features/ai/lib/chat/**`
- `pages/api/teams/**`

## Context

- Generative AI capabilities including chat messaging, document structural synthesis, and conversational title generation require a consistent programmatic interface across application layers.
- Fragmented interaction patterns using ad-hoc clients risk divergent error handling, schema inconsistencies, and fragile model calling conventions.
- The application services and route handlers establish a cohesive pattern by importing the ai module alongside the @ai-sdk/openai provider for model interactions.

## Problem Statement

Unstructured and fragmented interactions with external AI model providers lead to divergent request ergonomics, inconsistent payload validation, and uncoordinated failure handling across application boundaries. A standardized library suite adoption is required to govern how generative AI operations are dispatched and integrated.

## Decision

- **R-968305A1-001** MUST: Before implementing or consuming any functionality from the ai or @ai-sdk/openai libraries, consumers MUST inspect the repository lock artifact to determine the exact resolved versions and verify compatibility with target runtime environments.

## Policy Block

In scope:

- All application route handlers and domain feature libraries executing generative AI completions, structural generation, or conversational messaging.

Out of scope:

- Non-generative backend services, standard database access layers, and traditional REST endpoints not interacting with large language models.

## Rationale

- Detected imports across route endpoints and feature modules confirm the adoption of ai and @ai-sdk/openai as the standardized generative AI stack.
- Centralizing model interactions under a unified library abstraction eliminates redundant client initialization and ensures consistent request configuration across features.
- Pairing standardized provider libraries with schema validation constructs ensures reliable output handling and defensible error boundary isolation.

## Consequences

Positive:

- Establishes a uniform architectural interface for generative AI features across both API handlers and domain libraries.
- Enables clean separation between prompt preparation, response streaming, and relational persistence workflows.
- Standardizes error reporting and diagnostic logging across conversational and structural AI routines.

Negative:

- Introduces direct dependency coupling to external library release cadences and upstream interface changes.
- Provider abstraction layers can introduce latency or delay support for nascent provider-specific capabilities.

## Alternatives

- Direct HTTP client calls to external AI endpoints (rejected)
  Rejected because: Requires custom parsing logic, increases maintenance burden, and duplicates error-handling boilerplate across route handlers.
  When valid: When operating in constrained runtimes where external library dependencies cannot be packaged or executed.
- Direct vendor-specific proprietary client libraries without unified abstraction (rejected)
  Rejected because: Tightly couples feature implementations to vendor-specific payload structures and impedes multi-model interoperability.
  When valid: When application features exclusively require proprietary model parameters not exposed through standard multi-model provider abstractions.

## Risks

- Upstream breaking changes in the ai library or provider package causing runtime failures in generation pipelines.
  Mitigation: Pin exact dependency resolutions in repository lock artifacts and validate through automated test suites before upgrading versions.
  Owner: engineering team
- Upstream provider rate limits or service degradation cascading into user-facing route failures.
  Mitigation: Enforce service-level error boundaries, fallback response contracts, and structured operational logging.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Isolate prompt definitions, model configuration options, and payload mapping logic within dedicated feature modules prior to calling provider execution methods.
- Coordinate generative library response structures with downstream caching and persistence routines to maintain responsive execution boundaries.

## Continuation Context

Verify commands:

- Discover the workspace static analysis script from the repository manifest and execute it to verify imports conform to the adopted ai and provider libraries.
- Discover the test runner from the build configuration and execute the test suite covering AI feature services.

Accept when:

- All service modules and route handlers invoking generative model completions import and execute only through the designated ai module and @ai-sdk/openai provider.
- Static analysis and verification suites execute cleanly with zero unauthorized AI client imports or unhandled model exceptions.

## Enforcement

- Verified by: Automated static analysis checks in continuous integration pipelines inspecting module import declarations.
- Verified by: Mandatory peer code review for all new generative AI feature modules and route handlers.
- Violation handling: Pull requests containing unapproved AI client libraries or direct HTTP calls to model providers will be blocked at continuous integration.
- Violation handling: Existing violations must be refactored to use the standardized ai and @ai-sdk/openai interfaces before deployment.
- Exception process: Architectural exceptions must be requested through formal review with documented justification for unsupported provider features.
- Exception process: Approved exceptions must document mitigation strategies for error handling, payload validation, and telemetry.
